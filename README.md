# Linux Package

这里存放 Linux 版安装器和对应配置文件。

## 当前内容

- `openclaw-installer-linux`
- `installer.json`
- `openclaw-installer-linux.tar.gz`

## 使用方式

先编辑 `installer.json`，然后在本目录执行：

```bash
chmod +x ./openclaw-installer-linux
./openclaw-installer-linux --config ./installer.json --dry-run
./openclaw-installer-linux --config ./installer.json
./openclaw-installer-linux --uninstall --dry-run
./openclaw-installer-linux --uninstall-all --yes --dry-run
```

说明：当前版本的 `installer.json` 支持 `//` 和 `/* ... */` 注释，可以直接在文件里写中文说明。

如果你希望程序自动读取配置，也可以直接运行：

```bash
./openclaw-installer-linux
```

当前随包的 `installer.json` 默认会在安装 CLI 后继续执行 `openclaw onboard`，并支持通过 `configValues` 追加安装后的配置。
当前默认值还会一起安装 daemon、保留 Dashboard/UI，并自动为本地 Gateway 生成 token 鉴权。

卸载现在也走统一入口：

- 标准卸载：`./openclaw-installer-linux --uninstall`
- 完全卸载：`./openclaw-installer-linux --uninstall-all --yes`
- 保留工作区：`./openclaw-installer-linux --uninstall-all --keep-workspace --yes`

## 重新构建

从 `source/` 目录重新打包：

```bash
cd ../source
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o ../linux/openclaw-installer-linux .
```
