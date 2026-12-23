# ChatServer 分布式集群聊天服务器

基于 Muduo 高性能网络库开发的 Linux C++ 聊天服务器，使用 MySQL 持久化业务数据、Redis 发布/订阅实现跨节点消息路由，配合 Nginx TCP 四层负载均衡支持多服务节点集群部署。

## 功能特性

- 用户注册、登录、注销，禁止同一账号重复登录
- 好友添加、好友列表查询
- 群组创建、加入群组、群聊，区分创建者与普通成员角色
- 一对一私聊、群聊；对方离线时消息写入离线消息表，登录后自动拉取
- 多节点集群：各节点通过 Redis 订阅用户通道，跨节点转发私聊和群聊消息
- Nginx stream 四层负载均衡，将客户端连接分发到不同 ChatServer 节点

## 技术栈

| 组件 | 用途 |
| --- | --- |
| C++11 / Muduo | 基于 Reactor 的多线程 TCP 网络编程 |
| nlohmann/json | 通信协议序列化（仓库已内置 `thirdparty/json.hpp`） |
| MySQL | 用户、好友、群组、离线消息持久化 |
| hiredis | 连接 Redis，实现跨节点消息发布/订阅 |
| Nginx (stream) | TCP 四层负载均衡 |

## 项目结构

```
.
├── bin/                    编译产物（预编译的 ChatServer、ChatClient）
├── build/                  历史 CMake 构建目录（建议本地重新构建）
├── include/
│   ├── public.hpp          客户端/服务端公共消息类型定义
│   └── server/             服务端头文件
│       ├── chatserver.hpp
│       ├── chatservice.hpp
│       ├── db/             MySQL 连接封装
│       ├── model/          数据表操作封装
│       └── redis/          Redis 发布/订阅封装
├── src/
│   ├── client/             客户端实现
│   └── server/             服务端实现
├── test/                   学习测试代码（json、muduo 示例）
├── thirdparty/json.hpp     第三方 JSON 库
├── CMakeLists.txt
└── autobuild.sh
```

## 环境依赖与构建

### 依赖安装（Ubuntu/Debian 示例）

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake libboost-dev libmysqlclient-dev libhiredis-dev
```

Muduo 需要单独编译安装（默认安装到 `/usr/local`）：

```bash
git clone https://github.com/chenshuo/muduo.git
cd muduo
mkdir -p build && cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

### 编译

```bash
rm -rf build && mkdir build && cd build
cmake ..
make -j$(nproc)
```

也可以直接执行仓库根目录的脚本（仓库中该文件没有可执行权限，需用 bash 运行）：

```bash
bash autobuild.sh
```

编译完成后生成 `bin/ChatServer` 和 `bin/ChatClient`。

> 说明：仓库中的 `build/` 为历史构建目录，可能带有旧机器的 CMake 缓存，建议按上面步骤清理后重新构建。`CMakeLists.txt` 中 `link_directories(/usr/lib64/mysql)` 为旧发行版路径，如果链接时找不到 `mysqlclient`，请改为本机 MySQL 库目录或移除该行。

## 数据库准备

在 MySQL 中创建 `chat` 库及以下表：

```sql
CREATE DATABASE IF NOT EXISTS chat DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE chat;

CREATE TABLE IF NOT EXISTS user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(50) NOT NULL,
    state ENUM('online', 'offline') NOT NULL DEFAULT 'offline'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS friend (
    userid INT NOT NULL,
    friendid INT NOT NULL,
    PRIMARY KEY (userid, friendid)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS allgroup (
    id INT PRIMARY KEY AUTO_INCREMENT,
    groupname VARCHAR(50) NOT NULL,
    groupdesc VARCHAR(200) NOT NULL DEFAULT ''
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS groupuser (
    groupid INT NOT NULL,
    userid INT NOT NULL,
    grouprole ENUM('creator', 'normal') NOT NULL DEFAULT 'normal',
    PRIMARY KEY (groupid, userid)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS offlinemessage (
    userid INT NOT NULL,
    message TEXT NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

数据库连接信息目前硬编码在 `src/server/db/db.cpp`，默认配置为：

| 配置项 | 默认值 |
| --- | --- |
| 地址 | `127.0.0.1:3306` |
| 用户名 | `root` |
| 密码 | `123456` |
| 库名 | `chat` |

部署前请按实际环境修改。代码中连接建立后执行了 `set names gbk`，如果客户端中文显示乱码，可将其改为 `set names utf8mb4`，并保持表字符集为 `utf8mb4`。

## Redis 准备

Redis 用于跨节点消息转发：用户登录后订阅通道 `channel(id)`，其他节点向该通道发布消息，由订阅节点转发给对应用户连接。

```bash
sudo apt-get install -y redis-server
redis-server --daemonize yes
```

当前代码连接 `127.0.0.1:6379`、无密码认证，配置位于 `src/server/redis/redis.cpp`。多机部署时需要将所有节点指向同一个 Redis 实例，修改该文件中的地址与端口即可。

## 启动方式

建议启动顺序：MySQL → Redis → ChatServer → ChatClient。

```bash
# 启动单个聊天服务器节点
./bin/ChatServer 127.0.0.1 6000

# 启动客户端并连接
./bin/ChatClient 127.0.0.1 6000
```

服务端参数为 `监听 IP 监听端口`，客户端参数为 `服务器 IP 服务器端口`。

### 多节点与 Nginx 负载均衡

启动多个节点：

```bash
./bin/ChatServer 127.0.0.1 6000
./bin/ChatServer 127.0.0.1 6001
./bin/ChatServer 127.0.0.1 6002
```

Nginx 需在编译时启用 `stream` 模块（Nginx 1.9+ 默认随源码提供，编译参数加 `--with-stream`）。`nginx.conf` 示例：

```nginx
stream {
    upstream chatserver {
        server 127.0.0.1:6000 weight=1 max_fails=3 fail_timeout=30s;
        server 127.0.0.1:6001 weight=1 max_fails=3 fail_timeout=30s;
        server 127.0.0.1:6002 weight=1 max_fails=3 fail_timeout=30s;
    }

    server {
        listen 8000;
        proxy_pass chatserver;
        proxy_connect_timeout 1s;
        proxy_timeout 10s;
    }
}
```

客户端改为连接 Nginx 监听端口：

```bash
./bin/ChatClient 127.0.0.1 8000
```

## 客户端使用

启动客户端后先选择 `1. login`、`2. register` 或 `3. quit`。登录成功后进入聊天主菜单，支持以下命令：

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `help` | 查看命令列表 | `help` |
| `chat` | 一对一私聊 | `chat:2:hello` |
| `addfriend` | 添加好友 | `addfriend:2` |
| `creategroup` | 创建群组 | `creategroup:dev:开发交流群` |
| `addgroup` | 加入群组 | `addgroup:1` |
| `groupchat` | 群聊 | `groupchat:1:大家好` |
| `loginout` | 注销并返回初始菜单 | `loginout` |

## 通信协议

客户端与服务端之间使用 JSON 文本协议，一条 TCP 数据包对应一条 JSON 消息，字符串以 `\0` 结尾。公共字段 `msgid` 定义在 `include/public.hpp`：

| msgid | 名称 | 方向 | 说明 |
| --- | --- | --- | --- |
| 1 | `LOGIN_MSG` | C → S | 登录 |
| 2 | `LOGIN_MSG_ACK` | S → C | 登录响应 |
| 3 | `LOGINOUT_MSG` | C → S | 注销 |
| 4 | `REG_MSG` | C → S | 注册 |
| 5 | `REG_MSG_ACK` | S → C | 注册响应 |
| 6 | `ONE_CHAT_MSG` | C → S / S → C | 一对一聊天及转发 |
| 7 | `ADD_FRIEND_MSG` | C → S | 添加好友 |
| 8 | `CREATE_GROUP_MSG` | C → S | 创建群组 |
| 9 | `ADD_GROUP_MSG` | C → S | 加入群组 |
| 10 | `GROUP_CHAT_MSG` | C → S / S → C | 群聊及转发 |

常用报文示例：

登录请求：

```json
{"msgid":1,"id":1,"password":"123456"}
```

登录成功响应：

```json
{"msgid":2,"errno":0,"id":1,"name":"alice","offlinemsg":["..."],"friends":["..."],"groups":["..."]}
```

登录失败响应：

```json
{"msgid":2,"errno":1,"errmsg":"id or password is invalid!"}
```

注册请求：

```json
{"msgid":4,"name":"alice","password":"123456"}
```

注册成功响应：

```json
{"msgid":5,"errno":0,"id":1}
```

私聊消息：

```json
{"msgid":6,"id":1,"name":"alice","toid":2,"msg":"hello","time":"2026-01-01 12:00:00"}
```

添加好友：

```json
{"msgid":7,"id":1,"friendid":2}
```

创建群组：

```json
{"msgid":8,"id":1,"groupname":"dev","groupdesc":"开发交流群"}
```

加入群组：

```json
{"msgid":9,"id":1,"groupid":1}
```

群聊消息：

```json
{"msgid":10,"id":1,"name":"alice","groupid":1,"msg":"hello","time":"2026-01-01 12:00:00"}
```

说明：登录、注册有明确的响应报文；私聊、群聊、添加好友、创建群组、加入群组、注销为 fire-and-forget 语义，服务端不返回 ACK。

## 已知限制

- 本项目定位为学习/技术实践项目；数据库账号密码、Redis 地址均硬编码在源码中，密码明文存储，SQL 使用字符串拼接，未做生产级安全与参数化处理
- 服务端与客户端仅支持 Linux 环境（依赖 Muduo、`pthread` 及 POSIX API）
- 多节点部署要求所有节点连接同一个 MySQL 与同一个 Redis；当前默认地址为 `127.0.0.1`，跨机部署需修改源码中的连接配置
- 聊天消息无送达确认与重发机制；仅离线消息写入 `offlinemessage` 表，在线消息不落库
- 仓库中的 `bin/` 与 `build/` 为历史提交产物，实际使用请重新编译
