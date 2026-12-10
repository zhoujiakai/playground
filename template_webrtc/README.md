# 会议管理和在线音视频会议
可进行会议和文件管理，支持在线音视频会议。

frontend：Vue 3 + Element Plus + Socket.IO

backend：ASP.NET Core + PostgreSQL + Redis

## 快速开始

Docker部署：

```bash
# 使用默认配置
cp infra/.env.example infra/.env
# 启动数据库和前后端
cd infra && docker-compose up -d
```

本地开发：



```bash
# 环境要求：
#  Docker：运行 PostgreSQL、Redis 等基础设施
#  Node.js ≥ 16：前端开发
#  .NET SDK 10.0：后端开发

# 1.使用默认配置
cp infra/.env.example infra/.env
cp frontend/.env.local.example frontend/.env.local
# 2.运行数据库
cd infra && docker-compose up -d
# 3.启动后端
cd backend && dotnet run --project MeetingSystem.WEB
# 4. 启动前端
cd frontend && npm install && npm run serve
```

本地访问：

- 前端：http://localhost:8086
- Socket.IO 信令服务器：http://localhost:3001
- 后端：http://localhost:5000（Docker）/ http://localhost:7099（本地开发）
- PostgreSQL：localhost:5432
- Redis：localhost:6379
- pgAdmin（数据库可视化管理）：http://localhost:5050 ，登录账密 `admin@admin.com` / `admin123`。添加服务器时 Host 填 `postgres`，其余连接信息同 `infra/.env`

## 系统界面

### 1.师生登陆

![师生登陆](./assets/师生登陆.png)

### 2.在线会议

![视频会议](./assets/视频会议.png)

### 3.会议管理

![会议管理](./assets/会议管理.png)

### 4.文件管理

![报告管理](./assets/报告管理.png)

## <p align="center">结构

### 1.前端技术架构

![前端技术架构](./assets/前端技术架构.png)

### 2.WebRTC的组成部分

![WebRTC的组成部分](./assets/WebRTC的组成部分.png)

### 3.使用ORM框架

![使用ORM框架](./assets/使用ORM框架.png)

### 4.业务数据库E-R图

![业务数据库E-R图](./assets/业务数据库E-R图.png)



## 参考

- 后台管理模板：[vue3-element-admin](https://gitee.com/asaasa/vue3-element-admin)
- WebRTC界面：[WebRTC视频会议系统源码](https://www.bilibili.com/video/BV1GN411f7L2)
