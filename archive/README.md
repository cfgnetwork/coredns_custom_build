# 历史归档

本目录存放 fork 自上游及早期版本遗留的文件，仅作历史参考，当前构建已不再使用。

## 目录说明

- `workflows/`：2026-07 期间使用的旧版 GitHub Actions 工作流（`build-coredns.yml`、`build-coredns-linux-amd64.yml`），已停用并移出 `.github/workflows/`。
- `README-by-missdeer.md` 与 `screenshots/`：上游 [missdeer/coredns_custom_build](https://github.com/missdeer/coredns_custom_build) 原项目说明文档与截图。
- `appveyor.yml`、`build-custom-coredns.sh`、`build-custom-coredns-lite.sh`、`prepare.sh`、`setcap.sh`、`coredns.exe.manifest`、`forward.go.patch`、`forward-setup.go.patch`：原项目的多插件构建脚本、AppVeyor 配置、CoreDNS 补丁与运行辅助文件。
- `dlredirector/`：原项目的 Corefile Web 配置生成与下载重定向工具源码。
