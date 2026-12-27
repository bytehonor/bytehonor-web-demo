# bytehonor-web-demo

Bytehonor 前端共享能力演示站（Vue 3 + Vite + Tailwind CSS 4），用于集中展示：

- `@bytehonor/web-ui`：34 个基础组件 + 23 个资产展示/选择组件
- 方向色主题切换（红涨绿跌 / 绿涨红跌）
- `@bytehonor/web-core`：时间格式化、Cookie、签名工具与请求工厂用法

本仓库是私有演示应用，不发布到 npm 私服，版本号 `0.1.0`。依赖的 `@bytehonor/web-ui`、`@bytehonor/web-core` 通过私服安装，仓库本身仅作为消费方，用来验证发布产物是否可用。

## 环境要求

- Node.js 20.19+ / 22.12+
- 已配置好 Nexus npm hosted 仓库（`@bytehonor` scope）

## 本地开发

```bash
cp .npmrc.example .npmrc    # 替换为真实 Nexus 地址
npm install
npm run dev
npm run typecheck
npm run build
```

> Nexus 尚未配置前：可用 `npm pack` 打出 `web-ui` / `web-core` 的 tarball，临时将 `package.json` 中的依赖指向本地 tarball 做本地验证，验证后恢复为 `^0.1.0`。等私服就绪后再执行 `npm install` 生成并提交 `package-lock.json`。

## 目录结构

```
src/
  App.vue             # 顶部栏、侧边导航、主题切换与各区块编排
  main.ts
  style.css
  components/
    DemoBlock.vue     # 示例区块外壳（标题、描述、示例代码）
  sections/
    ButtonSection.vue
    FormSection.vue
    LayoutSection.vue
    LoaderSection.vue
    SheetSection.vue
    AssetSection.vue
    CoreSection.vue
```

## 主题说明

- 默认方向色为红涨绿跌，与 gauss 一致
- 在根节点加上 `.bh-theme-green-up` 可切换为绿涨红跌（planck 语义）
- 库内通过 `--bh-up-*`、`--bh-down-*` CSS 变量控制方向色，也可在应用侧覆写变量做产品定制
