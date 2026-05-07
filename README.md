# cursor-skill-figma-mobile-design-system

> A Cursor Agent Skill that reads your Figma component library and generates mobile app designs strictly following your own design system — no hardcoded hex colors, no manual frame drawing.

[English](#english) | [中文](#中文)

---

## English

### What This Skill Does

This skill enables Cursor AI to:

1. **Read your Figma component library** — scan all components, variables (colors, spacing, radii), text styles, and effect styles from a Figma file, then cache them locally in `component-library.md`
2. **Generate mobile designs by your rules** — when creating screens, always import real component instances from your library (buttons, inputs, navigation bars, cards, etc.) instead of drawing primitives; always bind design tokens instead of hardcoding values

### Skill Structure

```
skills/
└── figma-mobile-design-system/
    ├── SKILL.md              ← Main skill instructions
    └── component-library.md  ← Component library cache (auto-filled by Phase A)
```

### Prerequisites

- [Cursor](https://cursor.sh) with Agent mode enabled
- [Figma MCP server](https://github.com/figma/figma-mcp) connected in Cursor
- A Figma file with a published component library

### Installation

**Option 1 — Clone into your personal Cursor skills folder:**

```bash
git clone https://github.com/YOUR_USERNAME/cursor-skill-figma-mobile-design-system.git /tmp/skill-install
cp -r /tmp/skill-install/skills/figma-mobile-design-system ~/.cursor/skills/
```

**Option 2 — Clone into your project:**

```bash
cd your-project
git clone https://github.com/YOUR_USERNAME/cursor-skill-figma-mobile-design-system.git /tmp/skill-install
cp -r /tmp/skill-install/skills/figma-mobile-design-system .cursor/skills/
```

**Option 3 — Via Cursor Skill Installer** (if you have the skill-installer skill):

> "Install skill from GitHub: YOUR_USERNAME/cursor-skill-figma-mobile-design-system"

### Usage

#### Step 1: Read your Figma component library (run once)

In Cursor chat, say:

> "读取 Figma 组件库，链接：https://www.figma.com/design/YOUR_FILE_KEY/..."

The skill will scan all pages, extract components + variables + styles, and fill in `component-library.md`.

#### Step 2: Generate screens using your design system

> "按组件库规范，创建一个移动端登录页"
> "生成 App 首页设计稿，使用自有组件库"
> "按组件库规范生图：商品列表页"

The skill automatically:
- Imports real component instances via `key` (no manual drawing)
- Binds color/spacing/radius variables (no hex hardcoding)
- Follows mobile canvas specs (390×844px for iPhone 14)
- Builds section-by-section with screenshot validation

#### Step 3: Update the cache when your Figma library changes

> "更新组件库缓存"

---

## 中文

### 功能说明

本 skill 让 Cursor AI 能够：

1. **读取 Figma 组件库** — 扫描 Figma 文件中的所有组件、变量（颜色/间距/圆角）、文字样式、效果样式，缓存到 `component-library.md`
2. **按规范生成移动端设计稿** — 创建页面时，始终从组件库导入真实组件实例（按钮、输入框、导航栏、卡片等），始终绑定设计 Token，不硬编码颜色或间距

### 前置要求

- [Cursor](https://cursor.sh) 并开启 Agent 模式
- 已在 Cursor 中连接 [Figma MCP server](https://github.com/figma/figma-mcp)
- 一个包含已发布组件库的 Figma 文件

### 安装方式

**方式一 — 安装到个人 skill 目录（全局可用）：**

```bash
git clone https://github.com/YOUR_USERNAME/cursor-skill-figma-mobile-design-system.git /tmp/skill-install
cp -r /tmp/skill-install/skills/figma-mobile-design-system ~/.cursor/skills/
```

**方式二 — 安装到项目目录（仅当前项目）：**

```bash
cd 你的项目目录
git clone https://github.com/YOUR_USERNAME/cursor-skill-figma-mobile-design-system.git /tmp/skill-install
cp -r /tmp/skill-install/skills/figma-mobile-design-system .cursor/skills/
```

### 使用步骤

#### 第一步：读取 Figma 组件库（只需执行一次）

在 Cursor 对话框中输入：

> "读取 Figma 组件库，链接：https://www.figma.com/design/你的文件KEY/..."

Skill 会自动执行 Phase A，扫描所有组件、变量、样式，并写入 `component-library.md`。

#### 第二步：按组件库规范生成设计稿

> "按组件库规范，创建一个移动端登录页"
> "生成 App 首页设计稿"
> "使用自有组件库，设计一个商品列表页"

Skill 自动保证：
- 通过 `key` 导入真实组件实例（不手工绘制）
- 绑定颜色/间距变量（不硬编码 hex）
- 移动端画板规范（iPhone 14 默认 390×844px）
- 逐段构建 + 截图验证

#### 第三步：组件库更新后刷新缓存

> "更新组件库缓存"

---

## Configuration

After installation, open `skills/figma-mobile-design-system/SKILL.md` and replace the placeholder URL:

```
FIGMA_COMPONENT_LIBRARY_URL=https://www.figma.com/design/YOUR_FILE_KEY/YOUR_FILE_NAME
```

---

## How It Works

```
User: "读取 Figma 组件库, 链接: figma.com/design/xxx"
         │
         ▼
    Phase A: Discovery
    ┌─────────────────────────────────────────┐
    │ A1. Scan all pages → find COMPONENT_SET │
    │ A2. Extract variants & componentProps   │
    │ A3. Extract variables (color/spacing)   │
    │ A4. Extract text & effect styles        │
    │ A5. Write → component-library.md        │
    └─────────────────────────────────────────┘
         │
         ▼
User: "按组件库规范，创建登录页"
         │
         ▼
    Phase B: Design Generation
    ┌─────────────────────────────────────────┐
    │ 1. Read component-library.md cache      │
    │ 2. Create mobile wrapper (390×844)      │
    │ 3. Import components by key             │
    │ 4. Bind design token variables          │
    │ 5. Build section-by-section             │
    │ 6. Validate with screenshot             │
    └─────────────────────────────────────────┘
```

---

## Companion Skills

This skill works best alongside:

| Skill | Role |
|-------|------|
| `figma-use` | **Required** — Figma Plugin API rules, must load before every `use_figma` call |
| `figma-generate-design` | **Required** — Section-by-section screen building workflow |

---

## License

MIT
