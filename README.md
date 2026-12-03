# 韶商汇管理端 · ShaoShop-Admin

![包装台、包裹和分类卡片](docs/showcase/banner.jpg)

*生成插图，非后台界面截图。*

顾客在 [ShaoShop 微信小程序](https://github.com/HuaHua-Technophile/ShaoShop) 里逛商城，管理人员在管理端整理商品的分类、标签和规格。登录后，页面根据服务端返回的菜单建立导航，最近打开的页面会留在顶部标签栏。前端使用 Vue 3、TypeScript、Vite 和 Element Plus。

[🗂️ 看商品分类](#从商品分类看起) · [🔎 排查菜单](#在测试环境走一遍商品分类)

[项目网站](https://huahua-technophile.github.io/ShaoShop-Admin/) · [🧰 本机运行](#在本机运行)

只有前端源码时，最直接的读法是先把商品分类、标签、规格这三页认出来。拿到有权限的测试 API 后，再跟着下面的菜单流程图核对登录到分类页这一段。

## 从商品分类看起

打开「商品分类」，可以按名称、分类 ID、父分类 ID 或状态筛选。展开表格中的一行，就能看到已有的子分类。标签和规格使用各自的页面维护，不用在一张表里录完所有信息。

| 源码入口 | 可以看到什么 |
| --- | --- |
| [商品分类](src/views/ProductClassification/)、[商品标签](src/views/ProductLabel/)、[商品规格](src/views/ProductSpecifications/) | 查询、编辑与列表交互，分类树和规格明细 |
| [满减规则](src/views/ReductionRules/) | 规则列表、门槛、优惠金额、生效时段，以及新增和编辑表单 |
| [角色](src/views/RoleManagement/)、[菜单](src/views/MenuManagement/)、[字典](src/views/DictManagement/)、[站内信](src/views/SystemMessage/) | 角色关联菜单、系统数据维护和消息查看等管理界面 |

商品列表、订单列表、退款申请、优惠券和财务报表等页面仍有占位。GitHub Pages 展示项目说明，管理端登录和数据操作需要另行提供兼容的 API 与测试账号。

## 在本机运行

使用 Node.js 22 和 pnpm 9，按仓库锁文件安装依赖：

```sh
git clone https://github.com/HuaHua-Technophile/ShaoShop-Admin.git
cd ShaoShop-Admin
pnpm install --frozen-lockfile
```

登录页一打开就会请求插图接口，所以先配置测试环境，再打开页面。

1. 在本地工作副本里，把 [`src/api/instance.ts`](src/api/instance.ts) 的 `baseURL` 换成你有权限使用的测试 API。
2. 在本地副本的登录组件里移除表单预填值，准备测试账号和它应能访问的菜单。账号和接口配置留在本地。
3. 启动前端后，用干净的浏览器配置打开 Vite 给出的本机地址。前端会从浏览器本地存储读取登录令牌，菜单和标签栏也会保留旧状态。

```sh
pnpm dev --host 127.0.0.1
```

### 登录后没有菜单怎么办

在浏览器开发者工具的「网络」面板里，先确认请求确实发到了测试 API，再看登录和菜单请求的结果。如果登录成功却没有栏目，核对测试账号的菜单权限和接口返回的路径。[`src/utils/addMenuRouter/`](src/utils/addMenuRouter/) 用这些路径寻找 `src/views/` 下的页面。拿到「商品分类」权限后，可以先在测试环境打开分类列表，确认筛选和展开子分类所需的数据都能读取。

### 构建与预览

`pnpm build` 先做 TypeScript 检查，再构建前端。在 Node.js 22.23.2 和 pnpm 9.15.9 上使用当前锁文件时，`vue-tsc 1.8.27` 和 `TypeScript 5.8.3` 的组合会在类型检查阶段报错。需要仅生成静态构建产物时，可以直接运行 Vite，这条命令会跳过类型检查：

```sh
pnpm exec vite build
```

测试地址会随前端一起构建。完成上述配置再构建，然后用 `pnpm preview --host 127.0.0.1` 在本机查看产物。

## 在测试环境走一遍商品分类

[![韶商汇管理端菜单流程图，测试账号登录后从接口读取菜单，再从前端视图目录加载页面](docs/showcase/menu-flow.jpg)](docs/showcase/menu-flow.jpg)

从一个权限清楚的测试账号开始。先确认登录后侧栏出现商品相关栏目，再在分类页用一个测试分类名筛选，展开父分类确认层级是否来自测试接口。

- **先看权限链。** 已能登录但侧栏没有分类入口时，核对服务返回给当前角色的菜单，再看[动态路由](src/router/)如何把它装到布局。
- **再看页面链。** 分类、标签和规格分开维护。修改一个测试分类时，可从[商品相关视图](src/views/)找到列表、筛选项和表单一路对应到接口。
- **最后核对联调范围。** 前端能打开一张表单，和完整跑通下单或财务流程是两回事。当前这些占位模块可用于核对导航，验证业务时应选实际已接上接口的页面。

仓库只提供管理前端。[韶商汇小程序](https://github.com/HuaHua-Technophile/ShaoShop)是配套客户端，商品和订单等数据仍由各自配置的业务测试 API 提供。

## 源码导航

- [src/views/](src/views/) 按业务页面分目录。
- [src/router/](src/router/) 管理基础路由与登录后导航，[src/stores/](src/stores/) 保存菜单、访问记录和主题状态。
- [src/api/](src/api/) 封装 Vue 前端使用的请求，[src/components/](src/components/) 提供表格、抽屉与筛选组件。

