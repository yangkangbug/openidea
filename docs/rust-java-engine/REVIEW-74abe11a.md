审查对象是 `74abe11aec055635c8fec1c60e8861892b7f90f9`（`feat(java): read class signatures and walk supertypes`）。审查时 `refs/heads/cursor/java-engine-syntax-fecf` 与 `refs/pull/1/head` 都指向这个 SHA。工作区未改、未提交、未推送，也没有在 GitHub 上留言。

基线是把该提交的 `crates/java-engine` 复制到仓库外，用它自己的 lockfile 跑的：

`cargo +1.96.0 test --locked`（Rust 1.96.0；机器默认的 1.83 编不过 edition 2024）

结果与已报告的 47 项一致，全部通过：单元 4、语法 17、绑定 18、class 7、baseline 1。这些测试没有覆盖下面的反例。`apply_edit_verified` 能把脚本化反例拉回全量树，但 `Project::edit` 走的是不校验的 `apply_edit`。

探针在 `/tmp/je-probe`，javac 21.0.12.1 用作 JLS 对照。下面每条都有一次实际运行。

## 1. 局部花括号重解析

`apply_edit` 在花括号平衡时直接拼接片段，不要求片段长度等于切片，也不和全量树比较。

`crates/java-engine/src/reparse.rs` 67–86 行：

```rust
    for hit in hits {
        // ...
        if !balanced_brace_block(&tokens) {
            continue;
        }
        let replacement = parse_fragment(hit.kind, slice);
        if replacement.kind() != hit.kind {
            continue;
        }
        return Some((splice(root, &hit.path, replacement), hit.kind));
    }
```

`crates/java-engine/src/bind.rs` 121–125 行：

```rust
    pub fn edit(&mut self, path: &str, edit: TextEdit) -> Option<EditResult> {
        let parsed = self.files.get(path)?;
        let result = parsed.apply_edit(edit);
        self.files.insert(path.to_string(), result.file.clone());
```

有限差分：10 个模板、19 种插入、单字符删除，共 **14950** 次编辑。**660** 次与全量树不一致。字符串、注释、文本块、泛型 `>>`、lambda、普通双方法这些模板是 0。不一致集中在四类：

| 模板 | 不一致次数 | 现象 |
| --- | ---: | --- |
| 未闭合注解实参 | 393 | 树不同，字节仍覆盖源码 |
| try/catch | 191 | 多数树不同；部分还丢节点 |
| enum 体 | 61 | 片段短于切片，源码从树上消失 |
| 匿名类 / 残缺语句 | 15 | 同上两类的较小样本 |

### 高：注解的前瞻穿过 `}`，空编辑也会改树

`Look::skip_annotation`（`parse.rs` 1547–1567）按圆括号深度吞掉任意 token，包括 `}`。`looks_like_decl`（945–951）用它决定是局部变量还是表达式。片段在方法体的 `}` 处遇到 EOF，全量解析还能看到方法后面的 `)`。

最小输入：

```java
class C {
  int z;
  void m() {
    @Ann(
    int x = 1;
  }
  int y) int w = z;
}
```

在方法体内部做空插入（该模板有 29 处），`apply_edit` 返回 `Incremental { Block }`。全量树里这块是 `LocalVar`，增量树里是 `Error` + `CallExpr`。`tokens_cover_text` 仍为真。`apply_edit_verified` 发现不等，改走 `Full`。

把 `1` 改成 `2` 同样分叉。字符串里的花括号、文本块、`/* */` 在同一套搜索里没有分叉；分叉来自语法前瞻，不是 lexer 把 `}` 算进了字符串。

### 高：enum 体平衡但片段不吃完切片，节点被丢掉

`parse_enum_body`（`parse.rs` 354–377）在第一个没有逗号的常量后停止。重解析不检查 `replacement.utf8_len() == slice.len()`。

```java
enum E { A { int x = 1; } ; int y = 2; }
```

在 `{` 后面的空格处插入 `a`，得到 `enum E {a A { int x = 1; } ; int y = 2; }`。结果：

- 模式：`Incremental { EnumBody }`
- 增量树根长度 **10**（`enum E {a`），源码长度 **41**
- 增量树只有 `EnumConstant` 和一个 error，`int y` 不在树上
- 全量解析把剩余 token 留在文件里
- `tokens_cover_text` 为 false
- `apply_edit_verified` 为 `Full` 且与全量树相同

`Project::edit` 会保存这棵缺了后半个文件的树。后面的名字索引看不到 `y`。

### 高：catch 恢复在片段和全量文件里对不上

```java
class C { void m() { try (Box in = null) { int n = 1; } catch (Exception e) { int k = 2; } finally { int z = 3; } } }
```

在 `catch` 和 `(` 之间插入 `a`。花括号仍平衡，模式是 `Incremental { Block }`，字节覆盖仍成立，但树不同：增量树在全量树放空白的位置放了 `Error expected '}'`。`apply_edit_verified` 再次改走全量解析。

方向：默认 `apply_edit` / `Project::edit` 使用已经写好的 verified 比较；另外拒绝长度不等于切片的片段。只做长度检查修得掉 enum 丢节点，修不掉注解前瞻。测试要直接打 `apply_edit`，不要只打 verified。

### 偏移、Unicode、零宽节点

在合法样例、`???`、`List<List<String>>`、emoji+ZWJ 字符串上，token 文本等于源码切片，子节点拼满父节点。`>>` 拆成两个 `>` 之后仍然覆盖。没有发现“token 里的文本和切片对不上”。

缺 token 时 `expect` 会做出长度为 0 的 `Error`。外面的 `Name` / `Type` / `Field` 也可能因此长度为 0。`€`（U+20AC）和 ZWJ（U+200D）被收成 `ErrorToken`，没有被丢掉。README 写明标识符是 Unicode 字母、`$`、`_` 和 ASCII 数字，所以这和它自己的字符集一致，和 JLS 的 `JavaLetter`（货币符号、ZWJ/ZWNJ）不一致。严重性低。

UTF-8 偏移落在 `😀` 的中间时，`apply_edit` 静默扩到整个码点：`"😀"` 变成 `"Q"`，然后全量重解析。`apply_utf16_edit` 会拒绝代理项中间的偏移。严重性低。

### 中：`\u` 转义没有做，两棵树彼此一致，但都不是 Java

JLS 3.3 要求在分词前翻译 Unicode 转义。lexer 没有这一步。

```java
class C { void m() \u007b int x = 1; \u007d }
class C { int \u0061 = 1; void m() { int y = \u0061; } }
```

`\u007b` / `\u007d` 是 `ErrorToken[\`]` 加标识符 `u007b` / `u007d`，方法没有 body。`\u0061` 的使用点绑到名字 `u0061`。增量路径和全量路径用同一个 lexer，所以不会互相不一致；合法 Java 的花括号和标识符会丢。

## 2. 名字绑定

对照是 JLS 和 javac 21，不是沿现有测试反推。

### 高：逗号后面的字段没有进索引，会落到超类字段上

`index_local` 收集每个标识符；`index_members` 只用 `direct_ident` 的第一个（`bind.rs` 1252–1271）。

```java
class C { int a, b; void m() { int n = b; } }
```

`a` 是 `Resolved` 字段。`b` 是 `Unresolved`。同一形式的局部变量 `int a, b` 能绑到 `b`。

```java
class Base { int b; }
class C extends Base { int a, b; void m() { int n = b; } }
```

实际：`Resolved`，目标 `Base.b`。期望：`C` 里声明的 `b`。JLS 8.3 字段按声明隐藏。

### 高：`super.x` 和 `Outer.this` 被当成简单名

`field_chain`（`bind.rs` 979–998）只认 `ThisExpr`。`SuperExpr` 得到空链，选择符被当成简单名（`resolve_chain` 435–454）。

```java
class A { int x; }
class B extends A { void m() { int x = 1; int y = super.x; } }
```

javac 21 能编译。引擎：`Resolved` 局部变量 `x`（字节 54..55）。`this.x` 在同样的遮蔽下正确落到字段。

```java
class Outer {
  int x;
  class Inner {
    void m() { String Outer = null; int y = Outer.this.x; }
  }
}
```

javac 能编译。引擎：`Resolved` 局部变量 `Outer`。JLS 15.8.4 的限定 `this` 是类型，不是这个局部变量。

### 高：增强 for 的循环变量在表达式里可见

`scope_of` 把整个 `ForStmt` 当成作用域（`bind.rs` 1356–1358），`visible_from` 在名字之后、冒号之前。

```java
class C { int[] i; void m() { for (int i : i) { int k = i; } } }
```

javac 21 能编译，表达式里的 `i` 是字段 `int[]`。引擎把表达式和循环体都绑到循环变量（39..40）。

基本 for 的条件和初始化绑到循环变量，这和 JLS 6.3 对 basic for 的规定一致，没有记成缺陷。增强 for 的变量作用域只应覆盖循环体（JLS 14.14.2）。

### 高：数组维度和类型实参从形状里剥掉，于是错误地隐藏

`type_dotted` / `read_type`（1429–1431、1530–1537）只留标识符。`source_method_shape`（1460–1477）因此把 `String[]` 和 `String` 都记成 `String`。`select_methods` 按这个字符串分组，较浅的一层隐藏较深的一层。

```java
class Box { int size; }
class C { void m(Box boxes) { int n = boxes.size; } }   // Resolved Box.size，正确
class C { void m(Box[] boxes) { int n = boxes.size; } }  // 同样 Resolved Box.size
class C { void m(Box[] boxes) { int n = boxes.length; } } // Unresolved
```

`Box[]` 没有 `size`。`length` 是数组字段。声明类型把 `[]` 丢掉之后，成员查找发生在 `Box` 上。

```java
class A { void m(String[] xs) {} }
class B extends A { void m(String xs) { m(null); } }
```

实际：`Resolved`，只有 `B.m`。期望：两个重载都留下（`OverloadNotResolved`）。同一类里的 `m(String)` 和 `m(String[])` 会得到 `Ambiguous` 且两个目标都在，所以这个错误只发生在继承隐藏。`m(int)` / `m(int[])` 同样只留下子类。

`m(List<String>)` 与 `m(List<Integer>)` 也被收成同一个 `List`，子类单独 `Resolved`。二者在 Java 里因擦除不能合法共存；合法的反例是上面的数组。类型实参目前不能比较时，形状应是 `Unknown`，状态应是 `SignatureNotCompared`，而不是剥掉实参再当成覆盖。

### 高：匿名类和 enum 常量体的成员记到外层类型上

索引只在 `Class` / `Interface` / `Enum` / `Record` 上压栈（`bind.rs` 1121–1128）。`new` 和 enum 常量用的是 `ClassBody`，字段进入外层 `class_stack`。

```java
class C { void m() { new Object() { int secret; }; } void n() { int y = secret; } }
enum E { A { int secret; } ; void m() { int y = secret; } }
```

两者都是 `Resolved`，owner 分别是 `C` 和 `E`。javac 对这两个 `secret` 都是 cannot find symbol。enum 自己的 `int kept` 仍能正确绑到 `E`，所以漏的是常量体，不是 enum 成员本身。

### 高：类型参数绑到同名类

类型参数没有作用域。`simple_type` 直接找类。

```java
class T {}
class C<T> { T value; }
```

`T value` 的 `T` 是 `Resolved`，目标是顶层类 `T`。JLS 6.3 / 6.4：类的类型参数遮蔽同名类型。

### 高：接口成员没有隐式 public，歧义被收成一个字段

`read_access`（1433–1449）没有修饰符就是包访问。JLS 9.3 / 9.4：接口字段和方法隐式 public。同包调用 `i.m()` 能 `Resolved` 到 `I.m`，所以方法本身被索引了。

```java
package a;
public interface I { void m(); int VALUE = 1; }
public class Base { public int VALUE; }
package b;
class C extends a.Base implements a.I {
  void test(a.I i) { i.m(); int x = VALUE; }
}
```

javac：`i.m()` 合法；`VALUE` 在 `Base` 和 `I` 之间 ambiguous。引擎：`i.m()` 和单独的 `VALUE` 都是 `Unresolved`；`Base` 与 `I` 同时存在时 `Resolved` 只到 `a.Base.VALUE`。

### 高：不可见的隐藏字段被跳过，改绑到更远的 public 字段

`can_see` 先滤掉不可见成员（700–728），`select_fields` 再取最近的剩余者。

```java
class A { public int f; }
class B extends A { private int f; }
class C extends B { void m() { int x = f; } }
```

javac：`f has private access in B`。引擎：`Resolved` `A.f`。

```java
package a;
public class A { public int f; }
public class B extends A { int f; }
package b;
class C extends a.B { void m() { int x = f; } }
```

javac：`f is not public in B`。引擎：`Resolved` `A.f`。包访问字段可以合法隐藏 public 字段；查找应停在 `B.f`。

### 中：受限关键字始终是关键字

`lex.rs` 53–59 在标识符之后无条件粘合 `non-sealed`。`keyword()` 把 `var`、`yield`、`record`、`sealed`、`permits`、`when` 一律当成关键字。JLS 3.9 它们是受限关键字。

已执行：

- `int var = 1`、`int yield = 1`、`int when = 1`、`int sealed = 1`：声明失败，使用点 `Unresolved`
- `void record() { int x = 1; }`：解析成没有名字的 `Record`，调用 `record()` 为 `Unresolved`
- `int y = non-sealed`：一个 `NonSealed` token，不是 `non - sealed`
- `var x = 1` 作为局部变量类型可以，`(var x) -> x` 失败

`permits` 在同一张表里，没有单独再跑。

### 中：静态星号导入既不解析，也不报 `StaticImportNotApplied`

`index_import`（1174–1177）忽略 star，把最后一段标识符推进 `static_names`。`import static java.lang.Math.*;` 记下的是 `Math`。`max(1)` 为 `Unresolved`。单名静态导入仍是 `StaticImportNotApplied`（现有测试覆盖了那条）。

### 低：`if` 的语句位置接受局部声明，作用域扩到整个块

```java
class C { void m() { if (true) int x = 1; int y = x; } }
```

`y` 的 `x` 是 `Resolved` 局部变量。JLS 14.4 的局部声明是 BlockStatement，不能单独做 `if` 的 Statement。

已核对、与 JLS 或已声明行为一致的部分：内层局部变量遮蔽外层；`this.x` 在局部遮蔽下仍是字段；基本 for 的条件是循环变量，循环后不可见；前一个 try 资源在后一个资源的初始化式里可见；lambda 参数遮蔽外层局部；`catch (final Exception e)` 仍能绑到 `e`；菱形 `T <- L,R <- D` 的字段是单个 `Resolved`，不是 `Cycle`；`implements T, T` 也不是 `Cycle`；缺失的单类型导入不会落到同名类（这是 README 写明的，比 JLS 更硬）。

## 3. class 文件和继承

畸形输入没有 panic：空字节、只有 magic、截断、全零、普通文本、声称 65535 个常量池项、major 80。结果分别是 `Truncated`、`BadMagic`、`BadConstantPool`、`UnsupportedVersion`。`public|private` 同时置位的字段是 `Access::Unspecified`，查找为 `NotDetermined`，没有当成 public。

`Signature` 为 `<E:Ljava/lang/Object;>Ljava/lang/Object;`、方法描述符 `()Ljava/lang/Object;`、方法签名 `()TT;` 时，`list.get()` 是一个 `Resolved` 目标。没有从签名属性造出第二个方法，也没有实例化 `T`。

`pkg/Outer$Inner` 被读成 `pkg.Outer.Inner`。这是 README 已经写明的 `$` 假设。

子类里对 class 文件中 `ACC_STATIC` 方法的简单名调用 `onlyStatic()` 是 `Resolved`。这次调用在 Java 里合法；静态和实例没有被区分，见下一节。

### 高：源码里的 `java.lang.Object` 被装上自己当超类，整棵查找变成 Cycle

`declared_supers`（1412–1417）给没有 `extends` 的类一律加上 `java.lang.Object`。`hierarchy` 一旦报 Cycle，`collect` 把整次查找丢掉，包括起点类自己的方法（665–697、633–634）。

```java
package java.lang;
class Object { public String toString() { return null; } void m() { toString(); } }
```

`toString();` 是 `Cycle`，目标为空。再加上 `class C { void own() {} void m() { own(); toString(); } }` 后，`own()` 和 `toString()` 都是 `Cycle`。class 文件形式的 `Object`（没有超类）不会这样，现有测试走的是那条路径。README 要求 JDK 类型以源码或 class 文件显式加入；源码这条路径会把任何走到 `Object` 的查找都标成环。

真正的 `class A extends B {} class B extends A {}` 里，`own()` 也是 `Cycle`。非法环上报 Cycle 是保守的；`Object` 这条把合法层次也变成环。

### 中：protected 限定类型、static/instance 仍返回 Resolved

README 写了 JLS 6.6.2 的限定类型规则没做，也写了不区分 static 和 instance。状态仍然是 `Resolved`，不是未确定。

```java
package a; public class A { protected int x; }
package b; class B extends a.A { void m(a.A a) { int y = a.x; } }
```

`a.x` 为 `Resolved` `A.x`。JLS 6.6.2：限定类型是 `A`，而使用点在子类 `B` 里，这是非法访问。

```java
class C { int i; static int s; void mi() {} static void ms() {}
         void m() { int y = C.i; int z = C.s; C.mi(); C.ms(); } }
```

`C.i` 和 `C.mi()` 都是 `Resolved`。`C.i` 和 `C.mi()` 在 Java 里非法。

### 中：record 组件被当成包访问字段

```java
record R(int component) {}
class C { void m(R r) { int y = r.component; } }
```

引擎：`Resolved` 字段 `R.component`。javac：`component has private access in R`。JLS 8.10.3 的隐式字段是 private，对外是访问器方法 `component()`。

## 4. 和 IntelliJ 目标之间的具体差距

从 `NOTICE`、README 和代码对应关系看，直接搬过来的是三块，都钉在 intellij-community `840d3be11dfdeada533d05052008b48816b6cc4e`：

- `balanced_brace_block`：`SyntaxBuilderUtil.checkBraceBalance`
- lambda 的 `->` 前瞻：`parseLambdaAfterParenth`
- 坏语句只吃一个 token：`StatementParser.parseStatements`

解析器主体是独立的递归下降，不是 `JavaParser`。绑定也不是 `ClassResolverProcessor`；简单名顺序是收窄后的 JLS 6.5，再加上“恰好一个候选”这个和 `ResolveClassUtil.resolveClass` 相同的决定。class 文件是 cafebabe 0.9，不是 ASM `StubBuildingVisitor` / `ClsClassImpl`。没有 stub、没有名字索引的持久化，也没有接 jdtls。

这些选择没有把以后的推断和增量索引堵死，但有三处会把现在的错误带进下一阶段：

- `Member.shape` 已经把 `String[]` 和 `String` 收成同一个字符串。下一阶段如果用这个字符串做重载或覆盖，会继承第 2 节的错误隐藏。绿树里括号还在，形状必须从树重建，不能复用现在的 `Shape::Source`。
- `ResolveStatus` 没有“还没检查 static / protected 限定类型 / 泛型”的变体，而这些情况已经返回 `Resolved`。`Target` 上没有描述符、static 位和类型实参，调用方无法事后纠正。以后加枚举变体会打断穷尽匹配。
- 绑定每次从树重建，所以还没有一份增量索引格式被锁住。`Project::edit` 喂给它的是未校验的增量树；enum 那个反例里，树比源码短 31 字节。建立在这之上的增量索引会记住丢失的声明。

`ClassSignature.signature` 还留着原始字符串，推断不一定要重读 class 文件。源码侧的类型实参在 `read_type` 就已经丢了。

## 没有当成缺陷的已声明缺口

JAR、完整 JDK、按实参类型选重载、switch、模块、显式调用类型实参 `List.<String>of()`，都按 README 保持未实现。单个泛型方法没有被猜成某个实例化。两个同名方法在不能比较时仍是 `OverloadNotResolved` 或 `SignatureNotCompared`。矛盾访问标志不是 public。十六进制浮点 `0x1.0p1` 会被拆开，但随后的 `int y` 还在，使用点 `p1` 是 `Unresolved`，没有假绑定。

## 审查没有覆盖的部分

没有把 14950 次编辑扩大成无限 fuzz，也没有换更多语法模板。没有逐行对照 IntelliJ 源码，只对照了行为。没有跑完整的 protected 矩阵、nestmate 的全部私有访问，也没有对 cafebabe 做完整的畸形 class 模糊测试。绑定探针是有针对性的 JLS 例子，不是所有语句形式。因此这不是一份完整正确性证明；上面列出的是已经跑出反例的缺陷。
