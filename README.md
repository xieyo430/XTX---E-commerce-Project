# vue-rabbit（小兔鲜电商项目）
这是一个基于 Vue 3 + Vite 构建的电商前端项目，实现小兔鲜电商平台核心业务功能（商品展示、购物车、用户中心等）。

## 🌟 项目特性
- 基于 Vue 3 + Composition API 开发，代码结构更清晰
- Vite 构建：开发热更新快、生产构建体积小
- 模块化封装：API 请求、工具函数、组件按需拆分
- 路由管理：Vue Router 实现页面跳转/嵌套路由
- 状态管理：Pinia（Vue 3 官方推荐）管理全局状态
- 样式方案：支持 CSS 预处理器（Less/Sass），样式模块化

## 🛠 技术栈
| 技术         | 说明                | 官方文档                                  |
|--------------|---------------------|-------------------------------------------|
| Vue 3        | 前端框架            | https://vuejs.org/                        |
| Vite         | 构建工具            | https://vitejs.dev/                       |
| Vue Router   | 路由管理            | https://router.vuejs.org/                 |
| Pinia        | 状态管理            | https://pinia.vuejs.org/                  |
| Element Plus | UI 组件库（可选）| https://element-plus.org/                 |
| Axios        | HTTP 请求库         | https://axios-http.com/                   |

## 🚀 快速开始

### 环境要求
- Node.js：v16.x 及以上（推荐 v18）
- npm / yarn / pnpm：包管理工具（推荐 npm）

### 1. 克隆仓库
```sh
git clone https://github.com/你的用户名/XTX---E-commerce-Project.git
cd XTX---E-commerce-Project
2. 安装依赖
sh
npm install
# 若安装缓慢，可切换淘宝镜像
npm install --registry=https://registry.npm.taobao.org
3. 开发环境运行
sh
npm run dev
运行成功后，浏览器访问 http://127.0.0.1:5173/（端口号以终端输出为准），即可看到项目首页。
4. 生产环境构建
sh
npm run build
构建完成后，项目根目录会生成 dist 文件夹，可将该文件夹部署到服务器。
5. 代码规范检查
sh
npm run lint
检查代码是否符合 ESLint 规范，修复语法错误和格式问题。
6. 预览生产构建结果
sh
npm run preview
本地预览构建后的生产包效果。
 项目目录结构
plaintext
XTX---E-commerce-Project/
├── README.md               # 项目说明文档
├── index.html              # 入口 HTML
├── package.json            # 项目依赖和脚本配置
├── vite.config.js          # Vite 配置文件
├── jsconfig.json           # JavaScript 配置
├── public/                 # 静态资源（不会被 Vite 处理）
│   └── favicon.ico         # 网站图标
└── src/                    # 源代码目录
    ├── App.vue             # 根组件
    ├── main.js             # 入口文件（创建 Vue 实例、挂载路由/状态等）
    ├── apis/               # API 请求封装（接口地址、请求方法）
    ├── assets/             # 静态资源（图片、字体、全局样式等）
    ├── components/         # 通用组件（如按钮、卡片、导航等）
    ├── composables/        # 组合式函数（复用逻辑）
    ├── directives/         # 自定义指令
    ├── router/             # 路由配置（路由规则、守卫等）
    ├── stores/             # Pinia 状态管理（全局状态、模块状态）
    ├── styles/             # 全局样式（重置样式、变量、混入等）
    ├── utils/              # 工具函数（时间格式化、请求拦截、本地存储等）
    └── views/              # 页面级组件（对应路由页面）
📖 核心模块说明
1. API 模块（src/apis）
封装所有后端接口请求，统一管理接口地址，示例：
js
// src/apis/goods.js
import request from '@/utils/request'

// 获取商品列表
export const getGoodsList = (params) => {
  return request({
    url: '/api/goods/list',
    method: 'get',
    params
  })
}
2. 路由配置（src/router）
实现页面路由跳转，支持嵌套路由、路由守卫，示例：
js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import Home from '@/views/Home.vue'

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  },
  {
    path: '/goods/:id',
    name: 'GoodsDetail',
    component: () => import('@/views/GoodsDetail.vue') // 懒加载
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
3. 状态管理（src/stores）
基于 Pinia 管理全局状态，示例：
js
// src/stores/cart.js
import { defineStore } from 'pinia'

export const useCartStore = defineStore('cart', {
  state: () => ({
    list: []
  }),
  actions: {
    addToCart(goods) {
      this.list.push(goods)
    },
    removeFromCart(id) {
      this.list = this.list.filter(item => item.id !== id)
    }
  },
  getters: {
    cartCount: (state) => state.list.length
  }
})
4. 工具函数（src/utils）
封装通用工具函数，如时间格式化、本地存储、请求拦截等，示例：
js
// src/utils/formatTime.js
export const formatTime = (time) => {
  const date = new Date(time)
  return date.toLocaleString('zh-CN')
}
⚙️ 自定义配置
Vite 配置（vite.config.js）
可根据需求修改 Vite 配置，如端口、代理、别名等：
js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'

export default defineConfig({
  plugins: [vue()],
  // 配置别名
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src')
    }
  },
  // 开发服务器配置
  server: {
    port: 5173, // 自定义端口
    proxy: {
      // 接口代理（解决跨域）
      '/api': {
        target: 'https://api.xxx.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  }
})
🤝 贡献说明
Fork 本仓库
创建特性分支（git checkout -b feature/xxx）
提交代码（git commit -m 'feat: 新增xxx功能'）
推送分支（git push origin feature/xxx）
提交 Pull Request
📄 许可证
本项目基于 MIT 许可证开源，详情请查看 LICENSE 文件
📞 问题反馈
若使用过程中遇到问题，可通过以下方式反馈：
邮箱：1418371178@qq.com
