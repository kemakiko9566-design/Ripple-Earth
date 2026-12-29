# Ripple Earth · Web application

交互式数字地球叙事应用。项目定位、研究材料与设计系统见[仓库首页](../README.md)。

本目录包含 Next.js / React / TypeScript 应用，使用 Three.js、React Three Fiber、GSAP 和 Tailwind CSS。

## 本地开发

需要支持 Next.js 16 的 Node.js 版本（20.9+）。在当前目录运行：

```bash
npm ci
npm run dev
```

使用终端输出的本地地址预览。构建：`npm run build`；生产服务：`npm start`（构建后）；代码检查：`npm run lint`。

- [src/app/](src/app/)：页面与路由。
- [技术架构](../docs/ARCHITECTURE.md)
- [设计系统](../docs/DESIGN_SYSTEM.md)

此说明与当前 package.json 脚本对应；本次文档更新未重新运行构建或测试。
