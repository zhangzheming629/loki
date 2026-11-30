# Loki 编译说明

本文档说明如何在本地编译 Loki，以及如何交叉编译 Linux 版本（x86_64 / ARM64）。

## 1. 环境要求

| 项目 | 要求 |
| --- | --- |
| Go | >= 1.18（见 [go.mod](go.mod)，建议使用较新的 1.20+） |
| Git | 可选，用于注入版本信息 |
| GNU make | 可选，使用 Makefile 构建时需要 |
| 网络 | 无需联网，仓库已包含 `vendor/` 依赖 |

检查环境：

```bash
go version
go env GOOS GOARCH CGO_ENABLED
```

## 2. 本机编译

### 方式一：Makefile（推荐）

```bash
make loki
```

产物为 `cmd/loki/loki`（Windows 下为 `cmd/loki/loki.exe`）。

调试版本（关闭优化、便于 dlv 调试）：

```bash
make loki-debug
```

### 方式二：直接使用 go build

```bash
go build -ldflags "-s -w" -o dist/loki ./cmd/loki
```

## 3. 交叉编译 Linux 版本

Linux 目标需要关闭 CGO，以保证静态链接、无动态库依赖。`CGO_ENABLED=0` 时 Go 的网络包默认使用纯 Go 实现，无需额外 build tags。

### 3.1 Linux / macOS 宿主机

```bash
mkdir -p dist

# x86_64
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags "-s -w" \
  -o dist/loki-linux-amd64 ./cmd/loki

# ARM64
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
  go build -trimpath -ldflags "-s -w" \
  -o dist/loki-linux-arm64 ./cmd/loki
```

### 3.2 Windows 宿主机（PowerShell 5）

```powershell
New-Item -ItemType Directory -Force -Path dist | Out-Null
$env:CGO_ENABLED = '0'
$env:GOOS = 'linux'

$env:GOARCH = 'amd64'
go build -trimpath -ldflags "-s -w" -o dist/loki-linux-amd64 ./cmd/loki

$env:GOARCH = 'arm64'
go build -trimpath -ldflags "-s -w" -o dist/loki-linux-arm64 ./cmd/loki
```

如需 32 位 ARM（armv7）：

```powershell
$env:GOARCH = 'arm'
$env:GOARM = '7'
go build -trimpath -ldflags "-s -w" -o dist/loki-linux-armv7 ./cmd/loki
```

> 注意：以上命令只加了 `-s -w`，没有注入版本信息，编译出的二进制执行 `-version` 时版本、分支、提交号为空。需要带版本号请使用第 4 节的命令。

### 3.3 编译参数说明

| 参数 | 作用 |
| --- | --- |
| `CGO_ENABLED=0` | 关闭 CGO，生成静态二进制，便于跨平台与容器部署 |
| `GOOS=linux` | 目标操作系统 |
| `GOARCH=amd64/arm64` | 目标 CPU 架构 |
| `-trimpath` | 去掉构建机路径信息，产物可复现性更好 |
| `-ldflags "-s -w"` | 去掉符号表和调试信息，减小体积 |

不使用 build tags 的说明：

- `CGO_ENABLED=0` 时 Go 默认使用纯 Go 的 DNS 解析，`netgo` 标签是冗余的，不再需要；
- 不指定 `-tags` 可以避免引入意外的条件编译，产物行为与默认构建一致；
- 如确需自定义 tag，再按需显式添加，不要默认携带 `netgo`；
- 仓库 Makefile 的 `GO_FLAGS` 仍包含 `-tags netgo`。如需完全不带 tags，请使用第 2 节方式二或第 3、4 节的命令。

## 4. 注入版本信息（推荐）

版本变量定义在 [pkg/util/build/build.go](pkg/util/build/build.go)，默认值为空，只能通过编译时的 ldflags 注入。使用 `make loki` 会自动注入；直接 `go build` 不加 ldflags 时，`-version` 不会显示版本号。

### 4.1 版本号取值规则

- 当前提交有 tag：取 tag 并去掉前缀 `v`，例如 `2.6.0`
- 当前提交没有 tag：使用 `<branch>-<short-sha>`，例如 `dev-4079204`
- 工作区有未提交改动时追加 `-WIP`

也可以直接运行仓库脚本 `./tools/image-tag` 获取该值。

### 4.2 Linux / macOS 宿主机

```bash
VERSION=dev-4079204
REVISION=$(git rev-parse --short=7 HEAD)
BRANCH=$(git rev-parse --abbrev-ref HEAD)
LDFLAGS="-s -w \
  -X github.com/grafana/loki/pkg/util/build.Version=$VERSION \
  -X github.com/grafana/loki/pkg/util/build.Revision=$REVISION \
  -X github.com/grafana/loki/pkg/util/build.Branch=$BRANCH"

# x86_64
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags "$LDFLAGS" \
  -o dist/loki-linux-amd64 ./cmd/loki

# ARM64
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
  go build -trimpath -ldflags "$LDFLAGS" \
  -o dist/loki-linux-arm64 ./cmd/loki
```

### 4.3 Windows 宿主机（PowerShell 5）

```powershell
$env:CGO_ENABLED = '0'
$env:GOOS = 'linux'

$ver = 'dev-4079204'
$rev = '4079204'
$branch = 'dev'
$ldflags = "-s -w -X github.com/grafana/loki/pkg/util/build.Version=$ver -X github.com/grafana/loki/pkg/util/build.Revision=$rev -X github.com/grafana/loki/pkg/util/build.Branch=$branch"

$env:GOARCH = 'amd64'
go build -trimpath -ldflags $ldflags -o dist/loki-linux-amd64 ./cmd/loki

$env:GOARCH = 'arm64'
go build -trimpath -ldflags $ldflags -o dist/loki-linux-arm64 ./cmd/loki
```

### 4.4 验证版本

```bash
./dist/loki-linux-amd64 -version
```

输出示例：

```text
loki, version dev-4079204 (branch: dev, revision: 4079204)
  build user:
  build date:
  go version:       go1.18.x
  platform:         linux/amd64
```

未注入版本信息时，版本、分支、提交号位置为空：

```text
loki, version  (branch: , revision: )
```


## 5. 产物验证

Linux 下：

```bash
file dist/loki-linux-amd64
file dist/loki-linux-arm64
```

预期输出分别包含 `ELF 64-bit LSB executable, x86-64` 和 `ARM aarch64`。

Windows 下没有 `file` 命令时，可读取 ELF 头确认架构：

```powershell
foreach ($f in @('dist\loki-linux-amd64','dist\loki-linux-arm64')) {
  $b = [IO.File]::ReadAllBytes((Resolve-Path $f))
  $machine = $b[18] -bor ($b[19] -shl 8)
  "{0}: ELF={1} e_machine=0x{2:X}" -f $f, ([Text.Encoding]::ASCII.GetString($b[1..3]) -eq 'ELF'), $machine
}
```

`e_machine` 说明：

- `0x3E`：x86_64
- `0xB7`：ARM64（AArch64）

## 6. 运行

```bash
./dist/loki-linux-amd64 -config.file=/etc/loki/config.yaml
```

本地快速验证可使用仓库自带配置：

```bash
./dist/loki-linux-amd64 -config.file=./cmd/loki/loki-local-config.yaml
```

启动后默认监听 `3100`（HTTP）与 `9096`（gRPC），可用 `curl http://localhost:3100/ready` 检查状态。

PowerShell 中启动时如果遇到参数被拆分导致 `flag provided but not defined`，建议用数组显式传参（示例为本机构建的 Windows 产物）：

```powershell
Start-Process -FilePath .\dist\loki.exe -ArgumentList @("-config.file=.\config.yaml")
```

## 7. 常见问题

- **交叉编译报 CGO 相关错误**：确认设置了 `CGO_ENABLED=0`；跨平台构建不要启用 CGO。
- **产物在目标机器提示动态库缺失**：使用 `CGO_ENABLED=0` 重新构建，无需额外 `-tags netgo`。
- **`make dist` 失败**：该目标依赖 `gox`，可先 `go install github.com/mitchellh/gox@latest`，或直接使用第 3 节的 `go build` 命令。
- **需要裁剪体积**：保留 `-ldflags "-s -w"` 与 `-trimpath`；如需进一步裁剪可评估 `-tags` 精简，但会移除部分功能。
