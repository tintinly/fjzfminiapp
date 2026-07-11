# 检测委托小程序

基于 [uni-app](https://uniapp.dcloud.io/) (Vue 2) 开发的微信小程序，服务于环境监测与检测实验室的业务管理需求。

> ⚠️ 项目使用了 `wx.*` 专属 API，仅支持微信小程序平台。

## 功能概览

| 模块 | 说明 |
|------|------|
| 登录认证 | 微信授权登录、LIMS 业务系统登录 |
| 检测委托 | 在线提交检测委托申请 |
| 任务进度 | 项目/任务进度跟踪与详情 |
| 订单管理 | 订单查询、下单、详情、评价 |
| 合同查询 | LIMS 合同信息检索 |
| 发票管理 | 发票记录查询与详情 |
| 回款查询 | 回款记录查询 |
| 待办/审批 | 待办事项查看与审批流程 |
| 个人中心 | 个人资料管理、联系客服、反馈建议、设置 |

## 技术栈

- **框架：** uni-app (Vue 2)
- **UI：** ColorUI + uni-ui
- **加密：** RSA (jsencrypt)、MD5
- **样式：** SCSS/Sass
- **构建：** Vue CLI 4 + @dcloudio/vue-cli-plugin-uni

## 项目结构

```
fjzfminiapp/
├── src/
│   ├── pages/          # 页面组件
│   ├── components/     # 公共组件
│   ├── common/         # 工具函数（HTTP、加密、权限等）
│   ├── colorui/        # ColorUI 样式框架
│   ├── uni_modules/    # uni-app 官方组件模块
│   ├── static/         # 静态资源
│   ├── App.vue         # 应用入口
│   ├── main.js         # 主入口
│   ├── pages.json      # 页面路由配置
│   └── manifest.json   # 应用配置清单
└── package.json
```

## 开发指南

### 环境要求

- Node.js >= 12
- 微信开发者工具
- [HBuilderX](https://www.dcloud.io/hbuilderx.html)（推荐）或 VS Code

### 命令

```bash
npm install              # 安装依赖
npm run dev:mp-weixin    # 本地开发
npm run build:mp-weixin  # 构建打包
```

启动后在微信开发者工具中导入 `dist/dev/mp-weixin` 目录即可预览。

## 配置说明

### 后端接口地址

[src/App.vue](src/App.vue) `globalData.host`：

```js
host: 'https://lims.xxxx.com:8090',  // 生产环境
// host: 'http://localhost:8087',       // 本地开发
```

### 微信小程序 AppID

[src/manifest.json](src/manifest.json) `mp-weixin.appid`：

```json
"mp-weixin": { "appid": "wx11111111111111" }
```
