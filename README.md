# HankLian Resource Gateway

HankLian Resource Gateway 是一个面向技术研究、数据分析与数字信息追踪领域的轻量级外链资源整合平台。项目定位于为开发者、研究人员及信息分析从业者提供结构化、可扩展的公开信息入口索引服务，解决多源信息分散、检索效率低下以及资源可信度难以快速评估等问题。本项目不对任何外部资源的内容合法性、实时可用性及数据准确性作出担保，所有外链均以原始形式收录，用户访问时需自行承担相关责任。

本项目采用静态站点生成逻辑与动态路由监测机制相结合的设计思路，核心功能围绕资源分类管理、可用性探测与访问路径优化展开。通过标准化的配置文件与模块化的解析脚本，使用者可在本地快速部署一套私有的外链导航服务，适用于内部知识库建设、威胁情报线索汇聚、垂直领域信息监控等场景。项目遵循 MIT 开源协议，所有代码与资源映射规则均对外公开，鼓励社区贡献与二次开发。

## 功能概览

- **多源外链统一收录** 支持对裸域名、带协议前缀的完整 URL 以及带子域名的复杂链接进行标准化录入与分类管理，提供 YAML 与 JSON 双格式导入导出能力。

- **资源分类与标签系统** 内置五级分类体系，允许用户为每个资源条目分配领域标签、可信度等级及更新频率标记，便于后续过滤与排序。

- **可用性周期性监测** 集成轻量级 HTTP 探活模块，可定时检测每个收录链接的响应状态码、响应时间及证书有效性，结果以仪表板形式呈现。

- **访问日志统计分析** 记录资源被点击的次数、来源 IP 属地及访问时段分布，辅助管理员识别高频资源与潜在异常访问行为。

- **黑白名单访问控制** 支持基于 IP 段、用户代理及引用来源的访问过滤策略，适用于内网部署或半公开场景下的权限管理。

- **资源导出与订阅接口** 提供标准化的 RSS 订阅源及 JSON API 接口，允许第三方系统定期拉取资源变更增量，实现自动化联动。

- **全量配置热加载** 资源映射表与分类规则支持在不重启服务的情况下动态生效，降低运维变更成本。

## 应用场景

- **企业内部知识库构建** 技术团队可将本项目部署为内部文档导航页，集中存放常用的技术文档入口、开源镜像站地址及内部 Jenkins、GitLab 等工具链接，减少成员记忆成本。

- **网络安全情报聚合** 安全研究员可借助本项目收录多个威胁情报源、恶意样本分析平台及 CVE 公告站点，利用分类标签快速定位特定漏洞编号或攻击组织相关的信息入口。

- **教育培训资源索引** 高校教师或培训机构可将本项目改造为课程参考资料导航，按学科方向归类外部视频教程、在线编译器、学术论文预印本服务器等资源，方便学生课后拓展。

- **个人研究助理工具** 独立开发者或数据分析师可使用本项目建立个人研究门户，集中管理 API 文档、数据开放平台、统计年鉴发布页等高频访问资源，配合可用性监测功能及时剔除失效链接。

## 快速开始

以下步骤适用于 Linux / macOS 环境，Windows 用户建议通过 WSL 或 Git Bash 执行。

```bash
# 1. 克隆项目仓库至本地
git clone https://github.com/hanklian/hanklian-resource-gateway.git
cd hanklian-resource-gateway

# 2. 安装项目依赖（需 Node.js 18+ 与 npm 9+）
npm install

# 3. 复制示例配置文件并自定义资源列表
cp config/resources.example.yaml config/resources.yaml

# 4. 执行本地构建与开发服务器启动
npm run build
npm start
```

服务启动后，访问 `http://127.0.0.1:3000` 即可查看默认仪表板界面。如需修改监听端口或调整探活间隔，请编辑 `config/system.yaml` 中的相应字段。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Node.js | 18.x 或 20.x LTS | 项目运行时环境，建议使用 nvm 管理多版本 |
| npm | 9.x 或更高 | 用于安装依赖包及执行脚本命令 |
| SQLite3 | 系统自带或通过 npm 安装 | 轻量级嵌入式数据库，用于存储访问日志与监测结果 |
| Git | 2.25 或更高 | 用于克隆仓库及版本控制操作 |
| curl / wget | 任意稳定版本 | 可选组件，用于外部探活脚本的备选方案 |
| 系统内存 | 不低于 512 MB | 生产环境建议 1 GB 以上，用于支撑监测任务并发 |
| 磁盘空间 | 不低于 200 MB | 用于存放代码、数据库文件及日志归档 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-----------|
| 用户手册 | `/docs/user-guide/` | 如何添加新资源、如何修改分类标签、如何查看监测报告 |
| 运维指南 | `/docs/ops-guide/` | 如何配置反向代理、如何设置开机自启、如何备份数据库 |
| 开发者文档 | `/docs/dev-guide/` | 项目模块划分、插件扩展方式、API 接口详细说明 |
| 配置参考 | `/docs/config-reference/` | 所有 YAML 配置项的字段含义、默认值及合法取值范围 |
| 常见问题 | `/docs/faq/` | 收录的链接无法访问应如何处理、监测任务失败如何排查 |
| 版本日志 | `/CHANGELOG.md` | 每个版本的更新内容、破坏性变更及升级注意事项 |

## 资源列表

以下为项目初始收录的外部资源入口，按类别分组展示。所有 URL 均严格遵循用户提供的原始格式输出，未作任何改写或转义处理。

### 核心导航类

hanklianqianzhan.asia

hankliansaicheng.asia

hankliansheshoubang.asia

hanklianzhibogw.asia

### 辅助支持类

hanklianzhugongbang.asia

### 推荐扩展类

hanklianzhibogw.asia

hanklianqianzhan.asia

hankliansaicheng.asia

hankliansheshoubang.asia

hanklianzhugongbang.asia

hanklianzhibogw.asia

## 项目结构

```
hanklian-resource-gateway/
├── src/                           # 核心源码目录
│   ├── core/                      # 核心模块：配置加载、路由注册、生命周期管理
│   ├── parser/                    # 解析器模块：YAML/JSON 资源映射解析
│   ├── monitor/                   # 监测模块：HTTP 探活、状态持久化
│   ├── api/                       # RESTful API 路由实现
│   ├── web/                       # Web 界面渲染逻辑与模板引擎配置
│   └── utils/                     # 通用工具函数：日志格式化、时间处理、校验器
├── config/                        # 配置文件目录
│   ├── resources.yaml             # 用户自定义资源列表（核心配置）
│   ├── resources.example.yaml     # 资源列表示例文件
│   ├── system.yaml                # 系统级参数：端口、探活间隔、缓存策略
│   └── acl.yaml                   # 访问控制列表配置
├── public/                        # 静态资源目录
│   ├── css/                       # 样式表文件
│   ├── js/                        # 前端 JavaScript 脚本
│   └── assets/                    # 图片、字体等静态媒体文件
├── db/                            # SQLite 数据库文件存放目录（自动生成）
├── logs/                          # 日志归档目录（按日期轮转）
├── docs/                          # 完整文档目录（用户手册、运维指南、开发文档）
├── tests/                         # 单元测试与集成测试脚本
├── scripts/                       # 运维辅助脚本：数据迁移、备份、清理
├── .env.example                   # 环境变量示例文件
├── Dockerfile                     # 容器化构建定义
├── docker-compose.yml             # 本地开发环境容器编排
├── package.json                   # npm 项目配置文件
├── package-lock.json              # 依赖版本锁定文件
├── README.md                      # 项目主说明文档（即当前文件）
└── LICENSE                        # MIT 许可证文本
```

## 贡献指南

1. **Fork 主仓库并创建特性分支**：访问本项目 GitHub 页面，点击 Fork 按钮将仓库复制至个人账户，随后使用 `git checkout -b feature/your-feature-name` 创建新分支进行开发。

2. **遵循代码风格与测试规范**：所有 JavaScript 代码需通过 ESLint 配置检查（参见 `.eslintrc.js`），新增功能需附带对应的单元测试用例，测试覆盖率不得低于 80%。

3. **提交资源新增或修改请求**：若欲向公共资源列表添加新链接，请在 `config/resources.yaml` 中按既定格式追加条目，并在 Pull Request 描述中注明资源来源及分类依据。

4. **编写或更新相关文档**：任何功能性变更或配置项调整，均需同步更新 `/docs` 目录下对应的文档文件，确保文档与代码行为一致。

5. **发起 Pull Request 并等待审核**：完成上述步骤后，从特性分支向主仓库的 `main` 分支发起 PR，项目维护者将在 5 个工作日内进行代码审查与合并决策。

## 常见问题

**问：为什么部分收录的域名无法直接访问？**

答：本项目仅提供资源入口的索引与导航功能，不对目标服务器的可用性作出保证。受目标站点维护、网络环境限制、地域屏蔽或 DNS 解析策略等因素影响，部分链接可能在不同时间或不同网络下表现不一致。建议使用监测仪表板查看各资源的近期响应趋势，若持续不可用可考虑手动移出活跃列表。

**问：如何更新资源列表而不重启整个服务？**

答：项目支持热加载机制。修改 `config/resources.yaml` 文件后，向服务进程发送 `SIGHUP` 信号（例如 `kill -HUP <pid>`），或通过管理 API 的 `/admin/reload` 接口触发重新加载。加载过程中不影响正在处理的访问请求，新配置将在下一次路由匹配时生效。

**问：能否将本项目部署为 HTTPS 服务？**

答：可以。生产环境推荐在应用前端部署 Nginx 或 Caddy 等反向代理服务器，由代理层处理 TLS 终止。项目本身支持通过 `system.yaml` 中的 `server.https` 配置项直接启用自带 HTTPS（需提供证书路径），但出于安全维护便捷性考虑，社区更推荐使用外部代理方案。

## 许可证

MIT License

Copyright (c) 2026 HankLian Project Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-25 01:31:11
