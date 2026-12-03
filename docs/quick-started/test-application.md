# 测试应用

> 原始页面: [https://developer.fnnas.com/docs/quick-started/test-application/](https://developer.fnnas.com/docs/quick-started/test-application/)

将 `.fpk` 包安装到飞牛 fnOS 测试设备，并验证桌面入口。

---

## 1. 安装应用包

### 通过应用中心安装

适用于本地验证。

打开应用中心，进入手动安装入口，并选择 `HelloFnos.fpk`。

![应用中心手动安装入口](../../assets/static/appcenter-marketing/20250829100144099.png)

手动安装仅用于本地测试，不应作为公开分发方式。

### 安装时的签名提示

支持签名校验的系统在手动安装时会联网检查签名证书。不同系统版本的界面可能不同，最低支持版本请以对应系统发布说明为准。

| 提示 | 排查方向 |
| --- | --- |
| 未经验证应用安全提示 | 应用包缺少可信签名，例如本地使用 `--nosign` 打包 |
| 安装文件校验失败 | 检查签名证书是否有效、是否已注销，以及证书所有者与应用归属是否一致 |
| 无法校验安装文件 | 检查设备网络及校验服务连接，恢复后重试 |

本地调试时请核对包的来源并按系统提示操作；正式发布应使用有效开发者证书签名的包。证书准备和打包步骤见 [应用签名](app-signing.md)。本节的提示说明针对应用中心手动安装，不代表 `appcenter-cli` 提供相同的确认交互。

### 使用 appcenter-cli 安装

适用于脚本化安装或 CI 流程。

在飞牛 fnOS 设备上运行：

```bash
appcenter-cli install-fpk HelloFnos.fpk
```

包含安装向导的应用包可指定环境变量文件：

```bash
appcenter-cli install-fpk HelloFnos.fpk --env config.env
```

## 2. 打开应用

从飞牛 fnOS 桌面打开 **Hello fnOS**。

页面应显示：

```text
Hello fnOS 应用正在运行。
```

如果入口无法打开，检查：

- app/ui/config：gatewayPrefix 和 url 应为 /app/HelloFnos，gatewaySocket 应为 app.sock
- cmd/main：服务应监听 ${TRIM_APPDEST}/app.sock
- app/www/index.html：目标页面应存在于应用包中

## 3. 开发中重复测试

修改应用包后：

1. 运行 fnpack build --nosign 生成本地调试包；验证正式发布包时，配置证书后运行 fnpack build
2. 安装新的 .fpk 文件
3. 再次打开桌面入口

包含后台服务的应用，还需要检查进程状态、端口和运行日志。可继续阅读 [应用架构](../core-concepts/framework.md)、[Native 应用案例](../examples/native.md) 或 [Docker 应用案例](../examples/docker.md)。

## 下一步

继续阅读 [发布应用](publish-application.md)。

---

- 上一页: [创建应用](create-application.md)
- 下一页: [应用签名](app-signing.md)
