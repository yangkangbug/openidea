# Rust Java 引擎交接

这份文档是 `crates/java-engine` 的交接入口。引擎代码的审查基线是 `74abe11aec055635c8fec1c60e8861892b7f90f9`。详细反例、命令和未覆盖范围在 [REVIEW-74abe11a.md](./REVIEW-74abe11a.md)。crate 自己的英文说明在 [`crates/java-engine/README.md`](../../crates/java-engine/README.md)，许可边界在 [`crates/java-engine/NOTICE`](../../crates/java-engine/NOTICE)。PR：<https://github.com/yangkangbug/openidea/pull/1>。

2026-11-10 写文档前核对过远端：`origin/cursor/java-engine-syntax-fecf` 与本地分支都是 `74abe11aec055635c8fec1c60e8861892b7f90f9`，和预期 head 一致，没有变化。当时工作区干净，没有 stash，也没有领先远端的提交。

## 1. 定位

这是 Rust Native Java Analysis Engine：用 Rust 做 Java 语法、名字绑定、class 签名和继承查找的分析内核。运行时不启动 JVM，也不经过 JNI 或语言服务进程。

参照物是 IntelliJ Java 的 PSI、Resolve 和 Index。参照提交固定为 intellij-community `840d3be11dfdeada533d05052008b48816b6cc4e`。参照的是该树上若干函数的行为，现有代码是独立子集，见第 2 节。

本阶段的边界：

- 它还不是完整 IDE。OpenIDEA 的 Java 编辑仍走 jdtls。这个 crate 没有接到 UI，也没有接到语言服务启动。
- 本阶段不改 UI，不替换 jdtls，不把这个分支合并进 `main`。PR #1 当前不可合并。
- 用户希望以后把它拆成独立 GitHub 仓库。现在还没有新仓库 URL，迁移步骤见第 7 节。

## 2. 实际进度

进度以 `74abe11a` 的源码和 `crates/java-engine/README.md` 为准。下面区分「从 IntelliJ 该提交重做的规则」和「这个 crate 自己的子集」。不要把现有代码写成 PSI 移植，也不要写成已经有性能收益。重解析节点以外的绿节点保留原分配，`resolve_at` 每次从当前源码和 class 文件重建索引，这两件事都只是实现方式。`tests/baseline.rs` 用 `std::time` 给一个固定样本计时，输出的是本进程数字，不能拿来和 IDEA 比较。

`Cargo.toml` 是 edition 2024、`rust-version = "1.96"`、`publish = false`。包名 `java-engine`，版本 `0.1.37`。直接依赖只有 `cafebabe` 0.9.0。OpenIDEA 根 `Cargo.toml` 用 `members = ["crates/*", "src-tauri"]` 把这个目录算进 workspace，但这个包的 `Cargo.toml` 不继承 workspace 的 package 字段，目录可以单独构建。

### 语法解析

lexer（`src/lex.rs`）和递归下降 parser（`src/parse.rs`）是独立实现。parser 主体不是 `JavaParser`，表达式也不是整份 `PrattExpressionParser`。

已经解析的子集：

- 词法：空白、行注释和块注释、标识符、普通数字（不含十六进制浮点）、字符、字符串、文本块、运算符。标识符首字符是 Unicode 字母、`$` 或 `_`，后续还可以是 ASCII 数字（`is_alphabetic` / `is_ascii_digit`）。
- 编译单元：`package`、`import` / `import static`，以及 `class` / `interface` / `enum` / `record`。
- 成员：字段、方法、构造器、初始化块、嵌套类型。record 组件会进语法树。
- 语句：块、`if` / `while` / `do` / `for` / foreach、`return` / `throw` / `break` / `continue`、`assert`、`try` / `catch` / `finally`、局部变量、表达式语句。try-with-resources 是 `Resource` 节点。
- 类型与表达式：基本类型、名字、类型实参、通配符、数组；赋值、`?:`、JLS 二元运算符、`instanceof`、一元和后缀、调用、字段访问、`new`、强制转换、数组初始化、lambda、方法引用。名字、字面量、`this`、`super` 是表达式节点，token 仍是叶子。
- 错误节点。坏语句走 `Parser::recover_stmt`：当前 token 开不了语句时，吃掉一个 token 再继续。这是 `StatementParser.parseStatements` 的重实现，避免一串坏 token 吞掉后面的声明。

仍停在子集外面，README 已声明、审查也没有把它们当成回归：

- `switch` 是错误节点，跳过一个花括号组。pattern、模块、调用上的显式类型实参（`Collections.<String>emptyList()`）不解析。
- 方法里的局部类不是这条 parser 的语句。
- 多 catch 只保留 `|` 前面的第一个类型。
- JLS 3.3 的 `\u` 转义没有在分词前翻译。lexer 把 `var`、`yield`、`record`、`sealed`、`permits`、`when` 一律当关键字，并在标识符之后无条件粘合 `non-sealed`。

### 局部重解析

可单独重解析的节点是 `Block`、`ClassBody`、`InterfaceBody`、`EnumBody`、`RecordBody`（`SyntaxKind::is_reparseable`）。

`balanced_brace_block`（`src/reparse.rs`）重实现 `SyntaxBuilderUtil.checkBraceBalance`（`requireOuterBraces = true`）。`Parser::lambda_decision` 沿用 `PrattExpressionParser.parseLambdaAfterParenth` 的提交/回滚规则：括号后面紧跟 `->` 才是 lambda。二者都钉在上面的 IntelliJ 提交，都不是把对应 Java/Kotlin 文件译过来。

编辑 API：

- `ParsedFile::apply_edit` 使用 UTF-8 字节偏移。编辑严格落在某一对花括号内部，且新片段外层花括号仍平衡时，只重解析那个节点；否则整文件重解析。这条路径不和第二遍全量树比较。
- `ParsedFile::apply_edit_verified` 会再做一次全量解析，片段树不同就改用 `UpdateMode::Full`。
- `Project::edit` 调用的是 `apply_edit`，然后把得到的树存回去。
- `apply_utf16_edit` 先把 UTF-16 偏移换成字节。偏移落在增补字符的中间时返回 `OffsetError::Utf16`。`apply_edit` 对落在码点中间的 UTF-8 偏移会静默扩到整个标量值。

`tests/syntax.rs` 里的编辑同时比较 `apply_edit_verified` 和全量解析。那些用例不是全部 Java 程序都能往返的证明。

### 源码绑定

`Project`（`src/bind.rs`）按调用方给定的路径保存源码和 class 文件。`resolve_at` 每次重建索引，查询之间没有缓存，所以 `edit`、`add_class_bytes`、`add_class_directory`、`remove_class` 会反映到下一次查询。这不是性能结论。

简单名的查找顺序是收窄后的 JLS 6.5，只覆盖索引里真正有的东西：最内层局部变量、参数或资源；词法外层类型的字段，再到 `extends` / `implements`；词法外层类型里声明的成员类型（不查继承来的成员类型，也不把兄弟类的嵌套类型当候选）；单类型导入；同包顶层类型；按需导入，再加上确实被加入工程的 `java.lang`。调用不会落到同名类。恰好一个候选才是 `Resolved`，这条决定和 `ResolveClassUtil.resolveClass` 相同。作用域处理器不是 `ClassResolverProcessor` 的翻译。

`ResolveStatus` 还有 `Unresolved`、`Ambiguous`、`OverloadNotResolved`、`SignatureNotCompared`、`Cycle`、`NotDetermined`、`ReceiverNotBound`、`StaticImportNotApplied`、`Package`、`ConstructorRefNotBound`。含义以 README 的表为准。访问检查覆盖 public、private、无修饰符的包访问、简化的 protected，以及互相矛盾的标志。`static` 和实例没有区分。JLS 6.6.2 里限定类型那条额外规则没有做。

索引只在 `Class` / `Interface` / `Enum` / `Record` 上压类型栈。字段索引用 `direct_ident` 的第一个标识符。类型实参和数组维度在 `read_type` / `type_dotted` 里被丢掉，源码方法形状是参数类型名拼出来的字符串。

### class 读取和继承查找

`src/classfile.rs` 用 cafebabe 0.9.0 读 class，`parse_bytecode` 为 false，不跑字节码，也不调用 JVM。这不是 IntelliJ 的 `StubBuildingVisitor`（ASM `ClassVisitor`）或 `ClsClassImpl`。

读到的内容：二进制名、超类、接口、字段和方法描述符、原始 `Signature` 属性、访问标志、major/minor。major 接受 45 到 71；major 至少 56 时，minor 只接受 0 或 65535。`<init>` 会留下但不参与选择，`<clinit>` 丢掉。泛型签名只存储，不实例化。二进制名里的 `$` 按 javac 的嵌套分隔符改成 `.`，这是 README 写明的假设。

`add_class_bytes` 登记一个 class，同一 origin 再次加入会替换。`add_class_directory` 读目录下的 `*.class`，不跟随符号链接，不打开 JAR；其中一个文件失败时，这次调用不改已登记的 class。畸形输入返回 `Truncated`、`BadMagic`、`BadConstantPool` 或 `UnsupportedVersion`，审查时没有在这些输入上 panic。`public` 与 `private` 同时置位是 `Access::Unspecified`，查找为 `NotDetermined`。

继承查找走索引里的 `extends` / `implements`，源码和 class 文件在同一张表里。这不是 `PsiClass.getSuperTypes`。没有写超类的源码类会记下 `java.lang.Object`；`enum` 记下 `java.lang.Enum`；`record` 记下 `java.lang.Record`；接口把 `java.lang.Object` 记成超类，`extends` 列表记到接口边。这些类型的成员只有在该类型真的被加入之后才出现。class 文件的超类来自 class 文件本身：没有超类的 class 文件形式 `Object` 不会再被装上 `java.lang.Object`。

同名方法按记录到的描述符或源码参数列表分组，较近的同形方法隐藏较远的；不同形状留下 `OverloadNotResolved`。源码形状和 class 描述符不互相比较，结果是 `SignatureNotCompared`。不按实参类型挑重载，也不取第一个候选。

### 和 IntelliJ 参照的对应

| 部分 | 在这个 crate 里的位置 |
| --- | --- |
| 花括号平衡 | 重实现 `SyntaxBuilderUtil.checkBraceBalance` |
| lambda 的 `->` 前瞻 | 重实现 `parseLambdaAfterParenth` 的决定 |
| 坏语句只吃一个 token | 重实现 `StatementParser.parseStatements` 的恢复方式 |
| 恰好一个类候选 | 与 `ResolveClassUtil.resolveClass` 相同的决定 |
| 节点范围 | 独立绿树。前导空白留在父节点上 |
| 方法引用 `::` | 独立 parser |
| `PrattExpressionParser` 整体、`JavaParser`、`ClassResolverProcessor`、PSI、stub、stub index、find-usages | 没有移植 |
| class 文件 | cafebabe，不是 ASM stub |
| 超类成员查找 | 对索引边的独立遍历 |

没有 stub，没有持久化的名字索引，没有接 jdtls。后续阶段在 README 里写成：先按元数再按类型做重载，然后实例化 `Signature`，再做引用查找和一次一种重构。测试通过不等于这些阶段已经完成。

## 3. 风险与优先级

概括 [审查记录](./REVIEW-74abe11a.md)。优先级按那次已经跑出的反例。14950 次编辑里 660 次与全量树不一致，只是那 10 个模板、19 种插入和单字符删除的结果，不是项目整体错误率，也不能外推成无限 fuzz。字符串、注释、文本块、泛型 `>>`、lambda 和普通双方法那些模板在同一次搜索里是 0。不一致集中在未闭合注解实参（393）、try/catch（191）、enum 体（61）、匿名类 / 残缺语句（15）。

### 先处理：默认增量解析和 `Project::edit`

`apply_edit` 在花括号平衡时直接拼接片段。它不要求片段的 UTF-8 长度等于被替换的切片，也不和全量树比较。`Project::edit` 把这棵树存进工程。因此默认编辑路径可以和全量解析不一致，也可能丢掉节点。`apply_edit_verified` 能把审查里的脚本化反例拉回全量树，但默认路径不走它。

已经跑出的高风险例子：

- 注解前瞻 `Look::skip_annotation` 按圆括号深度吞 token，包括 `}`。片段在方法体的 `}` 处遇到 EOF，全量解析还能看见方法后面的 `)`。空插入也会从 `LocalVar` 变成 `Error` + `CallExpr`，`tokens_cover_text` 仍为真。
- `parse_enum_body` 在第一个没有逗号的常量后停止。`enum E { A { int x = 1; } ; int y = 2; }` 在 `{` 后插入 `a` 时，增量树根长度 10，源码长度 41，`int y` 不在树上。`Project::edit` 会保存这棵树，后面的名字索引看不到 `y`。
- catch 恢复在片段和全文件里对不上。花括号仍平衡，字节覆盖仍成立，树不同。

只检查长度能挡掉 enum 丢节点，挡不住注解前瞻。以后的测试要直接打 `apply_edit` 和 `Project::edit`。

审查还记了低严重性的偏移问题：合法样例、`???`、`List<List<String>>`、emoji 加 ZWJ 上，token 文本等于源码切片；缺 token 时 `expect` 会做出长度为 0 的 `Error`。`€` 和 ZWJ 收成 `ErrorToken`，和这个 lexer 自己的字符集一致，和 JLS 的 `JavaLetter` 不一致。`\u` 转义缺失时，增量路径和全量路径用同一个 lexer，两棵树一致，但都不是 Java。

### 先处理：多处绑定错误地返回 `Resolved`

对照是 JLS 和 javac 21。这些反例不在现有测试里。

- 逗号后面的字段没有进索引。`int a, b` 的 `b` 是 `Unresolved`；子类里这个 `b` 会落到超类的同名字段，并返回 `Resolved`。同样写法的局部变量可以绑到 `b`。
- `super.x` 和 `Outer.this` 被当成简单名。局部变量遮蔽字段时，`super.x` 绑到局部变量；`String Outer = null; Outer.this.x` 绑到局部变量 `Outer`。同样遮蔽下 `this.x` 仍是字段。
- 增强 for 的循环变量在冒号左侧的表达式里可见。`for (int i : i)` 把表达式里的 `i` 也绑到循环变量。基本 for 的条件绑到循环变量，审查认为这和 JLS 6.3 一致，没有记成缺陷。
- `Member.shape` 丢掉数组维度和类型实参，于是错误地隐藏。`String[]` 和 `String` 都变成 `String`，`Box[]` 上的 `size` 被 `Resolved` 到 `Box.size`，`length` 是 `Unresolved`。子类 `m(String)` 会单独 `Resolved`，把超类 `m(String[])` 藏掉；同一类里的这两个重载仍是 `Ambiguous`。`List<String>` 和 `List<Integer>` 也被收成同一个 `List`。类型实参目前不能比较时，形状应是 `Unknown`，状态应是 `SignatureNotCompared`。
- 匿名类和 enum 常量体的成员记到外层类型。`new Object() { int secret; }` 和 `enum` 常量体里的 `secret` 在外层方法里是 `Resolved`。enum 自己的成员仍能绑到 enum。
- 类型参数没有作用域。`class T {} class C<T> { T value; }` 里的 `T` 绑到顶层类 `T`。
- 接口字段和方法没有隐式 public。无修饰符被当成包访问。`Base` 的 public 字段和接口字段同时存在时，`VALUE` 只 `Resolved` 到类字段；跨包时接口方法和单独的 `VALUE` 会变成 `Unresolved`。
- 不可见的隐藏字段被跳过，再绑到更远的 public 字段。`B` 里的 `private int f` 或包访问 `int f` 挡住 `A.f` 时，子类里的 `f` 仍 `Resolved` 到 `A.f`。
- 另外两处中等严重性也返回 `Resolved`：JLS 6.6.2 的 protected 限定类型，以及 `C.i` / `C.mi()` 这种静态接收者上的实例成员。record 组件被当成包访问字段，`r.component` 为 `Resolved`，javac 则认为隐式字段是 private。
- 静态星号导入既不解析，也不报 `StaticImportNotApplied`。`import static java.lang.Math.*` 记下的是 `Math`，`max(1)` 为 `Unresolved`。单名静态导入仍是 `StaticImportNotApplied`。

### 先处理：源码 `java.lang.Object` 被误判为 `Cycle`

`declared_supers` 给没有 `extends` 的类一律加上 `java.lang.Object`。源码里的 `package java.lang; class Object` 因此把自己装成超类。`hierarchy` 一旦报 `Cycle`，整次查找被丢掉，包括起点类自己的方法。`Object.toString()` 是 `Cycle` 且目标为空；再放一个普通类后，该类自己的方法和 `toString()` 也都是 `Cycle`。class 文件形式、没有超类的 `Object` 不会这样，现有测试走的是那条路径。真正的 `A extends B` / `B extends A` 报 `Cycle` 是保守行为；`Object` 这条把合法层次也标成环。

### 会带进下一阶段的三处结构问题

审查认为这些选择没有堵死以后的推断和增量索引，但会把当前错误带下去：

- `Member.shape` 已经把 `String[]` 和 `String` 收成同一个字符串。下一阶段若用它做重载或覆盖，会继承错误隐藏。绿树里括号还在，形状要从树重建，不能复用现在的 `Shape::Source`。`ClassSignature.signature` 还留着原始字符串；源码侧的类型实参在 `read_type` 就已经丢了。
- `ResolveStatus` 没有「还没检查 static、protected 限定类型、泛型」的变体，而这些情况已经返回 `Resolved`。`Target` 上没有描述符、static 位和类型实参，调用方无法事后纠正。以后加枚举变体会打断穷尽匹配。
- 绑定每次从树重建，所以还没有一份被锁住的增量索引格式。`Project::edit` 喂给它的是未校验的增量树。enum 那个反例里树比源码短 31 字节，建在这之上的增量索引会记住丢失的声明。

审查明确没有当成缺陷的部分：内层局部变量遮蔽外层；`this.x` 在局部遮蔽下仍是字段；基本 for 的条件是循环变量，循环后不可见；前一个 try 资源在后一个资源的初始化式里可见；lambda 参数遮蔽外层局部；`catch (final Exception e)` 仍能绑到 `e`；菱形继承的字段是单个 `Resolved`；`implements T, T` 不是 `Cycle`；缺失的单类型导入不会落到同名类（比 JLS 更硬，README 已写明）。JAR、完整 JDK、按实参选重载、switch、模块、显式调用类型实参保持未实现。单个泛型方法没有被猜成某个实例化。矛盾访问标志不是 public。十六进制浮点 `0x1.0p1` 会被拆开，随后的声明还在，`p1` 是 `Unresolved`。

这次审查没有覆盖无限 fuzz、逐行对照 IntelliJ、完整 protected 矩阵、nestmate 的全部私有访问、cafebabe 的完整畸形模糊测试，也没有覆盖所有语句形式。它不是完整正确性证明。

## 4. 修复状态

截至 `74abe11a`，审查中的问题都没有修复，也没有针对这些反例的独立复验。现有测试通过不表示这些问题已消失。

上一修复轮次的云端 agent 已出错。那个轮次如果在自己的工作区里改过文件但没有推送，那些改动无法从 GitHub 或本工作区确认。写本文之前，本工作区与 `origin/cursor/java-engine-syntax-fecf` 都停在 `74abe11aec055635c8fec1c60e8861892b7f90f9`，工作区干净。这只说明本工作区没有未提交改动，不能证明另一台机器上从未有过未推送的编辑。

本文所在提交只加交接文档，以及 `crates/java-engine/README.md` 顶部指向本文的一行链接。它不修复引擎。

## 5. 测试

Rust 1.96、edition 2024。`crates/java-engine/rust-toolchain.toml` 把 channel 钉在 `1.96.0`，组件是 `rustfmt` 和 `clippy`。机器上的默认 `rustc` 1.83 编不过 edition 2024，命令要显式使用 1.96。

在 OpenIDEA 仓库根目录，`--locked` 使用仓库根的 `Cargo.lock`（这份 lock 在 `74abe11a` 已包含 `java-engine` 和 `cafebabe`）：

```sh
cargo +1.96.0 fmt -p java-engine -- --check
cargo +1.96.0 clippy -p java-engine --all-targets --locked -- -D warnings
cargo +1.96.0 test -p java-engine --locked
```

脱离 workspace：把 `crates/java-engine` 目录的内容复制到新目录，不要复制 OpenIDEA 根的 `Cargo.toml`、`Cargo.lock` 或 `target/`。在新目录去掉 `-p java-engine`。这里的 `--locked` 使用该目录自己的 `Cargo.lock`。

```sh
cargo +1.96.0 fmt -- --check
cargo +1.96.0 clippy --all-targets --locked -- -D warnings
cargo +1.96.0 test --locked
```

`crates/java-engine/.github/workflows/ci.yml` 只在这个目录成为仓库根之后才会跑上面三步（workflow 里不写 `+1.96.0`，由 toolchain 文件选择）。OpenIDEA 不会执行嵌套在 `crates/` 下的 workflow。

`74abe11a` 上已报告 47 项测试通过：单元 4（`lex` 3 项、`reparse` 1 项）、语法 17、绑定 18、class 7、baseline 1。审查用仓库外的副本、`cargo +1.96.0 test --locked` 得到同一结果。这些测试没有覆盖第 3 节的反例。

本次交接只做了简短验证，没有新增测试，也没有重跑那 47 项集成测试，没有跑 `--all-targets` 的 clippy。验证对象是 `74abe11a` 的 `crates/java-engine` 副本（排除 `target/`），目录 `/tmp/java-engine-handoff`。工具链是 `rustc 1.96.0 (ac68faa20 2026-05-25)`。时间是 UTC，耗时用 `date +%s` 的整秒差。

| 开始时间 | 命令 | 结果 | 耗时 |
| --- | --- | --- | --- |
| 2026-11-10T00:16:25Z | `cargo +1.96.0 fmt -- --check` | 退出码 0 | 不足 1 秒 |
| 2026-11-10T00:16:25Z | `cargo +1.96.0 test --locked --lib` | 4 通过，0 失败。下载并编译 `cafebabe` 0.9.0、`bitflags` 1.3.2、`cesu8` 1.1.0 | 2 秒 |
| 2026-11-10T00:16:27Z | `cargo +1.96.0 clippy --locked --lib -- -D warnings` | 退出码 0 | 1 秒 |

库测试四项是 `lexes_keywords_comments_and_shifts`、`unterminated_string_stops_at_newline`、`string_hides_braces_and_text_block_runs_to_close`、`brace_rule_matches_the_intellij_check`。这只重复了先前 47 项里的单元测试部分。

## 6. 许可与来源

OpenIDEA 仓库根和 `crates/java-engine/LICENSE` 都是 Apache-2.0。crate 的 `NOTICE` 是这份边界的记录。以后每复制或翻译一个文件，都先看那个文件自己的许可头，再决定能不能用。不要用仓库根的一份声明覆盖单个文件。

IntelliJ 侧要分开两份文本：

- 被参照的单个源文件头是 Apache-2.0。`NOTICE` 点名的文件写着 “Copyright 2000-2025 JetBrains s.r.o. and contributors. Use of this source code is governed by the Apache 2.0 license.”（`ResolveClassUtil.java` 的版权行是 2000-2024）。这个文件头才是那些衍生规则的许可。
- intellij-community 仓库根的 `LICENSE.txt` 是另一份 JetBrains Open-Source Build Terms，管的是 IDE 产品构建。它不是上面那些源文件的 Apache-2.0 头，也不能代替逐文件核对。

本 crate 里和那个提交对应的衍生部分只有：`balanced_brace_block`、`lambda_decision` 的决定、`recover_stmt` 的恢复形状，以及「恰好一个类候选」这条决定。`NOTICE` 列出了对应 URL。其余 lexer、parser、绑定和超类遍历是原创。没有复制 IntelliJ `java/java-tests/testData`，没有复制 ASM、`StubBuildingVisitor` 或 `ClsClassImpl`。

依赖：

- `cafebabe` 0.9.0，Kartikaya Gupta，0BSD，上游带 `forbid(unsafe_code)`。仓库：<https://github.com/staktrace/cafebabe>。
- 它的直接依赖 `bitflags` 1.3.2 是 MIT OR Apache-2.0。
- `cesu8` 1.1.0 是 MIT OR Apache-2.0，作者 Eric Kidd；其中一部分改编自 Rust `libcore`，并保留那个项目的许可。
- `NOTICE` 写明没有更深的传递依赖，这些 crate 都不启动 JVM。

class fixture：`tests/fixtures/classes/Lib.class` 是按 JVMS §4 组装的 class 文件，major 61、minor 0。`tests/classfile.rs` 的 `assemble_lib` 必须能再现这些字节。它不是 javac 编译出来的，也不是 IntelliJ 的测试数据。`tests/fixtures/` 以及 `tests/bind.rs`、`tests/classfile.rs` 里的源码是为本 crate 写的。

## 7. 新仓库迁移

现在没有新仓库 URL。拿到真实 URL 之前，不要在 `Cargo.toml` 里写 `repository`。`publish` 保持 false，不要发到 crates.io。

迁移时只把 `crates/java-engine` 的内容放到新仓库根目录。根上要有 `Cargo.toml`、`LICENSE`、`NOTICE`、`README.md`、`rust-toolchain.toml`、`src/`、`tests/` 和 `.github/workflows/ci.yml`。不要复制 OpenIDEA 根的 `Cargo.toml`、`Cargo.lock` 或 `target/`。嵌套 workflow 只有在文件位于新根时才会启动。

新仓库 CI 变绿之前，保留 OpenIDEA 里的这份副本。从 OpenIDEA workspace 删掉它是更后面的改动。

本文和审查记录放在 OpenIDEA 的 `docs/rust-java-engine/`，不在 crate 目录里。`README.md` 顶部的相对链接在拆出之后会失效。迁移时把这两份文档一并拷走，或改掉那一行链接。那一步仍然不设置 `repository`，除非 URL 已经是真实仓库地址。

## 8. 给 Codex 的启动提示词

下面这段可以直接粘贴。

```text
你接手 OpenIDEA 里的 Rust Native Java Analysis Engine，只改 crates/java-engine 里为了修好已知缺陷所必需的代码。不要改 UI，不要替换 jdtls，不要把这个分支合并进 main，不要重写整个 IDE。

仓库：https://github.com/yangkangbug/openidea
分支：cursor/java-engine-syntax-fecf
PR：https://github.com/yangkangbug/openidea/pull/1 （当前不可合并）
引擎代码的审查基线：74abe11aec055635c8fec1c60e8861892b7f90f9

先读：
- docs/rust-java-engine/HANDOFF.md
- docs/rust-java-engine/REVIEW-74abe11a.md
- crates/java-engine/README.md
- crates/java-engine/NOTICE

若分支 head 比 74abe11a 新，先看多出来的提交是不是只有交接文档。审查列出的问题在 74abe11a 都没有修复，也没有独立复验。上一修复轮次可能留在别的机器上的未推送改动无法确认，不要假设它们已经存在。不要把现有实现说成 IntelliJ PSI 移植，也不要声称有性能收益。IntelliJ 参照提交是 840d3be11dfdeada533d05052008b48816b6cc4e。复制或翻译任何上游文件之前，逐文件核对许可：单个源文件头的 Apache-2.0，和 intellij-community 根目录的 JetBrains Open-Source Build Terms，不是同一份授权。

运行时不依赖 JVM，也不经过 JNI 或 LSP。本阶段不是完整 IDE。用户希望以后把 crates/java-engine 的内容挪到独立仓库根目录，但还没有新仓库 URL。新仓库 CI 变绿前保留 OpenIDEA 里的副本。拿到真实 URL 之后再写 Cargo.toml 的 repository 字段。

按这个顺序做，完成一步再做下一步：
1. 先复现审查里的高风险反例。直接打 apply_edit 和 Project::edit，不要只打 apply_edit_verified。14950 次编辑里 660 次不一致，只说明那一组模板的结果，不是项目整体错误率。
2. 让默认编辑路径可靠，和全量树一致。片段长度不等于切片，或者增量树和全量树不同时，退回已经写好的 verified 比较或全量解析。空编辑也不允许改掉树的形状，更不能丢掉源码里的节点。
3. 保留类型信息。Member.shape 不能再把数组维度和类型实参剥掉。暂时不能比较的形状用 Unknown，状态用 SignatureNotCompared。不要复用现在的 Shape::Source 字符串去做重载或覆盖。
4. 修正作用域、继承和 Object。包括逗号后的字段、super 和限定 this、增强 for 的表达式作用域、匿名类和 enum 常量体、类型参数遮蔽、接口隐式 public、不可见隐藏字段，以及源码 java.lang.Object 被当成自己的超类后整次查找变成 Cycle。这些路径现在会错误地返回 Resolved 或 Cycle。
5. 用独立于现有通过测试的探针重新复验，并记录命令、结果和 Rust 1.96 / edition 2024。现有 47 项测试没有覆盖这些反例。

在这五步完成之前，不要扩展重载选择、泛型实例化、JAR 或索引，也不要重写整个 IDE。
```
