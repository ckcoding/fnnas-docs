# 创建应用

> 原始页面: [https://developer.fnnas.com/docs/quick-started/create-application/](https://developer.fnnas.com/docs/quick-started/create-application/)

创建名为 `HelloFnos` 的最小飞牛 fnOS 应用包。该包通过统一网关提供一个静态页面。

---

## 1. 创建项目

```bash
fnpack create HelloFnos
```

本页涉及的关键文件：

- manifest：应用包基础信息
- config/privilege：运行用户模式
- app/www：静态文件
- app/ui/config：桌面入口
- app/server.py：通过 Unix Socket 提供静态文件
- cmd/main：启动和停止应用服务

## 2. 添加静态页面

创建 `app/www/index.html`：

**./app/www/index.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hello fnOS</title>
  <style>
    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #eef6ff;
      color: #1f2937;
    }
    main {
      text-align: center;
    }
    h1 {
      margin-bottom: 12px;
      font-size: 40px;
    }
  </style>
</head>
<body>
  <main>
    <h1>Hello fnOS</h1>
    <p>Hello fnOS 应用正在运行。</p>
  </main>
</body>
</html>
```

## 3. 配置 manifest

编辑 `manifest`：

**./manifest**

```ini
appname="HelloFnos"
version="1.0.0"
display_name="Hello fnOS"
desc="一个最小的飞牛 fnOS 应用。"
maintainer="Your Name"
maintainer_url="https://example.com"
source="thirdparty"
platform="all"
desktop_uidir=ui
install_dep_apps=python312
os_min_version=1.1.3100
ctl_stop=true
```

当前应用可适配不同设备架构，因此 `platform` 设置为 `all`。如果应用包含原生二进制或特定架构依赖，请将 `platform` 设置为支持的架构。

`install_dep_apps=python312` 声明 Python 运行时。`os_min_version=1.1.3100` 是统一网关要求的最低系统版本。`ctl_stop=true` 表示应用有启动、停止和状态检查逻辑。

全部字段请参考 [Manifest](../core-concepts/manifest.md) 和 [运行时环境](../core-concepts/runtime.md)。

## 4. 配置权限

编辑 `config/privilege`：

**./config/privilege**

```json
{
  "defaults": {
    "run-as": "package"
  },
  "username": "hellofnos",
  "groupname": "hellofnos"
}
```

`package` 表示使用 `username` 和 `groupname` 定义的专用应用用户和用户组运行应用。共享文件夹、Docker 项目、外部运行时和其他资源应在 `config/resource` 中声明。

参考 [应用权限](../core-concepts/privilege.md) 和 [应用资源](../core-concepts/resource.md)。

## 5. 配置桌面入口

创建 `app/ui/config`：

**./app/ui/config**

```json
{
  ".url": {
    "HelloFnos.Application": {
      "title": "Hello fnOS",
      "icon": "images/icon_{0}.png",
      "type": "iframe",
      "protocol": "",
      "gatewayPrefix": "/app/HelloFnos",
      "gatewaySocket": "app.sock",
      "url": "/app/HelloFnos",
      "allUsers": true
    }
  }
}
```

添加入口引用的图标文件，例如 `app/ui/images/icon_64.png` 和 `app/ui/images/icon_256.png`。

统一网关入口由 `gatewayPrefix` 和 `gatewaySocket` 决定。`protocol` 和 `port` 不参与统一网关路由。

参考 [应用入口](../core-concepts/app-entry.md) 和 [统一网关](../core-concepts/gateway-registration.md)。

## 6. 添加静态文件服务

创建 `app/server.py`，把网关路径映射到 `www` 目录：

**./app/server.py**

```python
#!/usr/bin/env python3
import os
from http.server import SimpleHTTPRequestHandler
from socketserver import ThreadingMixIn, UnixStreamServer

PREFIX = os.environ.get("GATEWAY_PREFIX", "/app/HelloFnos")
WWW_DIR = os.environ["WWW_DIR"]
SOCKET_PATH = os.environ["SOCKET_PATH"]

class Handler(SimpleHTTPRequestHandler):
    def translate_path(self, path):
        path = path.split("?", 1)[0].split("#", 1)[0]
        if path.startswith(PREFIX):
            path = path[len(PREFIX):] or "/"
        if path.endswith("/"):
            path += "index.html"
        rel = os.path.normpath(path.lstrip("/"))
        if rel.startswith(".."):
            rel = "index.html"
        return os.path.join(WWW_DIR, rel)

class Server(ThreadingMixIn, UnixStreamServer):
    daemon_threads = True

if os.path.exists(SOCKET_PATH):
    os.unlink(SOCKET_PATH)

with Server(SOCKET_PATH, Handler) as httpd:
    os.chmod(SOCKET_PATH, 0o666)
    httpd.serve_forever()
```

服务监听 `app.sock`，只从应用自己的 `www` 目录提供文件。

## 7. 添加启停脚本

创建 `cmd/main`：

**./cmd/main**

```bash
#!/bin/bash

LOG_FILE="${TRIM_PKGVAR}/app.log"
PID_FILE="${TRIM_PKGVAR}/app.pid"

export PATH=/var/apps/python312/target/bin:$PATH

WWW_DIR="${TRIM_APPDEST}/www"
SOCKET_PATH="${TRIM_APPDEST}/app.sock"
GATEWAY_PREFIX="/app/HelloFnos"

log_msg() {
  echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> "$LOG_FILE"
}

check_process() {
  local pid="$1"
  kill -0 "$pid" 2>/dev/null
}

status_app() {
  if [ -f "$PID_FILE" ]; then
    local pid
    pid="$(head -n 1 "$PID_FILE" | tr -d '[:space:]')"
    if [ -n "$pid" ] && check_process "$pid"; then
      return 0
    fi
    rm -f "$PID_FILE"
  fi

  return 1
}

start_app() {
  if status_app; then
    return 0
  fi

  log_msg "Starting HelloFnos..."
  WWW_DIR="$WWW_DIR" SOCKET_PATH="$SOCKET_PATH" GATEWAY_PREFIX="$GATEWAY_PREFIX" \
    python3 "${TRIM_APPDEST}/server.py" >> "$LOG_FILE" 2>&1 &
  echo "$!" > "$PID_FILE"
}

stop_app() {
  log_msg "Stopping HelloFnos..."

  if [ ! -f "$PID_FILE" ]; then
    rm -f "$SOCKET_PATH"
    return 0
  fi

  local pid
  pid="$(head -n 1 "$PID_FILE" | tr -d '[:space:]')"

  if [ -z "$pid" ] || ! check_process "$pid"; then
    rm -f "$PID_FILE" "$SOCKET_PATH"
    return 0
  fi

  kill -TERM "$pid" 2>> "$LOG_FILE" || true

  local count=0
  while check_process "$pid" && [ "$count" -lt 10 ]; do
    sleep 1
    count=$((count + 1))
  done

  if check_process "$pid"; then
    kill -KILL "$pid" 2>> "$LOG_FILE" || true
  fi

  rm -f "$PID_FILE" "$SOCKET_PATH"
}

case "$1" in
  start)
    start_app
    ;;
  stop)
    stop_app
    ;;
  status)
    if status_app; then
      exit 0
    fi
    exit 3
    ;;
  *)
    echo "Unknown command: $1" > "$TRIM_TEMP_LOGFILE"
    exit 1
    ;;
esac
```

脚本会启动 Python 服务，并让它监听 `${TRIM_APPDEST}/app.sock`。请使用环境变量定位安装路径，不要硬编码 `/var/apps/...`。

## 8. 打包应用

在项目目录中运行 `fnpack`：

```bash
fnpack build --nosign
```

本例使用支持 `--nosign` 的 fnpack 生成本地调试包。将生成的 `.fpk` 文件安装到飞牛 fnOS 测试设备；正式提交前，请按 [应用签名](app-signing.md) 配置证书并重新签名打包。

## 下一步

继续阅读 [测试应用](test-application.md)。

---

- 上一页: [准备工作](prerequisites.md)
- 下一页: [测试应用](test-application.md)
