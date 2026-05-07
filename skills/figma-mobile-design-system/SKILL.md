---
name: figma-mobile-design-system
description: 读取 Figma 组件库文件，提取并缓存移动端设计系统的组件、变量和样式规范；生成设计稿时自动按照自有组件库规范使用对应组件实例。触发场景："读取 Figma 组件库"、"更新组件库缓存"、"按组件库规范生图"、"创建移动端页面"、"生成 App 设计稿"、"使用自有组件库"、"figma 移动端设计"。与 figma-use 和 figma-generate-design skill 配合使用。
---

# Figma 移动端组件库设计 Skill

本 skill 包含两个阶段：
1. **Phase A — 读取组件库**：从 Figma 文件中提取组件、变量、样式，写入 [component-library.md](component-library.md)
2. **Phase B — 按规范生图**：生成设计稿时优先从缓存的组件库中查找并使用组件实例，禁止硬编码颜色和间距

**必须同时加载**：`figma-use` skill（所有 `use_figma` 调用的前置依赖）和 `figma-generate-design` skill（生图工作流）。

---

## Figma 组件库文件配置

> **填写你的 Figma 组件库文件链接（替换下方占位符）：**

```
FIGMA_COMPONENT_LIBRARY_URL=https://www.figma.com/design/YOUR_FILE_KEY/YOUR_FILE_NAME
```

从 URL 提取：
- `fileKey`：URL 中 `/design/` 后的字符串片段
- `nodeId`：`?node-id=` 参数值（有时可省略，从根节点扫描）

---

## Phase A：读取并缓存组件库

当用户说"读取 Figma 组件库"、"更新组件库缓存"或提供了 Figma 文件链接时，执行此 Phase。

### Step A1：扫描所有页面和组件集

```js
// 列出所有页面和顶层节点
const pages = figma.root.children.map(p => ({
  name: p.name,
  id: p.id,
  childCount: p.children.length
}));
return pages;
```

然后遍历每个页面，找出所有 COMPONENT 和 COMPONENT_SET：

```js
const allComponents = [];
for (const page of figma.root.children) {
  await figma.setCurrentPageAsync(page);
  page.findAll(n => {
    if (n.type === 'COMPONENT_SET' || n.type === 'COMPONENT') {
      allComponents.push({
        page: page.name,
        name: n.name,
        type: n.type,
        id: n.id,
        key: n.key,
        description: n.description || ''
      });
    }
    return false;
  });
}
return allComponents;
```

### Step A2：提取组件属性（variants 和 props）

对每个关键组件，读取其属性定义：

```js
const componentId = "TARGET_COMPONENT_SET_ID";
const node = await figma.getNodeByIdAsync(componentId);
if (!node) return { error: "node not found" };

const result = {
  name: node.name,
  key: node.key,
  type: node.type,
  variants: [],
  componentPropertyDefinitions: {}
};

if (node.type === 'COMPONENT_SET') {
  result.componentPropertyDefinitions = node.componentPropertyDefinitions;
  result.variants = node.children.map(c => ({
    name: c.name,
    id: c.id,
    key: c.key
  }));
}
return result;
```

### Step A3：提取变量（颜色、间距、圆角）

使用 `search_design_system` 批量搜索：
- 颜色类：`"primary"`, `"secondary"`, `"background"`, `"text"`, `"border"`, `"error"`, `"success"`
- 间距类：`"spacing"`, `"padding"`, `"margin"`, `"gap"`
- 圆角类：`"radius"`, `"corner"`
- 字体类：`"font"`, `"typography"`, `"heading"`, `"body"`, `"caption"`

同时检查本地变量：

```js
const collections = await figma.variables.getLocalVariableCollectionsAsync();
const varResults = [];
for (const col of collections) {
  for (const varId of col.variableIds) {
    const v = await figma.variables.getVariableByIdAsync(varId);
    if (v) {
      varResults.push({
        collection: col.name,
        name: v.name,
        id: v.id,
        key: v.key,
        type: v.resolvedType,
        remote: v.remote
      });
    }
  }
}
return varResults;
```

### Step A4：提取文字样式和效果样式

```js
const textStyles = figma.getLocalTextStyles().map(s => ({
  name: s.name, id: s.id, key: s.key,
  fontSize: s.fontSize, fontFamily: s.fontName?.family,
  fontWeight: s.fontName?.style, lineHeight: s.lineHeight
}));
const effectStyles = figma.getLocalEffectStyles().map(s => ({
  name: s.name, id: s.id, key: s.key
}));
return { textStyles, effectStyles };
```

### Step A5：写入缓存文件

将上述步骤收集的所有数据，按照 [component-library.md](component-library.md) 中的模板格式，填写组件库缓存文件。

---

## Phase B：按组件库规范生成移动端设计稿

加载 `figma-use` 和 `figma-generate-design` skill 后，遵循以下移动端专属规则。

### 移动端画板规范

| 设备 | 宽度 | 状态栏高度 | 底部安全区 |
|------|------|-----------|-----------|
| iPhone 14/15 | 390px | 54px | 34px |
| iPhone SE | 375px | 20px | 0px |
| Android 标准 | 360px | 24px | 0px |

默认使用 **390 × 844px**（iPhone 14 标准尺寸）。

### 组件优先级规则（严格遵守）

1. **优先查找缓存**：打开 [component-library.md](component-library.md)，找到匹配的组件 key
2. **通过 key 导入**：使用 `importComponentSetByKeyAsync` 或 `importComponentByKeyAsync`
3. **选择正确 variant**：通过属性名匹配，不要猜测 variant 索引
4. **禁止手工绘制**：已有组件库中的 UI 元素（按钮、输入框、导航栏、卡片等）**禁止**手工创建 Frame 代替

```js
// 正确：从组件库导入按钮
const buttonSet = await figma.importComponentSetByKeyAsync("BUTTON_KEY_FROM_CACHE");
const primaryBtn = buttonSet.children.find(c =>
  c.name.toLowerCase().includes("primary") && c.name.toLowerCase().includes("default")
) || buttonSet.defaultVariant;
const btnInstance = primaryBtn.createInstance();
```

### 颜色/间距规范（严格遵守）

- **禁止硬编码** hex 颜色（如 `#FF6B35`）
- 必须先查 [component-library.md](component-library.md) 中的变量表
- 通过 `importVariableByKeyAsync(key)` 导入，再用 `setBoundVariable` / `setBoundVariableForPaint` 绑定
- 实在找不到对应变量时才允许使用 hex，但必须在注释中标注原因

### 移动端布局最佳实践

- 页面 wrapper：`layoutMode: "VERTICAL"`, `resize(390, 100)`, `layoutSizingVertical: "HUG"`
- 列表间距：使用 `gap` 变量绑定，避免硬编码
- 触控目标：最小高度 44px（按钮、列表行等可交互元素）
- 全宽组件：`layoutSizingHorizontal: "FILL"` 必须在 `parent.appendChild(child)` 之后设置

### 逐段构建工作流

遵循 `figma-generate-design` skill 的分段构建原则：

1. 先理解页面结构，列出所有 Section
2. 创建 wrapper frame（单独一次 `use_figma` 调用）
3. 每个 Section 单独一次 `use_figma` 调用构建
4. 每段完成后调用 `get_screenshot` 验证视觉效果
5. 全部完成后整页截图做最终校验

---

## 参考文档

- [component-library.md](component-library.md) — 组件库缓存（含 key、属性、变量）
- [figma-use skill](../figma-use/SKILL.md) — Plugin API 规则（**每次调用 use_figma 前必读**）
- [figma-generate-design skill](../figma-generate-design/SKILL.md) — 分段生图工作流
