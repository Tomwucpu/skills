# 各技术栈定向单测命令速查

先看项目根目录的脚本定义（`package.json`、`Cargo.toml`、`pyproject.toml`、`Makefile`、`pom.xml`、`build.gradle`、`*.csproj`），优先复用项目测试入口并附加原生过滤参数；若封装脚本吞参数、默认开启 watch 或捆绑了集成/E2E/coverage，直接调用底层 runner。

## 通用核查与避坑清单

1. **防 watch 挂起**：显式传单次运行参数（Vitest `--run`、Jest `--watchAll=false`）或前置 `CI=true`。
2. **防 0 用例假绿**：跑完必须核实输出里的**已执行用例数 > 0**；filter 未命中导致 0 passed 但退出码为 0 时一律视为**未验证**，绝不当作通过。
3. **严格隔离集成 / E2E**：日常默认限定纯单测目录、crate `--lib` 或 marker，排除 `integration` / `e2e` 套件；必要时关闭默认 coverage 开销（`--coverage=false` / `--no-cov`）。
4. **防退化为全量与扇出超限**：观察输出的测试文件数/用例数，若命中文件数超过 **15 个**或跨越 **3 个以上直接下游包**，立即按高爆炸半径降级为 1–3 个冒烟单测并向用户建议全量。

## Monorepo / 多包仓库定向过滤

先定位改动所属子包（`packages/*`、`crates/*`、`apps/*`），将作用域收敛到该子包及直接依赖包（<= 3 个）：

- **pnpm workspace**：
  ```bash
  pnpm --filter <pkg-name> exec vitest run path/to/foo.test.ts
  # 或复用子包脚本（留意是否需要 `--` 透传参数）
  pnpm --filter <pkg-name> test -- path/to/foo.test.ts
  ```
- **Turborepo**（避免无 `--filter` 全仓执行）：
  ```bash
  pnpm exec turbo run test --filter=<pkg-name> -- path/to/foo.test.ts
  ```
- **Nx**（避免日常执行 `nx run-many`）：
  ```bash
  pnpm exec nx test <project-name> --testFile=path/to/foo.test.ts
  ```

## JavaScript / TypeScript

### Vitest

- **按改动源码追依赖图（共享层首选，排除集成/E2E）**：
  ```bash
  pnpm exec vitest related <file1> <file2> --run --exclude '**/e2e/**' --exclude '**/*.integration.*'
  ```
- **指定单测文件（内部改动 / 改测试本身）**：
  ```bash
  pnpm exec vitest run path/to/foo.test.ts
  # 若项目默认开启覆盖率，可补 `--coverage.enabled=false`
  ```
- **按单个用例名过滤**：
  ```bash
  pnpm exec vitest run path/to/foo.test.ts -t "case name"
  ```

### Jest

- **按改动源码追依赖图（禁用 watch 与默认覆盖率）**：
  ```bash
  npx jest --findRelatedTests <file1> <file2> --watchAll=false --coverage=false --testPathIgnorePatterns="e2e|integration"
  ```
  > 不要盲目附加 `--passWithNoTests` 掩盖 0 用例；若输出无匹配测试，须按「无对应单测」如实汇报。
- **指定单测文件 / 用例**：
  ```bash
  npx jest path/to/foo.test.ts -t "case name" --watchAll=false --coverage=false
  ```

### Bun (`bun test`)

- **指定单测文件**：
  ```bash
  bun test path/to/foo.test.ts
  ```
- **按用例名过滤**：
  ```bash
  bun test path/to/foo.test.ts -t "case name"
  ```

### Node.js 原生 (`node --test`)

- **指定单测文件**：
  ```bash
  node --test path/to/foo.test.mjs
  ```
- **按用例名过滤**：
  ```bash
  node --test --test-name-pattern="case name" path/to/foo.test.mjs
  ```

## Rust (Cargo / Workspace)

避免在日常修改时直接执行 `cargo test --workspace` 或裸 `cargo test -p <crate>`（裸命令会顺带编译并执行 `tests/` 集成测试与 doc-tests）。

- **指定单个 crate 的纯库单元测试（首选）**：
  ```bash
  cargo test -p <crate-name> --lib
  ```
- **缩小到单个模块或测试函数名**：
  ```bash
  cargo test -p <crate-name> --lib <module_or_test_name>
  ```
- **二进制 crate 内部单元测试**：
  ```bash
  cargo test -p <crate-name> --bin <bin-name> <filter>
  ```
- **共享 crate 改了公共 API 时**：先跑被改 crate 的 `--lib`，再按 `Cargo.toml` 中直接声明依赖它的下游 crate（<= 3 个）追加 `cargo test -p <downstream-crate> --lib <relevant_filter>`；超过 3 个直接下游 crate 时按高爆炸半径降级。
- **窄例外（仅当本次直接修改/新增了 `tests/<name>.rs` 集成测试文件本身时）**：
  ```bash
  cargo test -p <crate-name> --test <integration_test_file_stem>
  ```

## Python (pytest)

- **指定单测文件（排除集成/E2E 标记）**：
  ```bash
  pytest tests/unit/test_foo.py -m "not integration and not e2e"
  # 若项目默认开启 pytest-cov，可追加 `--no-cov`
  ```
- **指定单个测试类 / 函数（node id）**：
  ```bash
  pytest tests/unit/test_foo.py::TestFoo::test_bar
  ```
- **按关键字过滤**：
  ```bash
  pytest tests/unit/ -k "keyword" -m "not integration and not e2e"
  ```
- 注意：pytest 命中 0 个用例时退出码为 `5`（`no tests collected`），需视为未验证而非通过。

## Go

- **指定单个包（`-short` 跳过慢速/集成用例）**：
  ```bash
  go test -short ./internal/foo
  ```
- **指定单个测试函数 / 子测试**：
  ```bash
  go test -short ./internal/foo -run '^TestBar$'
  go test -short ./internal/foo -run '^TestBar$/subcase'
  ```
- 注意：`-run` 未匹配到任何用例时退出码仍为 0（会输出 `testing: warning: no tests to run`），必须核查实际执行用例数 > 0。

## Java (Maven / Gradle)

### Maven (Surefire，仅跑单测，避免日常执行 `mvn verify`)

- **指定测试类（强制 0 用例报错）**：
  ```bash
  mvn test -Dtest=FooTest -DfailIfNoTests=true
  # 多模块项目追加 `-pl <module>`
  ```
- **指定单个测试方法**：
  ```bash
  mvn test -pl <module> -Dtest=FooTest#barMethod -DfailIfNoTests=true
  ```

### Gradle（仅跑 `test` 任务，避免日常执行 `check` / `integrationTest`）

- **指定测试类 / 方法**：
  ```bash
  ./gradlew :subproject:test --tests "com.example.FooTest"
  ./gradlew :subproject:test --tests "com.example.FooTest.barMethod"
  ```

## .NET (`dotnet test`)

- **指定单测项目并按类/方法过滤**：
  ```bash
  dotnet test tests/Foo.UnitTests/Foo.UnitTests.csproj --filter "FullyQualifiedName~FooServiceTests"
  dotnet test tests/Foo.UnitTests/Foo.UnitTests.csproj --filter "FullyQualifiedName~FooServiceTests.ShouldReturnExpected"
  ```
- **按 Trait/Category 排除集成与 E2E 测试**：
  ```bash
  dotnet test tests/Foo.UnitTests/Foo.UnitTests.csproj --filter "Category!=Integration&Category!=E2E"
  ```
- 注意：核实输出中的 `Total tests` > 0，防止 `--filter` 拼写错误导致 0 用例假绿。
