# 基于SpringBoot+Vue的计科学院学生竞赛信息系统的开发与设计

**项目编号** `A-195`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-195，基于SpringBoot+Vue的计科学院学生竞赛信息系统的开发与设计」。具体材料以回复为准。

## 项目简介

为管理员提供用户、统计、Achievement、比赛、注册、公告等后台管理能力，保证基础数据可维护、业务记录可追溯。

为学生提供用户、统计、Achievement、比赛、注册等前台功能，覆盖从进入到办结的完整链路。

**功能范围覆盖**　竞赛发布、个人与组队报名、报名审核导出、成果录入、证书材料归档、批量导入。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

- **角色划分**　admin / student，权限通过用户表的角色字段控制。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- 展示该模块的核心业务信息，字段与后端返回结构一致。
- **展示列**　分类名称 / 父级分类ID(NULL表示一级分类) / 排序号 / 创建时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**F1-5 权限拦截**

- **前端路由守卫**　未登录用户自动跳转登录页，已登录用户根据角色显示对应菜单。
- **后端接口鉴权**　基于 Spring Security + JWT 实现接口级别的权限校验。

- **导出 Excel 文件，包含**　学生姓名、学号、竞赛名称、获奖等级、指导教师、获奖时间。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_role、sys_menu、sys_role_menu）建立索引，13 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-195/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
