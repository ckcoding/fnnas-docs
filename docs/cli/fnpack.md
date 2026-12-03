# fnpack

> 原始页面: [https://developer.fnnas.com/docs/cli/fnpack/](https://developer.fnnas.com/docs/cli/fnpack/)

`fnpack` 用于创建飞牛 fnOS 应用项目，并将应用打包为可安装的 `.fpk` 文件。开发者可以在本地开发机使用，也可以在飞牛 fnOS 设备上使用。

## 下载

根据开发机系统下载对应版本：

- Windows x86: fnpack-1.3.4-windows-amd64
- Linux x86: fnpack-1.3.4-linux-amd64
- Linux ARM: fnpack-1.3.4-linux-arm
- macOS Intel: fnpack-1.3.4-darwin-amd64
- macOS Apple Silicon: fnpack-1.3.4-darwin-arm64

Linux 或 macOS 可安装到系统路径：

```bash
chmod +x fnpack-1.3.4-linux-amd64
sudo mv fnpack-1.3.4-linux-amd64 /usr/local/bin/fnpack
fnpack --help
```

## macOS 首次运行

下载对应芯片架构的 fnpack 后，先赋予执行权限。假设文件已重命名为 `fnpack`，在文件所在目录执行：

```bash
chmod +x ./fnpack
./fnpack --help
```

如果 macOS 提示无法验证 fnpack 是否包含恶意软件，或终端显示 `killed` 并出现系统拦截弹窗，可按以下步骤允许该文件运行：

1. 确认文件来自本页官方链接，然后关闭提示窗口。
2. 打开苹果菜单 → 系统设置（System Settings）→ 隐私与安全性（Privacy & Security）。
3. 向下找到“fnpack 已被阻止”的提示，点击 仍要打开／允许仍然打开（Open Anyway / Allow Anyway）。
4. 按系统提示认证并确认打开，再回到终端重新运行 ./fnpack --help 或之前的命令。

如果没有出现该选项，可先重新运行一次 fnpack，再查看此设置页。按钮名称可能随 macOS 版本和界面语言不同而变化。

`chmod +x` 解决文件执行权限问题，系统设置中的允许操作解决 macOS 对该下载文件的拦截，两者作用不同。这与 fnOS 应用包签名也是两套独立机制。只为确认来源可信的 fnpack 文件设置例外，无需关闭系统整体安全检查。参考 [Apple 官方说明](https://support.apple.com/en-us/102445)。

## 创建项目

创建普通应用项目：

```bash
fnpack create <appname>
```

创建不包含桌面入口的服务类项目：

```bash
fnpack create <appname> --without-ui true
```

创建 Docker 应用项目：

```bash
fnpack create <appname> --template docker
```

创建不包含桌面入口的 Docker 服务类项目：

```bash
fnpack create <appname> --template docker --without-ui true
```

Docker 模板会生成 `docker-compose.yaml`、基础资源声明和生命周期脚本框架。打包前需要根据应用实际运行方式检查并调整这些文件。

## 项目结构

```text
myapp/
├── app/
│   ├── ui/
│   │   ├── config
│   │   └── images/
│   └── docker/
│       └── docker-compose.yaml
├── cmd/
│   ├── main
│   ├── install_init
│   ├── install_callback
│   ├── upgrade_init
│   ├── upgrade_callback
│   ├── uninstall_init
│   ├── uninstall_callback
│   ├── config_init
│   └── config_callback
├── config/
│   ├── privilege
│   └── resource
├── wizard/
├── manifest
├── ICON.PNG
└── ICON_256.PNG
```

## 打包项目

支持签名的 fnpack 默认使用开发者私钥和证书进行打包。正式发布前，请先完成 [应用签名](../quick-started/app-signing.md)。使用 `fnpack cert --help` 和 `fnpack build --help` 确认当前工具支持相关命令；旧版本不一定支持。

在应用目录中执行：

```bash
cd myapp
fnpack build
```

指定其他目录进行打包：

```bash
fnpack build --directory <path>
```

指定私钥和证书：

```bash
fnpack build --key ./developer.key --cert ./developer.crt
```

仅用于本地调试的无签名包：

```bash
fnpack build --nosign
```

`--nosign` 生成的包不能提交上架。

## 开发者证书

首次导入私钥和证书：

```bash
fnpack cert import -key ./developer.key -crt ./developer.crt
```

同一私钥仅更新证书，以及查看本地状态：

```bash
fnpack cert import -crt ./developer.crt
fnpack cert status
```

证书导入仅做本地校验。证书申请、私钥保管、注销及重新签发步骤见 [应用签名](../quick-started/app-signing.md)。

## 打包检查

`fnpack` 会在生成 `.fpk` 前检查必要文件和基础格式。

| 路径 | 类型 | 要求 |
| --- | --- | --- |
| `manifest` | 文件 | 存在，并包含必要字段 |
| `config/privilege` | 文件 | 存在，并使用合法 JSON |
| `config/resource` | 文件 | 存在，并使用合法 JSON |
| `ICON.PNG` | 文件 | 存在 |
| `ICON_256.PNG` | 文件 | 存在 |
| `app/` | 目录 | 存在 |
| `cmd/` | 目录 | 存在 |
| `wizard/` | 目录 | 存在 |
| `app/{desktop_uidir}/` | 目录 | 声明 `desktop_uidir` 时必须存在 |

## 使用建议

- 将打包目录放在应用源码附近，便于版本管理和自动化构建。
- 在发布构建脚本中加入 fnpack build。
- 发布前在飞牛 fnOS 测试设备上安装生成的 .fpk 并完成基础验证。

---

- 上一页: [开发工具](../category/开发工具.md)
- 下一页: [appcenter-cli](appcentercli.md)
