# MEXORA — AI-Native Financial Growth OS

MEXORA 是一个 AI 原生金融客户增长操作系统的高保真官网前端。页面以“自然语言目标 → 可审批、可执行、可监测、可回滚的增长计划”为主线，包含完整响应式设计、产品能力、交互演示、行业方案、技术架构与自治治理。

> MEXORA 是当前演示版本使用的暂定品牌名。

## 公开地址

- 源码仓库：https://github.com/michael0106/nexora-growth-os
- 在线网站：https://michael0106.github.io/nexora-growth-os/
- 发布方式：GitHub Pages，发布源为 `main` 分支根目录 `/`，已启用 HTTPS。

## 本地预览

直接用浏览器打开 `index.html`，或在项目目录启动本地静态服务器：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 技术说明

- 单文件 HTML，CSS 与 JavaScript 均内联，无构建步骤。
- 原生 JavaScript，无 React、Vue 或其他运行时依赖。
- 支持桌面端与移动端、键盘操作、减少动态效果偏好。
- 包含目标编译、能力筛选、客户状态图谱、行业切换、架构切换、自治等级与 FAQ 交互。
- 字体使用可访问的在线字体服务，加载失败时自动使用系统字体。

## 上线前必须配置

1. 将暂定品牌名、版权信息和 SEO 文案替换为真实品牌内容。
2. 将预约演示表单接入企业 CRM 或安全的表单 API。当前表单只在浏览器本地生成摘要，不发送或存储数据。
3. 根据真实技术验证更新第三方集成说明，不将目标兼容生态写成既有商业合作。
4. 配置正式域名、Canonical URL、Open Graph 分享图、隐私政策、服务条款及必要的 Cookie/分析工具同意机制。
5. 在真实部署环境复核安全响应头、缓存策略、访问统计和表单反滥用策略。

## GitHub Pages 更新

开启 GitHub Pages 后，更新默认分支即可发布新版本：

```bash
git add index.html README.md
git commit -m "Update website"
git push
```

GitHub Pages 通常会在数十秒到数分钟内完成更新。

## 许可证

当前仓库未附加开源许可证。源码公开可见不等于授予复制、修改或再分发权限；如需开放协作，请根据项目意图选择并添加合适的许可证。
