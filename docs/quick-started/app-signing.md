# 应用签名

> 原始页面: [https://developer.fnnas.com/docs/quick-started/app-signing/](https://developer.fnnas.com/docs/quick-started/app-signing/)

正式提交应用前，需要使用当前开发者的有效证书签名 `.fpk`。本地调试可以使用 `fnpack build --nosign`，提交上架时应重新生成签名包。

## 准备工具和账号

准备 OpenSSL、支持 `cert` 和 `build --nosign` 的 [fnpack](../cli/fnpack.md)，并申请、激活 [开发者中心](https://developer.fnnas.com/console) 账号。可用下面的命令确认工具是否支持签名：

```bash
openssl version
fnpack cert --help
fnpack build --help
```

若命令不支持，请先获取支持签名的 fnpack 版本。现有下载链接对应的版本是否支持这些参数，请以该版本的帮助信息为准。

## 1. 生成私钥和 CSR

在用于保存签名材料的独立目录中执行：

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout developer.key -out developer.csr -subj "/CN=fnOS Development/O=fnOS/OU=P1"
```

该命令一次生成 RSA 私钥 `developer.key` 和证书请求 `developer.csr`。`-subj` 已指定请求信息，不会再要求逐项填写；最终证书中的开发者身份由平台签发时写入。

> [!WARNING]
> `-nodes` 生成不带口令加密的私钥。请限制文件访问权限并妥善备份，只上传 `developer.csr`，不要上传 `developer.key`，也不要将私钥放进应用项目、代码仓库或 `.fpk` 包。已有签名材料时，请使用新目录，避免覆盖原私钥。

Linux 和 macOS 可以进一步限制私钥权限：

```bash
chmod 600 developer.key
```

## 2. 申请并下载证书

1. 登录开发者中心，进入开发者证书管理页面。
2. 上传 developer.csr，由平台签发应用签名证书。
3. 签发成功后下载证书，以下示例使用文件名 developer.crt。

一个开发者同时最多拥有一张有效证书。下载的证书不包含私钥，需要与生成 CSR 时使用的私钥配套。

## 3. 导入并检查证书

在签名材料所在目录执行：

```bash
fnpack cert import -key ./developer.key -crt ./developer.crt
fnpack cert status
```

导入时会在本地检查文件、私钥和证书格式、公钥是否匹配，以及证书用途和有效期等。`cert status` 可查看本地证书状态、有效期和文件位置。

> [!NOTE]
> 本地导入不做联网校验。导入成功不代表证书一定未注销，也不代表该证书属于当前上传账号或应用包名的所有者；上传和安装时仍会进行相应校验。

同一私钥对应的新证书可仅更新证书文件：

```bash
fnpack cert import -crt ./developer.crt
```

如果重新签发时生成了新私钥，则需要同时导入新的私钥和证书。

## 4. 签名打包

进入应用项目目录，使用已导入的证书打包：

```bash
fnpack build
```

也可以显式指定签名文件路径：

```bash
fnpack build --key /path/to/developer.key --cert /path/to/developer.crt
```

fnpack 自动生成包内的 `META-INF/signature.json`、`META-INF/checksums.json` 和 `META-INF/developer.crt`，无需手工创建或修改。修改应用内容后，应重新打包签名。

> [!WARNING]
> `fnpack build --nosign` 跳过签名，仅用于本地调试。开发者中心不接受缺少可信签名、证书无效或已注销、签名证书不属于当前开发者的应用包。

## 注销与重新签发

私钥泄露或不再使用证书时，可在开发者中心注销证书。注销后，该证书不能用于新版本上架，手动安装时可能无法通过安全校验；已经发布的商店版本不受影响。

重新签发时，请在新目录生成新的私钥和 CSR，不要复用已泄露或已注销证书对应的私钥。下载新证书后，同时导入新私钥和证书，再重新打包。

## 常见问题

| 情况 | 处理方式 |
| --- | --- |
| macOS 提示 fnpack 无法打开，或终端显示 `killed` | 先按 [macOS 首次运行指引](../cli/fnpack.md#macos-%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C) 检查系统拦截；`killed` 也可能有其他原因 |
| 证书或私钥未配置 | 首次导入时同时指定 `-key` 和 `-crt` |
| 证书与私钥不匹配 | 使用生成该 CSR 的私钥及对应签发证书，不要混用不同批次文件 |
| 证书已过期或已注销 | 在开发者中心处理证书后重新打包，不要继续使用旧包提交 |
| 上传提示签名证书不一致 | 核对登录开发者账号、签名证书和应用归属 |

签名完成后，重新 [测试应用](test-application.md)，然后继续 [上架应用](publish-application.md)。

---

- 上一页: [测试应用](test-application.md)
- 下一页: [上架应用](publish-application.md)
