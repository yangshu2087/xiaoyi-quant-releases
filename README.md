# 小亿量化（xiaoyi.app）官方发行包下载库

本仓库仅用于公开分发 **小亿量化 V2** 的 Linux 官方预编译安装包、校验指纹与官方签名公钥（核心源码存放于私有仓库）。

## 官方发行验签公钥

- 公钥文件：`release-pub.pem`
- SHA-256 指纹：见 `release-pub.pem.sha256`

## 一键安装（Ubuntu 22.04/24.04 · Debian 12 · amd64 / arm64）

```bash
curl -fsSLO https://raw.githubusercontent.com/yangshu2087/xiaoyi-quant-releases/main/release-pub.pem
curl -fsSL https://github.com/yangshu2087/xiaoyi-quant-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --pubkey ./release-pub.pem
```

> 正式版本发布后，安装包（`xiaoyi-quant-vX.Y.Z-linux-amd64.tar.gz` / `arm64.tar.gz`）、`SHA256SUMS` 与官方签名 `SHA256SUMS.sig` 将统一发布在本仓库的 **Releases** 页面。
