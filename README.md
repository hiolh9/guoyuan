# 果园汇 · Guoyuan Hui

马来西亚果园与顾客撮合平台静态网站。

## 功能

- 中文界面，专业轻松风格
- 主页展示多家精选果园（卡片）
- 点击进入果园详情页：介绍、产品价格、预订须知
- 下单表单：填写信息后一键跳转 WhatsApp（016-722 9681），自动带上订单内容
- 初期收取 **RM5 订位费**，引导顾客通过 WhatsApp 完成预订

## 技术

- 纯静态 HTML + Tailwind CSS（CDN）+ 少量原生 JS
- 无需构建，可直接部署到 GitHub Pages、Netlify、Vercel 等

## 本地预览

用任意静态服务器打开即可，例如：

```bash
# Python
python -m http.server 8000

# 或 VS Code Live Server 等
```

浏览器访问 `http://localhost:8000`

## 部署到 GitHub Pages（推荐）

1. 在你的 GitHub 账号 **hiolh9** 新建仓库，例如：`guoyuan-hui`（可勾选 Public）
2. 把本文件夹全部文件上传/推送到仓库根目录
3. 仓库 Settings → Pages → Source 选择 `main` 分支 / root
4. 等待几分钟后访问：`https://hiolh9.github.io/guoyuan-hui/`

### 用命令行推送示例

```bash
cd guoyuan-hui
git init
git add .
git commit -m "Initial: 果园汇静态网站"
git branch -M main
git remote add origin https://github.com/hiolh9/guoyuan-hui.git
git push -u origin main
```

然后到仓库 Settings → Pages 开启 GitHub Pages。

## 文件结构

```
guoyuan-hui/
├── index.html                 # 主页
├── orchard-strawberry.html    # 金马仑草莓园
├── orchard-durian.html        # 彭亨猫山王榴莲园
├── orchard-mango.html         # 霹雳芒果园
├── orchard-grape.html         # 金马仑葡萄园
├── orchard-orange.html        # 柔佛柑橘园
├── orchard-jackfruit.html     # 雪兰莪菠萝蜜园
└── README.md
```

## 后续可扩展

- 增加更多果园页面
- 接入真实支付（Stripe / 本地网银）替代 RM5 手工确认
- 添加多语言（中/英/马来）
- 用 Astro / Next.js 重构以支持 CMS

---

© 2026 果园汇 · WhatsApp: 016-722 9681
