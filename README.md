# RattleFun

这是 `preview-1` 的 Rattle 学习仓库。Docker 发布的 CLI 使用 Rattle 原生 crate 和显式 AnTT 证明；仓库另保留一个普通 Rust 方言版本作为行为参考。

> [!IMPORTANT]
> Dockerfile 从 `verified/` 复制同一份 Rattle 源码和 AnTT 证明，使用 `rattle-run --proved` 验证成功后才生成镜像里的 CLI。`.github/workflows/rattle-prove.yml` 对该 crate 做证明与行为检查；`.github/workflows/rattle.yml` 只检查 `src/main.rs` 这个普通 Rust 参考版本。
> 证明覆盖 `half`、`divide` 及其调用义务，不代表标准输入解析、所有程序行为或整个仓库都已形式化验证。

## 仓库内容

| 路径 | 说明 |
|---|---|
| [`src/main.rs`](src/main.rs) | 同一 CLI 的普通 Rust 方言参考实现；不用于 Docker 发布 |
| [`.github/workflows/rattle.yml`](.github/workflows/rattle.yml) | 用普通 `rustc` 检查 Rust 参考实现，不是证明检查 |
| [`Dockerfile`](Dockerfile) | 用完整 Rattle 工具链以 `--proved` 编译 `verified/`，再把静态二进制放入 `scratch` |
| [`.dockerignore`](.dockerignore) | 保留 Docker 所需的 `verified/src` 与 `verified/proofs`，排除反例 crate、CI、文档和本机文件 |
| [`.github/workflows/docker.yml`](.github/workflows/docker.yml) | 构建 amd64 镜像并推送到 GHCR |
| [`verified/src/main.rt`](verified/src/main.rt) | 带前置与后置条件的 Rattle crate：展示输入约束和除零安全 |
| [`verified/proofs/Lib.antt`](verified/proofs/Lib.antt) | 手写 AnTT 证明：从调用前置条件推出除数非零，并证明后置条件与具体调用点 |
| [`verified/rejected/src/main.rt`](verified/rejected/src/main.rt) | 反例：调用 `divide(10, 0)`，证明检查必须拒绝未满足前置条件的调用 |
| [`verified/BUILD.bazel`](verified/BUILD.bazel) | 把 `verified/` 接进 Bazel 的 `rattle_binary` 规则（**尚未构建验证**，见下文） |
| [`.github/workflows/rattle-prove.yml`](.github/workflows/rattle-prove.yml) | 用与 Dockerfile 相同 digest 的完整工具链检查证明、反例和 CLI 行为 |
| [`BUILD.bazel`](BUILD.bazel) | 为将来在受支持的 Rattle 环境中构建而保留的 `rattle_binary` 目标 |
| [`MODULE.bazel`](MODULE.bazel) | 指向固定版本 Rattle 源码的 Bazel 模块覆盖配置（尚未在本仓库中完成构建验证） |

## 示例行为

```rust
fn half(even: u8) -> u8 {
    even / 2
}
```

`main` 从标准输入读取一行，用 `trim().parse::<u8>()` 解析后打印结果：

| 输入 | 输出 | 说明 |
|---|---|---|
| `8` | `half(8) = 4` | 正常路径 |
| `7` | `half(7) = 3` | 无符号整数除法向下截断，`half(7)` 不会 panic |
| `255` | `half(255) = 127` | `u8` 上限内 |
| `not-a-number`、空输入或超过 255 | panic（`unwrap()`） | 两个 CLI 版本都保留了原示例的 `unwrap()` 行为 |

这份 Rust 参考代码没有 `requires` / `ensures` 契约；Docker 发布的 Rattle 版本则在 `verified/` 中实现并证明相同的 CLI。

## 无需配置环境：用 Docker 镜像运行

镜像已发布在 GitHub Container Registry。使用者**只需要装 Docker**，不需要 Rust、Cargo、Bazel 或 Rattle 工具链。

| 项目 | 值 |
|---|---|
| 镜像 | `ghcr.io/preview-1/rattlefun` |
| 标签 | `latest`（默认分支最新）、`vX.Y.Z`（tag）、`sha-<commit>`（可复现） |
| 架构 | **只有 `linux/amd64`**。Rattle 编译器只有 x86-64 版本（需要 AVX2），无法产出 arm64 产物 |
| 基础镜像 | `scratch`（空镜像，无 shell、无包管理器） |
| 构建工具 | 完整 Rattle 工具链（非官方镜像，按 digest 固定，并以 `--proved` 构建） |
| 运行用户 | `65532:65532`（非 root） |
| 端口 | 无。这是一个从标准输入读一行的命令行程序，不监听端口 |
| 环境变量 | 无 |
| 数据卷 | 不需要，程序不写文件 |

两点需要说清楚：

1. 镜像编译的是 [`verified/src/main.rt`](verified/src/main.rt) 和 [`verified/proofs/Lib.antt`](verified/proofs/Lib.antt)；输入读取、`half` 实现和证明属于同一个 Rattle crate。
2. Docker 构建阶段使用完整工具链运行 `rattle-run --proved --build-only`。若合约或 AnTT 证明不通过，镜像构建就会失败；最终的 `scratch` 镜像只包含证明通过后生成的 CLI，不包含编译器。

### 1. 关于 GHCR 登录（当前不需要）

`ghcr.io/preview-1/rattlefun` 目前是 **public** 包，`docker pull` 和 `docker run` 都能匿名执行，不需要登录。

只有在下面两种情况才需要登录：fork 后用自己的账号重新推送（GitHub 新建的包默认是 **private**），或者把这个包的可见性改回 private。

```bash
# 用户名填 GitHub 用户名，密码填一个带 read:packages 权限的 PAT
echo "$GHCR_TOKEN" | docker login ghcr.io -u preview-1 --password-stdin
```

只想拉取镜像的话，个人访问令牌只需要 `read:packages` 权限，不必给仓库写权限。

### 2. 拉取并运行

```bash
docker pull ghcr.io/preview-1/rattlefun:latest

# 必须加 -i：程序从标准输入读取
printf '8\n' | docker run --rm -i ghcr.io/preview-1/rattlefun:latest
```

输出：

```
half(8) = 4
```

其它输入：

```bash
printf '7\n'   | docker run --rm -i ghcr.io/preview-1/rattlefun:latest   # half(7) = 3
printf '255\n' | docker run --rm -i ghcr.io/preview-1/rattlefun:latest   # half(255) = 127
```

非法输入会让程序 panic，退出码为 `132`（这个镜像是 Rattle 编出来的，panic 以 `SIGILL` 结束，即 `128 + 4`；同一份源码用 `rustc` 编出来的 `preview-1/Rattle-practice` 镜像是 `101`）：

```bash
printf 'not-a-number\n' | docker run --rm -i ghcr.io/preview-1/rattlefun:latest
echo "exit=$?"   # exit=132

# 不加 -i 时容器的 stdin 是 /dev/null，读到空串，同样 panic（exit=132）
docker run --rm ghcr.io/preview-1/rattlefun:latest
```

在 Apple Silicon 或其它 arm64 机器上，Docker 会用模拟运行这个 amd64 镜像，命令完全相同，只是多一层转译：

```bash
docker run --rm --platform linux/amd64 -i ghcr.io/preview-1/rattlefun:latest
```

镜像没有该程序的参数、环境变量和挂载目录，所以 `docker run` 不需要 `-e`、`-v`、`-p`。需要从文件喂输入时用 shell 重定向即可：

```bash
echo 42 > input.txt
docker run --rm -i ghcr.io/preview-1/rattlefun:latest < input.txt   # half(42) = 21
```

### 3. 查看日志与停止容器

这是一次性批处理程序，读完一行就退出，正常用法是 `--rm` + 管道，容器会自己结束。要保留容器排查时：

```bash
docker run -d -i --name rattlefun ghcr.io/preview-1/rattlefun:latest

echo 8 | docker attach rattlefun     # 送入输入，程序打印后退出

docker logs rattlefun                # 查看标准输出
docker logs -f rattlefun             # 持续跟随
docker stop rattlefun                # 停止
docker rm rattlefun                  # 删除容器
```

注意：`scratch` 镜像里没有 shell，`docker exec -it rattlefun sh` 之类命令会失败——镜像只包含那一个静态二进制。

### 4. 与 Rattle-practice 一起运行（可选）

本仓库与 [`preview-1/Rattle-practice`](https://github.com/preview-1/Rattle-practice) 的镜像**互不依赖**，不需要容器网络，也不需要互相访问：两者都是独立的命令行程序，各自读 `stdin` 写 `stdout`。因此没有 `depends_on`，也没有共享网络或数据卷。

如果只是想把两个镜像放在一个 compose 文件里统一管理，可以这样写（保存为 `compose.yaml`）：

```yaml
services:
  rattle-practice:
    image: ghcr.io/preview-1/rattle-practice:latest
    stdin_open: true
    profiles: ["tools"]

  rattlefun:
    image: ghcr.io/preview-1/rattlefun:latest
    platform: linux/amd64      # Rattle 产物只有 x86-64
    stdin_open: true
    profiles: ["tools"]
```

```bash
# -T 关闭 TTY 分配，否则管道输入会被 compose 拒绝
printf '8\n'   | docker compose run --rm -T rattle-practice
printf '255\n' | docker compose run --rm -T rattlefun

docker compose logs -f        # 查看日志
docker compose down           # 停止并清理
```

`profiles` 让这两个服务不会在 `docker compose up` 时被自动拉起——它们是需要输入的一次性命令，用 `docker compose run` 调用才符合语义。

### 5. 自己构建

```bash
docker build -t rattlefun:local .
printf '8\n' | docker run --rm -i rattlefun:local
```

构建阶段需要完整 Rattle 镜像（数 GB）；最终镜像仍是 `scratch`，只包含 CLI 二进制。`verified/rejected/` 被 `.dockerignore` 排除，不参与生产构建。

## CI 实际做什么

[工作流](.github/workflows/rattle.yml) 在 `push`、`pull_request` 和手动触发时运行一个 `ubuntu-24.04` 作业：

1. 用普通 `git` 检出当前提交，不依赖第三方 Action；
2. 用 `rustc --edition=2021 -O src/main.rs` 编译；
3. 运行程序，检查输入 `8`、`7`、`255` 的输出；并确认非法输入会触发 `unwrap()` 的 panic。

这套检查只验证 Rust 参考程序的行为；它不构建 Docker 生产二进制，也不检查 AnTT 证明。生产 CLI 的证明和运行检查由 `rattle-prove.yml` 与 Dockerfile 完成。

另有 [`.github/workflows/docker.yml`](.github/workflows/docker.yml)：在 push 到 `main`、打 `v*` 标签和手动触发时，构建并推送 `linux/amd64` 镜像；`pull_request` 只构建不推送。Dockerfile 自身先对将要打包的同一份 `verified/` 源码执行 `--proved`，发布作业之后再通过镜像测试输入 `8`、`7`、`255`。登录使用 GitHub 自动注入的 `GITHUB_TOKEN`，仓库不存 PAT 或密钥。

## 合约证明（`verified/`）

[`verified/src/main.rt`](verified/src/main.rt) 是 Docker 生产 CLI 的源码。`main` 从 stdin 读入一个 `u8` 并调用有契约的 `half`；`half` 再调用要求非零除数的 `divide`：

```rattle
#[total]
fn divide(numerator: u8, denominator: u8) -> u8
    requires { denominator > 0 }
    ensures { result ≡ numerator / denominator }
{
    numerator / denominator
}
```

`divide` 展示了比“只接受偶数”的 `half` 更实际的约束：除数非零是避免除法 panic 的必要条件。`#[total]` 要求函数不会 panic，`requires` 则把“除数大于零”变成每个调用点必须满足的编译期义务。`verified/rejected/` 故意调用 `divide(10, 0)`，证明工作流会确认 Rattle 因前置条件未满足而拒绝它；不是只检查一个手工写的预期输出。

原有的 `half` 合约仍保留作对照：

```rattle
#[total]
fn half(n: u8) -> u8
    ensures { result ≡ n / 2 }
{
    divide(n, 2)
}
```

[`verified/proofs/Lib.antt`](verified/proofs/Lib.antt) 显式回答 Rattle 生成的目标；下面摘录了关键的证明组合：

```antt
from RattleGenerated.Prelude use ThisTarget, ◌/◌
mod proofs ⦃this_target : ThisTarget⦄ where

use Rattle.verified.crate.needs as needs

pub divide-nonzero_div-result {𝓁} : needs.divide-nonzero_div-result-goal {𝓁}
divide-nonzero_div-result known = known.requires

pub divide-returns {𝓁} : needs.divide-returns-goal {𝓁}
divide-returns known = λ i. known.args.numerator / known.args.denominator

pub half-divide-requires {𝓁} : needs.half-divide-requires-goal {𝓁}
half-divide-requires known = grind_qf

pub half-returns {𝓁} : needs.half-returns-goal {𝓁}
half-returns known = known.divide.ensures.value
```

`known.requires` 将 `divide` 调用者已证明的非零条件交给函数体的除零安全目标；`half-divide-requires` 证明 `half` 传入常数 `2` 满足该条件；`half-returns` 则复用被调用函数的后置条件。证明因此直接连接实现中的函数调用，而不只是对两个相似表达式分别做注释。

**证明的内容**：`divide` 只允许非零除数；`half` 对所有 `u8` 返回向下取整的一半，并通过 `divide(n, 2)` 实现。`main` 的运行时代码和这两个函数一起从同一个 crate 编译。

**这份示例的诚实局限**：`ensures` 仍描述与函数实现一致的直接性质；证明没有规定输入格式、非法输入行为或整个程序的完整 I/O 规格。`main` 是 `#[unconfined]`，可以因 `unwrap()` 对非法输入 panic。

**未被证明的内容**：Rust 参考实现 [`src/main.rs`](src/main.rs) 与生产 crate 是否始终行为一致；标准输入解析和输出的完整功能规格；上述函数之外的一切。

两个语法约束值得记下来，它们是改代码时最容易踩的坑：

1. `#[total]` 表示"不 panic 且会终止"，而且 **total 代码不做 IO**，所以它只能加在纯函数上；
2. 带 `println!` 的 `main` 会做 IO，必须是 `#[unconfined]`，因此 **`main` 不能是 `#[total]`，也不能带 `ensures`**。合约只能挂在被调用的纯函数上。

### 实测记录

`rattle-prove` 作业在提交 `62f6d00` 上通过（约 1 分钟，其中证明检查 6 秒），`Check contracts and proofs` 步骤只有两行输出：

```
▶ Run rattle-run --proved --build-only -o /tmp/half-verified verified
/github/home/.cache/rattleup/verified-7b62135dda54101e/verified.bin
```

早期版本曾用 `default_tactic = auto` 并要求 `half` 只接受偶数；当前版本改为显式 AnTT 证明，并让 `half` 通过有非零前置条件的 `divide(n, 2)` 支持所有 `u8` 输入。

这条路上踩过的两个坑，按出现顺序：

1. **只写合约不写证明**：`rattle-run` 会报 `half has goals that proofs/ doesn't answer`，并打印目标
   `⟦result ≤ even⟧ where even = args.even, result = args.even / 2`——合约被正确解析，但没有答复。
2. **`proofs/Lib.antt` 顶层写 `///` 注释**：AnTT 把它当成声明头，报
   `this is neither a signature ... nor a definition`。该文件只保留声明本身即可。

这些历史记录说明了为什么最初采用自动 tactic；现在的证明文件展示了显式目标、已知前置条件以及 AnTT 证明项之间的对应关系。

### 测试

`verified/src/main.rt` 里有六个 `#[test]`：四个检查 `half`，两个检查 `divide`。Rattle 在**构建 crate 时**连同 `#[test]` 函数一起做证明检查，所以这些 `assert_eq!` 本身也要被证明器接受。

真正**执行**这些 `#[test]` 断言仍需要 `bazel test`，而 Rattle 镜像不含 Bazel。CI 另外对同一份已证明的 CLI 喂入典型输入，检查外部可观察行为：

```yaml
run: |
  check() {
    actual=$(printf '%s\n' "$1" | rattle-run --proved -o /tmp/half-run verified)
    test "$actual" = "$2"
  }
  check 8 'half(8) = 4'
  check 7 'half(7) = 3'
  check 255 'half(255) = 127'
```

实测 stdout：

```
half(8) = 4
half(7) = 3
half(255) = 127
```

在装有 Bazel 与完整 Rattle 工具链的环境里，等价的测试命令是 `bazel test //verified:...`。**该命令没有在本仓库 CI 中运行过**，请不要据此认为 `bazel test` 已通过。

### 与 Bazel 的接线

`verified/BUILD.bazel` 声明了 `verified/` 这个包的 `rattle_binary` 目标（`//verified:half-verified`，依赖 `@rattle//library/std`），模块解析沿用仓库根 `MODULE.bazel` 里对 Rattle 源码归档的 pin。

这条规则**尚未在本仓库中构建验证**，原因和 `bazel test` 相同：CI 用的镜像不含 Bazel，而补齐 Bazel 意味着把 Rattle 从源码自举（4–6 小时 / 12 核 / 32 GiB）。所以当前状态是「接线完成、构建未验证」，与仓库里既有的根 `BUILD.bazel` 目标处于同一状态。

## 从证明到实际执行的二进制

“证明通过”与“用户运行的二进制就是被证明实现的产物”是两个不同问题。当前 Docker 构建把生产源码、证明和产物连接在同一条构建链中：

```text
verified/src/main.rt + verified/proofs/Lib.antt
                  │
                  ▼
        rattle-run --proved --build-only --release
                  │
          成功后生成 /src/half
                  │
                  ▼
       COPY --from=build /src/half
                  │
                  ▼
 scratch 镜像中的 /usr/local/bin/half
```

具体来说：

1. [Dockerfile](Dockerfile) 从固定 digest 的完整 Rattle 工具链镜像开始，只把 `verified/src` 和 `verified/proofs` 复制到构建阶段。
2. `rattle-run --proved --build-only --release -o /src/half /src/verified` 对该 crate 执行证明检查并生成可执行文件。证明失败时，`RUN` 失败，后续的镜像阶段不会产出发布镜像。
3. 最终阶段从**同一个构建阶段**复制 `/src/half` 到 `scratch` 镜像。最终容器不会再编译另一份源码，也不包含编译器。
4. [rattle-prove.yml](.github/workflows/rattle-prove.yml) 使用与 Dockerfile 相同 digest 检查证明，并检查反例 crate 是否因 `divide(10, 0)` 不满足前置条件而被拒绝；[docker.yml](.github/workflows/docker.yml) 则在构建/发布后运行镜像，检查 `8`、`7`、`255` 的输出。

因此，本仓库目前解决的是**证明输入与 Docker 生产构建输入不一致**的问题：生产镜像使用 `verified/` 这份经 `--proved` 检查的 crate，而不是用另一个文件重新实现后打包。`src/main.rs` 是普通 Rust 方言参考实现；它由 [rattle.yml](.github/workflows/rattle.yml) 单独编译和做行为冒烟测试，**不是 Docker 镜像的源码，也没有被 Rattle 证明**。两份实现当前行为一致，不代表以后自动保持一致。

### 保证范围与信任边界

| 问题 | 当前方案能说明什么 |
|---|---|
| 证明的 crate 是否也是生产镜像的源码 | 是。Docker 构建复制 `verified/src` 和 `verified/proofs`，并对该 crate 执行 `--proved`。 |
| 证明通过后是否构建了最终镜像中的程序 | 是。Dockerfile 把同一构建阶段生成的 `/src/half` 复制进最终镜像。 |
| `divide`、`half` 是否满足 Rattle 中写出的契约 | 对当前 Rattle 证明目标，`--proved` 成功表示证明检查通过；本地和 CI 都会让失败阻断后续构建/检查。 |
| 最终机器码是否已被形式化证明为等价于 Rattle 源码 | **本仓库没有这样的二进制正确性证明。** 仍需信任所用 Rattle 工具链、其证明检查器和代码生成。 |
| 整个 CLI 的 I/O 是否已被形式化证明 | **没有。** `main` 是 `#[unconfined]`，标准输入解析、`unwrap()` 的 panic 行为和 stdout 完整规格未被证明。 |
| Bazel 规则是否是当前发布链的一部分 | 不是。当前 CI/Docker 发布使用 `rattle-run`；Bazel 接线仍未在本仓库构建验证。 |

固定基础镜像 digest 可以减少工具链意外变化、帮助复现，但它只是锁定工具版本，**不等于证明编译器正确**。同样，运行几个输入的冒烟测试可以发现部分问题，却不能证明所有输入和所有机器码行为正确。当前的严格表述应是：**Rattle 源码的指定契约经证明检查后，由固定工具链编译并打包；最终机器码仍处于编译器信任边界内。**

### 与 seL4 的二进制验证层次对照

“验证了源码，但没验证实际执行二进制”是形式化保证链中需要明确检查的一类缺口。不过，seL4 不能简单概括为始终只证明 C 源码：seL4 官方当前将 C 层功能正确性和机器码二进制正确性分别说明；**支持二进制正确性证明的配置**会自动验证机器码，官方也说明这些配置不再需要信任编译器和链接器。这个保证只适用于相应的平台/配置，不能泛化到所有 seL4 构建。详见 [seL4 的证明说明](https://sel4.systems/Verification/proofs.html) 和 [证明假设](https://sel4.systems/Verification/assumptions.html)。

本仓库目前做到的是将“证明检查”和“生产源码编译”绑定到同一 Docker 构建链；还没有达到 seL4 二进制正确性配置所描述的机器码级保证。若要进一步缩小这段信任边界，后续方案可以是：

1. **保持单一生产源**：继续将 `verified/src/main.rt` 作为发布源码；将 `src/main.rs` 明确保持为参考实现，或用自动化方式检查两者的行为一致性，避免人工维护造成漂移。
2. **记录来源与产物身份**：在发布记录中关联 Git commit、Rattle 源码/证明摘要、工具镜像 digest、构建参数、生成二进制摘要和 OCI 镜像 digest；发布后按不可混淆的镜像 digest 测试，而不只依赖可变标签。
3. **增加机器码层验证**：采用可证明的编译链，或引入能验证生成机器码与已证明源码语义关系的翻译验证。没有这样的证明时，继续明确列出编译器和代码生成是信任假设。
4. **扩展程序规格**：为解析、非法输入、错误退出和输出格式补充规格或测试；这能加强 CLI 的行为保证，但测试本身仍不替代机器码正确性证明。

## 真正的 Rattle 验证需要什么

截至 2026-12-24，Anthropic 的 [`anthropics/rattle`](https://github.com/anthropics/rattle) 是研究预览版，**没有 GitHub Release 或可直接下载的官方编译器**。官方路径是在 x86-64 Linux 上从源码自举：官方说明约需 **12 核、32 GiB 内存、4–6 小时**，明显超出普通 GitHub 托管 runner 的适用范围。

替代路径（本仓库 `rattle-prove.yml` 采用的）是社区的非官方镜像 [`ghcr.io/nwnuyhs/rattle`](https://github.com/nwnuyhs/rattle-docker)（2026-12-19 发布）：

| 标签 | 大小 | 行为 |
|---|---|---|
| `latest` / `slim` | 约 90 MB | `rattle-run` 默认 `--unproved`，**跳过证明**，只有内存安全 |
| `full` | 约 4 GB | `rattle-run --proved` 会检查合约与证明 |

关于可信度，需要如实记录：该镜像**非 Anthropic 官方、未背书**；工具链来自 `rattleup` 基于官方 commit `3237c1496` 的预编译版；镜像在公开 Actions 中构建，构建时校验压缩包 SHA-256 与 `bin/rattle` 的 SHA-256（`f33002fb…47e0`），该哈希与多位开发者独立自举的结果一致（[anthropics/rattle#13](https://github.com/anthropics/rattle/issues/13)）。Rattle 本身是研究预览版且未做安全审计，这种证明不应被当作部署级的保证。

此外：

- 不存在的 `mikamika06/rattleup@v1`、`rattle-bazel-setup` 等步骤已从工作流移除；
- 实际存在的 [`rattlelang/rattleup`](https://github.com/rattlelang/rattleup) 是社区预览工具，仅在 Apple Silicon macOS 上安装 AnTT 证明检查器，不安装 Rattle 编译器，也不是 GitHub Action；
- 本仓库保留的 Bazel 文件面向配置好的重型本地或自托管环境，当前 CI 不声称它们构建成功。

想学习 Rattle 的语法与证明，请先阅读上游的 [Rattle 指南](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) 和 [AnTT 入门](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md)。
