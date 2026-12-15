# 基于SpringBoot+vue的在线商城系统的设计与实现

**项目编号** `A-086`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-086，基于SpringBoot+vue的在线商城系统的设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供订单、商品、售后、用户、商家、支付等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　商家入驻、商品上架与库存、购物车下单、订单发货与物流、用户评价、商家经营看板。

后端由 ProductController、ProductReviewController 承载，对应前端页面 1 个。

#### 适用角色

- **用户(Customer)**　普通消费者，浏览商品、购物下单。
- **商家(Merchant)**　店铺运营者，管理商品和订单。
- **管理员(Admin)**　系统管理员，管理整个平台。

#### 核心功能

**公共模块**

- **用户注册**　支持用户和商家注册，填写基本信息。
- **文件上传**　图片上传组件，保存到D盘根目录。
- **全局时间格式化**　统一处理所有时间显示格式。

- **状态驱动**　14 个字段使用枚举值表达业务状态（如 user.role、user.gender、user.status），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　订单号 / 用户ID / 商家用户ID / 订单总额 / 实付金额 / 状态:0-待支付,1-已支付,2-已发货,3-已收货,4-已完成,5-已取消,6-售后中,7-已退款,8-取消申请中 / 收货人 / 收货电话。
- **展示列**　商家用户ID / 分类ID / 商品名称 / 商品描述 / 商品价格 / 原价 / 库存 / 销量。

- **展示列**　用户名 / 密码(MD5加密) / 角色:1-用户,2-商家,3-管理员 / 昵称 / 邮箱 / 手机号 / 头像路径 / 性别:1-男,2-女。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 user、merchant_info、product_category）建立索引，16 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/01.jpg)
[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/02.jpg)

[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/03.jpg)
[![购物车结算与订单拆分效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/04.jpg)

[![管理员数据看板页面效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/05.jpg)
[![商品发布与图片上传效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/06.jpg)

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/07.jpg)
[![订单商品明细实体](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-086/08.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-086」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
