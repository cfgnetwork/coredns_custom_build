# coredns_custom_build

用 GitHub Actions 编译我自己要的 CoreDNS：**官方 CoreDNS（最新 release）+ 第三方插件 [leiless/dnsredir](https://github.com/leiless/dnsredir)（仅此一个）**。

## 由来

本仓库 fork 自 [missdeer/coredns_custom_build](https://github.com/missdeer/coredns_custom_build)（原项目说明见 [archive/README-by-missdeer.md](archive/README-by-missdeer.md)）。fork 的原因是上游最新编译版下载不到了，所以自己用 GitHub 编译需要的版本。我的使用场景是 LAN DNS 转发（landns53），只需要 dnsredir 做域名分流重定向，其余用官方 CoreDNS 插件即可。

## 当前构建组合

- **CoreDNS**：构建时现场抓取官方最新 release（不锁版本；手动触发时也可指定版本号，如 `v1.15.0`）
- **官方插件**：保留 55 个，移除 7 个云/K8s 重型插件——`azure`、`route53`、`etcd`、`clouddns`、`k8s_external`、`kubernetes`、`trace`。这几个会拖入几十 MB 的云 SDK，LAN 转发用不上，删掉后体积回到旧版水平
- **第三方插件**：只有 `dnsredir` 一个（构建时拉取其 master 最新代码；dnsredir 没有 release 版本号，产物里用提交号标识）
- **插件总数**：56 个
- **体积参考**（linux-amd64）：二进制约 29 MB，zip 后约 10.8 MB

## 平台

| 平台 | 说明 |
|---|---|
| linux-amd64 | Alpine / Debian x86_64 |
| linux-arm64 | 树莓派（64 位系统） |
| windows-amd64 | Windows 10/11 x64 |

后期可能再添加 arm32 和 macOS。

## 如何构建

GitHub 仓库页 → **Actions** → **Build CoreDNS with dnsredir** → **Run workflow**。

- 输入项 `coredns_version`：留默认 `latest` 抓最新版，或填具体 tag（如 `v1.15.0`）锁版本
- 也可以通过 push 修改工作流文件或 `trigger` 文件触发

本仓库不包含 CoreDNS 和 dnsredir 的源码，构建时由工作流现场克隆。

## 产物

每次构建产出：

- **Artifacts**（运行页下载，保留 90 天）：3 个平台各一个包
- **Release**（自动发布）：tag 为 `v<CoreDNS版本>-dnsredir`（如 `v1.15.0-dnsredir`），每个平台一个 zip，内含：
  - 二进制：`coredns-dnsredir-v<版本>-<平台>`（Windows 带 `.exe`）
  - `*.build-info.txt`：记录 CoreDNS 版本、dnsredir 提交号、目标平台与构建时间

重复构建同一版本会覆盖 Release 里的同名附件。

## 仓库结构

```
.
├── .github/workflows/
│   └── build_coredns_dnsredir.yml   # 唯一现行工作流：构建 + 发布 Release
├── config/                          # Corefile 与国内域名分流配置
├── trigger                          # push 触发构建用的标记文件
├── archive/                         # 历史归档（见 archive/README.md）
├── LICENSE
└── README.md
```

## 历史沿革

- **missdeer 原项目**：多插件组合（fallback、proxy、ads、blocklist、bogus、ipset、redisc、dnsredir 等）+ AppVeyor 构建 + dlredirector 配置生成工具，相关文件已移入 `archive/`
- **2026-07**：曾用 `build-coredns.yml` / `build-coredns-linux-amd64.yml` 两份工作流构建并发布 v1.14.6 系列 Release；这两份工作流已停用并归档到 `archive/workflows/`
- **2026-12**：重写为现行工作流 `build_coredns_dnsredir.yml`——第三方插件只留 dnsredir、删 7 个云/K8s 重型官方插件、构建后自动发布 Release
