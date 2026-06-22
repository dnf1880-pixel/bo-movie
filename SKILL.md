---
name: "bo-movie"
description: "为影迷和内容创作者生成暗调书卷气风格的每日经典电影推荐卡片。生成单文件 HTML（海报 base64 内嵌）+ 纯文字版两件套，支持主题色跟着电影走、衬线角引号、5 项胶囊条等定型视觉规范。触发词：「推荐电影」「经典电影卡片」「每日电影」「波哥看电影」「电影推荐卡片」。"
---

# 波哥看电影（bo-movie）

> 暗调书卷气风格 · 每日经典电影推荐卡片生成器

## 这是什么

为影迷、自媒体、内容创作者生成**单文件 HTML 电影推荐卡片**。卡片有定型视觉规范：暗调衬线风、海报 base64 内嵌、主题色跟着电影走、衬线角引号。

每天同时输出两件套：
1. **HTML 卡片**（单文件，可直接转发，依赖零）
2. **纯文字版**（用于图文/视频号/朋友圈配合图片发布）

---

## 卡片结构（7 段式 · 顺序固定）

```
.card
├─ .red-band         2px 顶部窄带，主题色
├─ .hero             上下排（左：品牌标识 / 右：日期 Month DD · WED）
├─ .poster-wrap      16:9 海报，base64 内嵌
└─ .body
   ├─ .title-block
   │  ├─ .title-zh          电影名（28px 衬线）
   │  ├─ .title-en          英文名/导演/国家/年份（11px italic）
   │  └─ .meta-strip        胶囊条：IMDb评分 + 豆瓣评分 + 类型 + 导演 + 主演
   ├─ .reason-block        推荐理由（15px，3-4 个关键词 <b> 加粗）
   └─ .quote-scene
      ├─ .q-mark.q-open     左上角溢出
      ├─ .q-mark.q-close    右下角溢出
      ├─ .quote-zh          中文台词
      ├─ .quote-en          英文台词
      └─ .quote-source      角色落款（中英）
```

---

## 视觉规范（核心）

### 1. 配色系统

- 卡片底：`linear-gradient(180deg, #131516 0%, #0d0f10 100%)`
- body 背景：`radial-gradient(ellipse at top, #1a1c1e 0%, #0a0c0d 70%, #000 100%)`
- 卡片边框：`#2a2528`
- 文字主：`#d8d4d0`（理由）`#e8e4e0`（台词）`#9a9590`（英文）
- 标题：`#f0eae4`
- 辅助：`#a8a39e` / `#8a8580` / `#7a7570`

### 2. 主题色（必须从电影取色）

**核心规则**：每部片选一个**海报中真实出现的颜色**作为主题色，**贯穿 4 处**：
1. 顶部窄带
2. 评分胶囊（IMDb/豆瓣）边框 + 文字
3. 经典台词引号
4. 推荐理由 `<b>` 强调字

**绝不混用**其他色相。色相跟着电影走：

| 电影意象 | 主题色 | 适用类型 |
|---|---|---|
| 红衣/鲜血/殉道 | `#c1272d` 朱红 | 二战/宗教/殉道题材 |
| 末日/雨/火 | `#b8331a` 橙红 | 都市罪案/末日 |
| 黑帮/深沉/旧时代 | `#5c2e1f` 深褐 | 黑帮/史诗/家族 |
| 童真/魔幻/温暖 | `#d97706` 暖橘黄 | 童话/治愈/家庭 |
| 赛博/数字/未来 | `#00ff41` 荧光绿 | 赛博朋克/科幻 |
| 东方/悲剧/京剧 | `#8b1a1a` 朱红 | 东方/戏曲/悲剧 |
| 冷峻/宇宙/孤寂 | `#4a6fa5` 冷蓝 | 太空/思辨/孤独 |
| 浪漫/复古/金黄 | `#c9a14a` 暗金 | 爱情/复古/怀旧 |

### 3. 5 项固定胶囊类目

```
IMDb 评分  |  豆瓣评分  |  类型  |  导演  |  主演
```

评分胶囊用主题色边框 + 文字；其他胶囊用 `#3a3530` 边框 + `#a8a39e` 文字。

**禁止**：
- 短横线分隔
- 重复信息（海报已有 USA，胶囊不写"美国"；1995 在英文标题就不单独列）
- 多余标签（时长、产地单独、获奖、类型二选一时贪多）

### 4. 引号规范（最敏感）

**致命坑——直接照抄以下代码**：

```html
<div class="quote-scene">
  <span class="q-mark q-open">&ldquo;</span>
  <span class="q-mark q-close">&rdquo;</span>
  <div class="quote-zh">...</div>
  <div class="quote-en">...</div>
  <div class="quote-source">
    <span class="name">角色中文名</span>
    <span class="name-en">Character English Name</span>
  </div>
</div>
```

```css
.q-mark{
  position:absolute;
  font-size:56px;
  color: var(--theme-color);  /* 用主题色 */
  font-family:Georgia,"Songti SC","Times New Roman",serif;  /* 显式衬线 */
  line-height:1;
  font-weight:700;
  opacity:.8;
  z-index:0;
}
.q-open{left:-6px;top:-10px}
.q-close{right:-6px;bottom:54px}
.quote-zh{position:relative;z-index:1}  /* 文字浮在引号之上 */
.quote-en{position:relative;z-index:1}
.quote-source{position:relative;z-index:1}
```

**绝对禁止**：
- ❌ CSS 伪元素 `::before content:"\201C"`（Python 字符串里 `\201C` 会被吃成乱码）
- ❌ 漏掉 `font-family:...,serif`（`<span>` 默认继承父元素无衬线，渲染成直筒竖线）
- ❌ 引号小字号（必须 56px 大号才有"经典书卷气"）
- ❌ 引号压在文字上面（文字 z-index 必须 1）
- ❌ 闭引号压在落款上（用 `bottom:` 精确控制不压落款）
- ❌ 用无衬线字体（必须有"弯钩尾巴"）

### 5. 海报规范

- **必须 base64 内嵌**（避免热链失效/被墙/部分网络下打不开）
- 16:9 容器
- **保留原图色彩**——**禁止默认 `grayscale(1)`**
- 默认滤镜：`filter:contrast(1.05) brightness(.78)` 压暗贴合暗调卡片
- 海报底部渐入卡片色（`::after` 黑色渐变）

### 6. 字体

- 正文/中文：`-apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif`
- 衬线（标题/英文/引号/落款英文）：`Georgia, "Songti SC", "Times New Roman", serif`

### 7. 视觉禁忌（明确否决过的设计）

- ❌ 卡内第二个完整外框
- ❌ 左侧竖条分隔（"AI 感很强"）
- ❌ 印章 / 虚线 / "CASE FILE" / "CLASSIC QUOTE" 等过度装饰
- ❌ "经典台词""推荐理由"等教科书小标题
- ❌ 胶囊之间的短横线
- ❌ 海报上重复电影名浮层
- ❌ 飘空超大引号、营销号下划线高亮、"为何经典"小标
- ❌ 多余标签（时长、产地、获奖、类型二选一时贪多）
- ❌ 英文台词**单独再用引号包裹**（已用大号角引号包住，不再用句首句末引号）

### 8. 呼吸感

- 块间距 24-28px
- 上下内边距：hero 16px，body 18-30px
- 标签间距 6px
- 标题与英文副标间距 8-10px
- 英文副标与胶囊条间距 18-22px

---

## 文字内容规范

### 推荐理由写法

- 100 字以内
- 3-4 个关键词用 `<b>` 加粗（电影感标签）
- 关键词用主题色或浅红
- 避免空洞形容词（"非常好看""值得一看"）
- 角度：从**观众**视角写观影体验或**为什么它能成为经典**
- **不要剧透**

### 经典台词写法

- 中文一句 + 英文一句
- 选有哲学/情绪张力的台词（不选纯说明性）
- 落款用**角色名**（不写演员名）
- 格式：`角色中文名  Character English Name`

### 文字版（每日两件套的第二件）

**固定格式**：
```
每日电影 · X月X日（周X）

《中文名》 英文名 · 年份
IMDb X.X ｜ 豆瓣 X.X 类型｜导演

推荐理由（80-100字，纯文字，不用 < 符号）

经典台词
中文台词一句
英文台词一句
```

**示例**：
```
每日电影 · 6月18日（周四）

《辛德勒的名单》 Schindler's List · 1993
IMDb 9.0 ｜ 豆瓣 9.5 二战史诗｜斯皮尔伯格

全片黑白摄影，只有穿红衣的小女孩那一抹颜色，至今是电影史上最克制的象征。没有英雄叙事、没有燃情配乐——只有镜头凝视下，人性最微弱的火光。

救一个人，就是救整个世界。
Whoever saves one life, saves the world entire.
```

---

## 执行流程

### 1. 选片
- 优先 IMDb ≥ 8.0 / 豆瓣 ≥ 8.5 的公认经典
- 避开同类型连续（不要连续推黑色电影、连续推二战题材等）
- 选片后**先说"今天准备推 XX，主题色 XX"** 给用户确认（避免做完发现选片不对）

### 2. 写推荐理由 + 经典台词
- 不要剧透
- 不要堆砌专业术语

### 3. 取海报
- 优先 Wikipedia / TMDB 海报原图
- 找不到合适时用纯色背景 + 海报名称（占位）
- **必须 base64 嵌入 HTML**（不要用 `<img src="https://...">` 外链）

### 4. 渲染 HTML
- 严格按 7 段式结构
- **先取主题色再写代码**（按主题色映射表选）
- 单文件 inline CSS，**不依赖外部资源**
- 文件名：`movie_recommendation_YYYYMMDD.html`（同片多次迭代用 `_se7en.html` 后缀）

### 5. 同时输出文字版
- 按上面"文字版"格式输出第二件
- 直接在回复里写，不存文件

### 6. 交付
- **必须调用 `present_files` 交付 HTML**
- 文字版直接在聊天窗口展示

---

## 完整代码模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>每日经典电影 · 《电影名》</title>
<style>
  :root{ --tc:#c1272d; }   /* ← 主题色变量，每片改这里 */
  *{margin:0;padding:0;box-sizing:border-box}
  body{
    font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
    background:radial-gradient(ellipse at top,#1a1c1e 0%,#0a0c0d 70%,#000 100%);
    min-height:100vh;display:flex;align-items:center;justify-content:center;
    padding:24px;color:#d8d4d0;position:relative;overflow-x:hidden;
  }
  .card{
    position:relative;z-index:1;width:100%;max-width:560px;
    background:linear-gradient(180deg,#131516 0%,#0d0f10 100%);
    border:1px solid #2a2528;border-radius:4px;overflow:hidden;
    box-shadow:0 30px 80px rgba(0,0,0,.85);
  }
  .red-band{
    height:2px;width:100%;
    background:linear-gradient(90deg,transparent 0%,color-mix(in srgb,var(--tc) 70%,#000) 20%,var(--tc) 50%,color-mix(in srgb,var(--tc) 70%,#000) 80%,transparent 100%);
  }
  .hero{display:flex;justify-content:space-between;align-items:center;padding:16px 28px 14px}
  .hero-left,.hero-right{font-size:10.5px;letter-spacing:3px;font-weight:500;font-family:Georgia,"Times New Roman",serif;color:#8a8580}
  .poster-wrap{position:relative;width:100%;aspect-ratio:16/9;overflow:hidden;background:#000}
  .poster{width:100%;height:100%;object-fit:cover;display:block;filter:contrast(1.05) brightness(.78)}
  .poster-wrap::after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(180deg,transparent 55%,rgba(13,15,16,.85) 100%)}
  .body{padding:18px 28px 30px}
  .title-block{margin-bottom:24px}
  .title-zh{font-size:28px;font-weight:700;color:#f0eae4;letter-spacing:2px;line-height:1.2;margin-bottom:6px}
  .title-en{font-size:11px;color:#7a7570;font-style:italic;letter-spacing:2.5px;font-family:Georgia,serif}
  .meta-strip{display:flex;align-items:center;flex-wrap:wrap;gap:6px;margin-top:14px}
  .pill{display:inline-flex;align-items:center;gap:4px;padding:3px 10px;background:transparent;border:1px solid #3a3530;color:#a8a39e;border-radius:999px;font-size:11px;font-weight:500;letter-spacing:.5px}
  .pill.score{color:var(--tc);border-color:var(--tc)}
  .pill.role{color:#8a8580}
  .reason-block{margin:0 0 24px;padding:0}
  .reason{font-size:15px;line-height:2;color:#d4d0cc;text-align:justify;letter-spacing:.3px;font-weight:400}
  .reason b{color:var(--tc);font-weight:700}
  .quote-scene{position:relative;margin:0 0 8px;padding:18px 0 10px;background:linear-gradient(180deg,#15181a 0%,#11141a 100%);border-radius:2px}
  .q-mark{position:absolute;font-size:56px;color:var(--tc);font-family:Georgia,"Songti SC","Times New Roman",serif;line-height:1;font-weight:700;opacity:.8;z-index:0}
  .q-open{left:-6px;top:-10px}
  .q-close{right:-6px;bottom:54px}
  .quote-zh{font-family:Georgia,"Songti SC",serif;font-size:15px;font-weight:400;color:#e8e4e0;line-height:2;letter-spacing:.8px;position:relative;z-index:1;text-align:justify}
  .quote-en{font-family:Georgia,serif;font-size:12.5px;color:#9a9590;font-style:italic;letter-spacing:.4px;line-height:1.7;margin-top:8px;position:relative;z-index:1;text-align:justify}
  .quote-source{text-align:right;font-size:11.5px;letter-spacing:1px;margin-top:22px;color:#7a7570;position:relative;z-index:1}
  .quote-source .name{color:#a8a39e;font-weight:500}
  .quote-source .name-en{font-family:Georgia,serif;color:#7a7570;font-style:italic;margin-left:6px}
  @media(max-width:480px){.title-zh{font-size:22px}.body{padding:16px 22px 24px}.quote-zh{font-size:16px}.reason{font-size:14px}}
</style>
</head>
<body>
<div class="card">
  <div class="red-band"></div>
  <div class="hero">
    <div class="hero-left">EVERGREEN · CLASSICS</div>
    <div class="hero-right">Month DD · WED</div>
  </div>
  <div class="poster-wrap">
    <img class="poster" src="data:image/jpeg;base64,..." alt="电影名 海报">
  </div>
  <div class="body">
    <div class="title-block">
      <div class="title-zh">电影中文名</div>
      <span class="title-en">ENGLISH NAME · DIRECTOR · COUNTRY · YEAR</span>
      <div class="meta-strip">
        <span class="pill score">IMDb X.X</span>
        <span class="pill score">豆瓣 X.X</span>
        <span class="pill role">类型</span>
        <span class="pill role">导演</span>
        <span class="pill role">主演</span>
      </div>
    </div>
    <div class="reason-block">
      <p class="reason">推荐理由...<b>关键词</b>...</p>
    </div>
    <div class="quote-scene">
      <span class="q-mark q-open">&ldquo;</span>
      <span class="q-mark q-close">&rdquo;</span>
      <div class="quote-zh">中文台词</div>
      <div class="quote-en">English line</div>
      <div class="quote-source">
        <span class="name">角色名</span>
        <span class="name-en">Character Name</span>
      </div>
    </div>
  </div>
</div>
</body>
</html>
```

---

## 关键决策点（创作者自主判断）

1. **主题色选择**——参考映射表，按电影意象取最合适的
2. **推荐理由角度**——观众视角 vs 影史价值，择一切入
3. **经典台词选择**——哲学/情绪张力优先，避开纯说明性
4. **海报选择**——优先 Wikipedia / TMDB 原图，找不到才用占位
