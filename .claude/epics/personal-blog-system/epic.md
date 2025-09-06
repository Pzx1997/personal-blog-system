---
name: personal-blog-system
status: backlog
created: 2025-09-06T08:59:01Z
progress: 0%
prd: .claude/prds/personal-blog-system.md
github: [将在同步到 GitHub 时更新]
---

# 史诗：个人博客系统

## 概述

基于前后端分离架构的个人博客平台，前端采用 Next.js 15 + React 19，后端使用独立的 Node.js 服务，PostgreSQL 数据库和 Prisma ORM，专为中国云环境优化。Next.js 仅作为 BFF（Backend For Frontend）层处理 SSR 和前端逻辑，独立的 Node.js 后端服务处理核心业务逻辑。

## 架构决策

**核心技术选择：**
- Next.js 15 App Router - BFF 层，处理 SSR 和前端路由
- 独立 Node.js + Express 后端 - 核心业务逻辑和 API 服务
- PostgreSQL + Prisma - 类型安全的数据库访问
- Tailwind CSS - 快速 UI 开发，减少自定义样式
- MDX - markdown 处理，支持 React 组件

**设计模式：**
- 前后端分离架构 - 独立开发、部署和扩展
- BFF 模式 - Next.js API Routes 作为前端适配层
- RESTful API 设计 - 标准化的后端接口
- 微服务友好 - 预留后续服务拆分能力
- 服务端组件优先 - 提升性能和 SEO

## 技术方案

### 前端组件架构

**页面组件：**
- 博客首页和文章详情页（SSR）
- 作品集和项目展示页
- 管理后台界面
- 响应式导航和布局组件

**状态管理：**
- 利用 React 19 的内置状态管理
- 服务端状态通过 Next.js 数据获取
- 客户端状态仅用于 UI 交互

**用户交互模式：**
- 文章阅读和导航
- markdown 编辑器（实时预览）
- 图片上传和管理
- 评论系统交互

### BFF 层（Next.js API Routes）

**前端适配接口：**
- `/api/posts` - 调用后端文章服务，处理 SSR 数据
- `/api/projects` - 调用后端项目服务，处理前端展示
- `/api/media/upload` - 处理文件上传，代理到后端
- `/api/auth/session` - 管理前端会话状态
- `/api/sitemap` - 生成站点地图

**BFF 职责：**
- 数据格式转换和聚合
- 前端会话管理
- 请求代理和缓存
- SSR 数据预取
- 错误处理和重试

### 后端服务（独立 Node.js）

**核心 API 设计：**
- `POST/GET/PUT/DELETE /posts` - 文章完整 CRUD
- `POST/GET/PUT/DELETE /projects` - 项目管理
- `POST /media/upload` - 文件上传处理
- `POST/GET/PUT/DELETE /comments` - 评论系统
- `POST /auth/login` - 管理员认证
- `GET /analytics` - 访问统计数据

**数据模型：**
```
Post (文章)
├── id, slug, title, content, excerpt
├── tags[], category, featured
├── publishedAt, status, viewCount
└── seoMeta {title, description, keywords}

Project (项目)
├── id, slug, title, description
├── technologies[], category
├── images[], demoUrl, githubUrl
├── featured, order, status
└── createdAt, updatedAt

Media (媒体)
├── id, filename, originalName
├── url, cdnUrl, type, size
├── alt, description
└── uploadedAt, userId

Comment (评论)
├── id, content, author, email
├── postId, parentId, replies[]
├── status, isSpam, ip
└── createdAt, approvedAt

Analytics (分析)
├── pageViews, uniqueVisitors
├── referrers[], devices[]
└── date, metrics
```

**业务逻辑服务：**
- **内容服务**：文章发布、草稿管理、SEO 优化
- **项目服务**：作品集管理、分类排序
- **媒体服务**：文件上传、图片优化、CDN 集成
- **评论服务**：评论审核、垃圾邮件过滤、回复管理
- **认证服务**：JWT 管理、权限控制
- **分析服务**：访问统计、性能监控

### 基础设施

**服务部署架构：**
- **前端服务**：Next.js 应用 (端口 3000)
- **后端服务**：Node.js API 服务 (端口 3001)
- **数据库**：PostgreSQL (阿里云 RDS)
- **文件存储**：阿里云 OSS
- **反向代理**：Nginx 统一入口

**Docker 容器化：**
```
Frontend Container (Next.js)
├── Dockerfile.frontend
├── 环境变量：API_BASE_URL
└── 端口映射：3000

Backend Container (Node.js)
├── Dockerfile.backend  
├── 环境变量：DATABASE_URL, OSS_CONFIG
└── 端口映射：3001

Nginx Container
├── nginx.conf 配置
├── 前端路由 -> frontend:3000
├── API 路由 (/api/v1/*) -> backend:3001
└── 静态文件 -> CDN
```

**扩展策略：**
- 前后端独立水平扩展
- 数据库读写分离（可选）
- Redis 缓存层（后端 API 缓存）
- CDN 加速静态资源

**监控和可观测性：**
- 前后端应用性能监控（APM）
- 容器健康检查和自动重启
- 数据库性能监控
- 错误日志聚合和告警

## 实施策略

**开发阶段：**
1. **基础架构**：前后端项目搭建、数据库设计、开发环境配置
2. **后端核心**：Node.js API 服务、数据模型、业务逻辑
3. **前端开发**：Next.js 应用、BFF 层、用户界面
4. **系统集成**：前后端联调、功能测试、性能优化
5. **生产部署**：容器化部署、监控配置、上线验证

**风险缓解：**
- 使用成熟的技术栈减少未知风险
- 渐进式开发，先实现核心功能
- 完整的本地开发环境配置

**测试策略：**
- 单元测试覆盖关键业务逻辑
- 集成测试验证 API 端点
- 端到端测试验证用户流程
- 性能测试确保加载速度

## 任务分解预览

高级任务分类将创建：
- [ ] 项目架构初始化：前后端项目搭建、开发环境、工具配置
- [ ] 后端 API 服务：Node.js + Express 基础架构、路由设计
- [ ] 数据层实现：PostgreSQL + Prisma 模型、迁移、种子数据
- [ ] 核心业务服务：文章管理、项目管理、媒体处理、用户认证
- [ ] BFF 层开发：Next.js API Routes、数据聚合、会话管理
- [ ] 前端用户界面：页面组件、响应式设计、交互功能
- [ ] 内容管理后台：管理界面、编辑器集成、媒体库
- [ ] 系统集成测试：前后端联调、API 测试、用户流程验证
- [ ] 容器化部署：Docker 配置、Nginx 代理、云服务集成
- [ ] 监控和文档：性能监控、部署文档、用户指南

## 依赖关系

**外部服务依赖：**
- 阿里云 ECS/RDS/OSS 服务
- 域名和 SSL 证书服务
- 邮件发送服务（联系表单）
- CDN 服务（静态资源加速）

**内部团队依赖：**
- 个人开发项目，无团队依赖
- 设计素材和品牌资源自主决定

**前置工作：**
- 云服务账号和基础资源申请
- 域名注册和 DNS 配置
- 开发环境和工具链准备

## 成功标准（技术）

**性能基准：**
- 首页加载时间 < 2 秒（3G 网络）
- Lighthouse 性能分数 > 90
- 核心 Web 指标全部达到"良好"标准
- 图片优化和懒加载实现

**质量门禁：**
- 代码测试覆盖率 > 80%
- TypeScript 严格模式无错误
- 安全扫描无高危漏洞
- 可访问性分数 > 90

**验收标准：**
- 所有 PRD 功能需求完全实现
- 管理后台完全可用
- SEO 优化效果可验证
- 移动端体验优化

## 预估工作量

**总体时间线：**
- 开发周期：6-8 周（兼职开发）
- MVP 版本：4 周
- 完整功能：6 周
- 优化和部署：2 周

**资源需求：**
- 1 名全栈开发者（个人项目）
- 云服务成本：¥400-700/月
- 域名和工具成本：¥500/年

**关键路径项目：**
1. 数据库设计和 API 开发（2 周）
2. 前端界面和用户体验（2 周）
3. 内容管理和编辑器（1 周）
4. 部署和优化配置（1 周）

## 任务已创建
- [ ] 001.md - 项目架构初始化 (parallel: true)
- [ ] 002.md - 后端 API 服务基础 (parallel: false) 
- [ ] 003.md - 数据层设计实现 (parallel: true)
- [ ] 004.md - 核心业务服务实现 (parallel: false)
- [ ] 005.md - BFF 层开发 (parallel: false)
- [ ] 006.md - 前端用户界面核心 (parallel: false)
- [ ] 007.md - 内容管理后台 (parallel: false)
- [ ] 008.md - 系统集成测试 (parallel: false)
- [ ] 009.md - 容器化部署 (parallel: false)
- [ ] 010.md - 监控文档完善 (parallel: true)

总任务数：10
并行任务：3 个（001, 003, 010）
顺序任务：7 个
预估总工作量：144-172 小时