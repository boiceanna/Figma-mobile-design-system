# 组件库缓存文件 — Credmex App

> **最后更新时间**：2026-03-27
> **Figma 文件链接**：https://www.figma.com/design/DPzT5yWfQusyPzHP439R8R/Credmex-App
> **Figma 文件 Key**：`DPzT5yWfQusyPzHP439R8R`
> **组件库页面**：`00 Style / Component / Material`（pageId: `449:3599`）
> **组件集总数**：48 个 COMPONENT_SET

---

## 一、组件清单（Components）

> 使用 `importComponentSetByKeyAsync(key)` 导入，通过 variant 名称匹配正确状态。

### 按钮（button）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `button/primary` | `27b67adb3b4ff0745018a1bcee952ff53380d6ad` | 12 | background: dark/light · marketing: yes/no · state: clickable/onclick/disable |
| `button/secondary` | `c2220094691d3a5952a3acce47f955a996d147a9` | 12 | type: white/black · icon: yes/no · state: clickable/onclick/disable |
| `button/double` | `dbb8e181781290e43844cc9f94b0f88267fa53a1` | 6 | type: different/same · state: clickable/onclick/disable |
| `button/mini` | `4f5821cd1a68d0b6a2dc831cddb1a5a47c5cf5eb` | 15 | color: purple/pink/black/green/white · state: clickable/onclick/disable |

**按钮颜色说明：**
- `button/primary` dark背景 → 品牌绿色 `#C5FB00` 按钮
- `button/primary` light背景 → 品牌紫色 `#5338FF` 按钮
- `button/secondary` white → 白色描边按钮
- `button/secondary` black → 黑色填充按钮
- `button/mini` 小胶囊按钮，多色可选

---

### 导航栏 & 系统栏（bar）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `bar/navigation` | `c86b19613ef2b373e850eaa92c09f1c1bd123884` | 6 | type: dark/light · icon: yes/no · text: yes/no |
| `bar/system/statusbar` | `760fe13932d093ed015b91765aa391e56e33504e` | 2 | background: dark/light |
| `bar/system/navigation` | `ea27b23331b8394379dc30afbbad4df4b9533350` | 2 | Property 3: light/dark |
| `bar/tab/01` | `309348628dd3c6bfa68ffaa845ad1eb986e02f81` | 2 | state: left/right（两段式 Tab） |
| `bar/tab/02` | `14678d4a05bd6a9a40bad4e464b8aaf884cd5de6` | 3 | state: left/middle/right（三段式 Tab） |
| `bar/tab/home` | `d51ce398222c5d514401cfd9abc7f909684f1390` | 2 | selected: left/right（首页 Tab） |
| `bar/title` | `aaf80a618186d87f41d19edb15aa96a6a1468558` | 2 | state: 01/02 |
| `bar/other` | `4a132bae1962acdfd8b2ad4a43d6ea325c3ab6ad` | 3 | state: logo/notification/warning |
| `inputbox/progressbar` | `29d831f8ad1b8efe106e5ec7eaab0ac3ccc7d414` | 5 | state: 01~05（进度条） |

---

### 输入框（input box）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `inputbox/code` | `f08777494ada02e0c0e0c31f625da0cdc34880d1` | 4 | state: resend/entering/sending/autocompletar |
| `inputbox/phonenumber` | `92fda9db7b824571b76712870ec6bec2659de8c4` | 2 | state: default/entering |
| `inputbox/password` | `f4f6fc9e4933d1319b8dbb4b5b672e55e9761400` | 3 | state: default/hide/exposed |
| `inputbox/graphiccode` | `9d88ced3c190fe947104496567e4a434e9b3ff50` | 2 | state: default/entering（图形验证码） |
| `inputbox/authentication` | `ab4b55f2df95f7bf1d370b9f97635df9fbce46c2` | 10 | type: over/expand · state: error/normal/email/optional |

---

### 列表（list）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `list/cell` | `ec71b2b07c0e42948f3660428548761e143355af` | 5 | state: 01~05 |
| `list/authority` | `fb6458b7c6c79879b71c92e5834291eb6c696ee0` | 2 | state: yes/no（权限列表行） |

---

### 卡片（card）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `card/coupon/page` | `8746b6d5f6b3521db675f601b003af7320957c83` | 5 | state: onclicktop/onclickbelow/reasonexpansion/notavailable/... |
| `card/bank` | `9e6c87bffb071fd91dab6131834ed79e2ecc3e87` | 3 | state: available/selected/notavailable |
| `card/coupon/popup` | `49774c9b9caa9fc1dcac7f607b41b08dc1bfb66f` | 3 | state: notselected/selected/notavaliable |
| `card/repayment/normal` | `ad0b048953ec20d78875835a43c956e80a861dd7` | 8 | select: yes/no · partialpayment: yes/no · quickexpiration: yes/no |
| `card/repayment/overdue` | `63ba34a48440eed51ff8627a8b44db1bfb1fdd2f` | 4 | select: yes/no · partialpayment: yes/no |
| `card/home/dark` | `f9ce370ed0cd6863fdb3f4b5ffe015017cfd1668` | 4 | button: yes/no · activity: yes/no |
| `card/home/light` | `d5521655775af77ea85e75bcf3fafcffabf62521` | 2 | activity: yes/no |

---

### 首页模块（home）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `home/avtivity` | `41dee609928784ef3523bb6fc8b8f4009f030620` | 2 | state: light/dark |
| `home/state/dark` | `d2df7db0f05c252780208d05a1feae8520c941fc` | 4 | type: loan/payment/toexamine(countdown/text) |
| `home/money` | `6521855a066b34b74c7e170fe971d92c18dd1395` | 2 | state: dark/light |
| `home/function` | `5d16fddf41a018ad9aa8bb1d0d42c7ac729ad228` | 2 | state: dark/light |

---

### 其他组件（other）

| 组件名 | key | variantCount | 主要属性 |
|--------|-----|-------------|---------|
| `other/tag/snag` | `241bd68dbc1444b1d2c28c77361e7c83d8e34098` | 3 | text: yes/no · icon: yes/no |
| `other/tag/round` | `f7a1e29aae188b32b31b33c35fde51b96597ac14` | 3 | text: yes/no · icon: yes/no（圆角标签） |
| `other/searchbar` | `697b7f784014c903dcddca48ffc4c1973dd649fe` | 3 | state: normal/intup/entering |
| `other/popupdrawer` | `7d7f9c2e14a5395eb01d4fd0ab6fc3af62fc7956` | 2 | state: 01/02 |
| `other/functionbuttons` | `3c9015cc35714c7ddd83a5d1f4aae442cfed46ff` | 3 | state: loan/repayment/loannotavaliable |
| `material/coupon` | `cd4e2979c401d896f3d70b5f3b292b5b47f23a5e` | 3 | state: black/pink/purple |

---

### 素材 & 插图（material / illustration）

| 组件名 | key | variantCount | 说明 |
|--------|-----|-------------|------|
| `material/logo/repaymentmethod` | `da82582966e165f72cf9ee915509cd0c167aa665` | 2 | 还款方式 Logo（SPEI） |
| `material/logo/offlinerepayment` | `81273bbde75d96404fddaf0797a810ab32addd6c` | 3 | 线下还款 Logo（paycash/paynet/oxxo） |
| `material/logo/app` | `a12282edfaed2c1f580450914d9dd5705b746738` | 6 | App Logo（group/double/renovacion等） |
| `illustration/borrowingstatus` | `781822aee92f4c4b02a10f652d0bf65a4b1d4770` | 3 | 借款状态插图（审核中/拒绝/还款） |
| `illustration/idcard/scan` | `695bb46558b43b7c0cf90d96285b1b364a4d2dd4` | 2 | 身份证扫描插图（front/back） |
| `illustration/pagestatus` | `e3e7de39fe4c49d44c0a18fc9b1db5a10b62e4c3` | 2 | 页面状态插图（break/empty） |
| `illustration/popup` | `958e2672d0d1532a27f39067d6bf50ef06881cf0` | 5 | 弹窗插图（diamond/attention/esteem/disassembly/...） |
| `illustration/secondarypage` | `0427c1b6a9b12edd51ba5407eeae027fa594617e` | 6 | 二级页插图（支付审核中/成功/失败/拒绝等） |
| `illustration/other` | `5a96ef815c272ef452b13a790a5855d5b1fb0c08` | 5 | 其他插图（aboutus/identity/repaymentmap/feedback/...） |
| `illustration/placeholder` | `2db76d92a4edadf37af1afa220e397ae3dd52550` | 2 | 占位插图（dark/light） |

---

## 二、颜色规范（Colors）

> 此文件无本地颜色变量，颜色通过组件扫描反推。使用时直接按 hex 硬编码（无变量可绑定）。

### 品牌色 & 主色调

| 色名 | Hex | RGB | 用途 |
|------|-----|-----|------|
| 品牌紫（Primary） | `#5338FF` | 83/56/255 | 浅色背景下的主按钮、链接、高亮 |
| 品牌紫（Light） | `#7E6AFF` | 126/106/255 | 紫色按钮 hover 态 |
| 品牌紫（Lighter） | `#A99BFF` | 169/155/255 | 紫色浅色填充 |
| 品牌绿（Accent） | `#C5FB00` | 197/251/0 | 深色背景下的主按钮、强调色 |
| 品牌绿（Light） | `#DCFD66` | 220/253/102 | 绿色按钮 onclick 态 |
| 品牌绿（Dark） | `#94BC00` | 148/188/0 | 绿色按钮阴影/深色 |
| 品牌粉（Pink） | `#FF2E78` | 255/46/120 | 粉色 mini 按钮、特殊强调 |
| 品牌粉（Light） | `#FF629A` | 255/98/154 | 粉色 onclick 态 |

### 中性色 & 文字色

| 色名 | Hex | RGB | 用途 |
|------|-----|-----|------|
| 深黑 | `#1B1B23` | 27/27/35 | 黑色按钮背景 |
| 深灰（Text Primary Dark） | `#3B3B4A` | 59/59/74 | 深色背景下主文字 |
| 灰 1（Text Primary Light） | `#5C5C6A` | 92/92/106 | 浅色背景次要文字 |
| 灰 2 | `#7E7E8A` | 126/126/138 | 辅助说明文字 |
| 灰 3 | `#9F9FAA` | 159/159/170 | Placeholder / 禁用文字 |
| 灰 4（Border） | `#C0C0CA` | 192/192/202 | 边框、禁用状态 |
| 灰 5 | `#D9D9D9` | 217/217/217 | 轻边框、分割线 |
| 灰 6（Surface） | `#E6E6EE` | 230/230/238 | 卡片背景、浅面 |

### 背景色

| 色名 | Hex | RGB | 用途 |
|------|-----|-----|------|
| 纯白 | `#FFFFFF` | 255/255/255 | 浅色页面背景、白色按钮 |
| 浅紫白（BG Light） | `#F3F3FB` | 243/243/251 | 浅色页面背景、白色按钮 onclick |

---

## 三、文字样式（Text Styles）

> 字体家族：**Lexend**（全系列均使用 Lexend）
> 导入方式：`figma.importStyleByKeyAsync(key)` → `node.textStyleId = style.id`

| 样式名 | key | 字号 | 字重 | 行高 | 用途 |
|--------|-----|------|------|------|------|
| `Headline/H1` | `75e24e91f6a5a23767884ff7a26eefa7ef2f38c8` | 40 | Bold | 145% | 页面主标题 |
| `Headline/H2` | `5b2c2e0dad09464e4573f5895b9aa0c2f6c3f314` | 32 | Bold | 145% | 大标题 |
| `Headline/H3` | `c68dd8fd598a2c435978b34f400f4d6f3a64c5a9` | 28 | Bold | 145% | 区块标题 |
| `Headline/H4` | `3a7404670ae5edf854d6ba3b8befb6958222b117` | 24 | Bold | 145% | 子标题 |
| `Headline/H5` | `7186f17b39d822140848ffe3abac262f9b63cd44` | 20 | Bold | 145% | 小标题 |
| `Headline/H6` | `0666f1ea3eec5c126651450b65c5a09c238f4d1c` | 20 | Regular | 145% | 小标题（细） |
| `Headline/H7` | `96a15662c7a3808d9ecf3eb9dbd218d1fa12c69d` | 18 | Bold | 145% | 强调文字 |
| `Body/B1` | `36e8071ffd7cc54182c7f758362f5c0d19f182b8` | 18 | Regular | 165% | 正文大号 |
| `Body/B2` | `e9f935b6800f47d1e52435edacf9d03aa2f27276` | 16 | Bold | 165% | 正文粗体 |
| `Body/B3` | `e3957c48d46a63cb1e110bd74f3c59bf14ede719` | 16 | Regular | 165% | 正文标准 |
| `Body/B4` | `e7eeaa0d7ef6dc3ec6590e1adc7e2a5841b080cc` | 14 | Bold | 145% | 小正文粗体 |
| `Body/B5` | `5be06c9968125d68db08c2c6cfce31f6a7b05a91` | 14 | Regular | 165% | 小正文 |
| `Caption/C1` | `e435241c62ceddd22b4df38972453652b24e160f` | 12 | Bold | 145% | 标注粗体 |
| `Caption/C2` | `cb985a6fb1c2226180e254b3bf04089961c22919` | 12 | Regular | 145% | 标注 |
| `Caption/C3` | `20c1f57e9a1e9fd5e14fc922886052e96d837e53` | 10 | Bold | 145% | 极小标注粗体 |
| `Caption/C4` | `0869d15c6e7e536a9fb88757a82c6810aea0e160` | 10 | Regular | 145% | 极小标注 |

---

## 四、效果样式（Effect Styles）

> 导入方式：`figma.importStyleByKeyAsync(key)` → `node.effectStyleId = style.id`

| 样式名 | key | 类型 | 参数 |
|--------|-----|------|------|
| `shadow/01` | `bebc4ab2ca3360a186badfee111ad878f972dc4a` | DROP_SHADOW | offset: (0,2) · blur: 8 · color: rgba(0,0,0,0.5) |

---

## 五、设计规范说明

### 字体规范
- **主字体**：`Lexend`（Bold / Regular 两种字重为主）
- 使用前必须加载：`await figma.loadFontAsync({ family: "Lexend", style: "Bold" })`
- 同时加载：`await figma.loadFontAsync({ family: "Lexend", style: "Regular" })`

### 颜色规范
- **无本地颜色变量**：直接使用 hex 颜色值（见第二节）
- 深色背景（Dark BG）：背景色 `#1B1B23` / `#3B3B4A`，主按钮绿色 `#C5FB00`
- 浅色背景（Light BG）：背景色 `#FFFFFF` / `#F3F3FB`，主按钮紫色 `#5338FF`
- 品牌双色主题：**绿色（#C5FB00）** + **紫色（#5338FF）**

### 组件命名规律
- 格式：`分类/组件名` 或 `分类/子分类/组件名`
- Variant 格式：`属性名=属性值, 属性名=属性值`（逗号分隔，顺序固定）
- 页面：所有可复用组件均在 `00 Style / Component / Material` 页面

### 移动端规格
- 设计基准：390px 宽（iPhone 14）
- StatusBar 高度：54px（dark）
- 底部 Navigation 高度：参考 `bar/system/navigation` 组件

---

## 六、使用速查（Quick Reference）

```js
// ======================================================
// Credmex App 组件库快速导入片段
// ======================================================

// 预加载字体（必须在操作文字前执行）
await figma.loadFontAsync({ family: "Lexend", style: "Bold" });
await figma.loadFontAsync({ family: "Lexend", style: "Regular" });

// ── 按钮 ──────────────────────────────────────────────
// 主按钮（浅色背景 + 普通）
const primarySet = await figma.importComponentSetByKeyAsync("27b67adb3b4ff0745018a1bcee952ff53380d6ad");
const primaryBtn = primarySet.children.find(c => c.name === "background=light, marketing=no, state=clickable") || primarySet.defaultVariant;

// 次级按钮（黑色/无图标）
const secondarySet = await figma.importComponentSetByKeyAsync("c2220094691d3a5952a3acce47f955a996d147a9");
const blackBtn = secondarySet.children.find(c => c.name === "type=black, icon=no, state=clickable") || secondarySet.defaultVariant;

// Mini 按钮（紫色）
const miniSet = await figma.importComponentSetByKeyAsync("4f5821cd1a68d0b6a2dc831cddb1a5a47c5cf5eb");
const purpleBtn = miniSet.children.find(c => c.name === "color=purple, state=clickable") || miniSet.defaultVariant;

// ── 导航栏 ─────────────────────────────────────────────
// 顶部导航栏（深色/无图标/无右文字）
const navSet = await figma.importComponentSetByKeyAsync("c86b19613ef2b373e850eaa92c09f1c1bd123884");
const navBar = navSet.children.find(c => c.name === "type=dark,icon=no,text=no") || navSet.defaultVariant;

// 状态栏（深色）
const statusbarSet = await figma.importComponentSetByKeyAsync("760fe13932d093ed015b91765aa391e56e33504e");
const statusBar = statusbarSet.children.find(c => c.name === "background=dark") || statusbarSet.defaultVariant;

// ── 输入框 ─────────────────────────────────────────────
// 手机号输入框
const phoneSet = await figma.importComponentSetByKeyAsync("92fda9db7b824571b76712870ec6bec2659de8c4");
const phoneInput = phoneSet.children.find(c => c.name === "state=default") || phoneSet.defaultVariant;

// 密码输入框
const pwdSet = await figma.importComponentSetByKeyAsync("f4f6fc9e4933d1319b8dbb4b5b672e55e9761400");
const pwdInput = pwdSet.children.find(c => c.name === "state=default") || pwdSet.defaultVariant;

// ── 文字样式 ───────────────────────────────────────────
const h4Style = await figma.importStyleByKeyAsync("3a7404670ae5edf854d6ba3b8befb6958222b117"); // H4 24px Bold
const b3Style = await figma.importStyleByKeyAsync("e3957c48d46a63cb1e110bd74f3c59bf14ede719"); // B3 16px Regular
const c2Style = await figma.importStyleByKeyAsync("cb985a6fb1c2226180e254b3bf04089961c22919"); // C2 12px Regular

// ── 阴影样式 ───────────────────────────────────────────
const shadowStyle = await figma.importStyleByKeyAsync("bebc4ab2ca3360a186badfee111ad878f972dc4a");

// ── 颜色常量（无变量，直接使用）──────────────────────────
const COLORS = {
  primaryPurple:  { r: 83/255,  g: 56/255,  b: 255/255 }, // #5338FF
  accentGreen:    { r: 197/255, g: 251/255, b: 0       }, // #C5FB00
  accentPink:     { r: 255/255, g: 46/255,  b: 120/255 }, // #FF2E78
  bgDark:         { r: 27/255,  g: 27/255,  b: 35/255  }, // #1B1B23
  bgLight:        { r: 243/255, g: 243/255, b: 251/255 }, // #F3F3FB
  white:          { r: 1,       g: 1,       b: 1       }, // #FFFFFF
  textPrimary:    { r: 59/255,  g: 59/255,  b: 74/255  }, // #3B3B4A
  textSecondary:  { r: 126/255, g: 126/255, b: 138/255 }, // #7E7E8A
  border:         { r: 192/255, g: 192/255, b: 202/255 }, // #C0C0CA
};
```
