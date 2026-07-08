# Pretty Feishu Chart

一个面向 AI Agent 的飞书画板 Skill，用来生成 **好看、可编辑、可校验数据来源** 的飞书 / Lark 画板与图表模板。

它适合两类任务：

- **视觉画板**：流程图、信息图、结构图、解释型白板、汇报页。
- **数据图表模板**：柱状图、条形图、堆叠条、瀑布图、热力图、折线图、散点/气泡图、华夫图、矩阵图、dot-ring 占比图等。

产物不是截图，而是由飞书画板可识别的 SVG 原生元素写入白板，后续可以在飞书里继续拆开、移动、改文字、改颜色。

## 为什么做这个 Skill

普通 SVG 很容易在飞书画板里被压成图片，尤其是使用了 `path`、渐变、滤镜、透明度、图片、复杂裁切之后。这样看起来像图，但进到画板里无法编辑。

这个 Skill 的目标是把限制前置：

- 只使用飞书白板更容易保留为原生节点的 SVG 元素。
- 生成前先理解数据和图表类型，生成后做布局与数值自检。
- 支持通过 `lark-cli` 和 `@larksuite/whiteboard-cli` 写入真实飞书画板。
- 用风格模板控制整体气质，而不是把设计变成随机配色。

## 能做什么

### 图表模板

适合从 Excel、CSV、表格数据生成可编辑图表：

| 场景 | 推荐图表 |
| --- | --- |
| 排名 / 对比 | 柱状图、条形图、lollipop、dot plot |
| 占比 / 构成 | 100% stacked strip、waffle、dot-ring、bead ring |
| 时间趋势 | 折线图、柱线组合、阶梯面积图、小多图 |
| 矩阵关系 | 热力图、矩阵图、华夫图、象限图 |
| 漏斗 / 阶段 | 漏斗卡片、瀑布图、阶段条 |
| 分布 | 气泡图、散点图、分组圆点图 |

## 九种图表模板风格

这套图表模板内置 9 个秋冬甜点感配色方向。每个风格都使用克制的主色、辅助色、背景色和墨色，避免五彩斑斓；同一风格下可以覆盖多种图表类型。

![9 themes overview](assets/chart-themes/overview.png)

| English Name | 中文名 | 气质描述 |
| --- | --- | --- |
| Vanilla | 香草 | 奶油底色、酒红与鼠尾草绿，适合温和商务图表 |
| Amber | 琥珀 | 暖橙、红棕和深墨色，适合强调增长和转化 |
| Mocha | 摩卡 | 巧克力棕搭配雾蓝，适合高级、沉稳的数据叙事 |
| Biscuit | 饼干 | 浅杏、焦糖和柔和棕，适合亲和型运营复盘 |
| Salted | 海盐 | 马卡龙蓝绿配暖黄，适合清爽、轻盈的分析图 |
| Matcha | 抹茶 | 深橄榄、茶绿和奶油色，适合稳重自然的业务看板 |
| Pistachio | 开心果 | 淡绿、奶黄和深棕，适合柔和但有层次的图表 |
| Rose | 玫瑰 | 豆沙粉、奶油白和木质棕，适合偏编辑感的报告 |
| Mauve | 木槿 | 紫灰、奶油黄和深棕，适合温柔、低饱和图表 |

<table>
<tr>
<td width="33%"><img src="assets/chart-themes/vanilla.png" alt="Vanilla"/><br/><b>Vanilla</b> · 香草</td>
<td width="33%"><img src="assets/chart-themes/amber.png" alt="Amber"/><br/><b>Amber</b> · 琥珀</td>
<td width="33%"><img src="assets/chart-themes/mocha.png" alt="Mocha"/><br/><b>Mocha</b> · 摩卡</td>
</tr>
<tr>
<td width="33%"><img src="assets/chart-themes/biscuit.png" alt="Biscuit"/><br/><b>Biscuit</b> · 饼干</td>
<td width="33%"><img src="assets/chart-themes/salted.png" alt="Salted"/><br/><b>Salted</b> · 海盐</td>
<td width="33%"><img src="assets/chart-themes/matcha.png" alt="Matcha"/><br/><b>Matcha</b> · 抹茶</td>
</tr>
<tr>
<td width="33%"><img src="assets/chart-themes/pistachio.png" alt="Pistachio"/><br/><b>Pistachio</b> · 开心果</td>
<td width="33%"><img src="assets/chart-themes/rose.png" alt="Rose"/><br/><b>Rose</b> · 玫瑰</td>
<td width="33%"><img src="assets/chart-themes/mauve.png" alt="Mauve"/><br/><b>Mauve</b> · 木槿</td>
</tr>
</table>

### 视觉画板

适合把一段内容整理成：

- 业务流程图
- 产品说明图
- 项目复盘白板
- 架构图
- 知识卡片
- 汇报型信息图

## 可编辑 SVG 规则

为了保证写入飞书后仍然可编辑，图形尽量只使用：

```text
rect, circle, ellipse, line, polyline, text, tspan
```

默认避免：

```text
path, polygon, image, foreignObject,
gradient, filter, mask, clipPath,
opacity, embedded font, outlined text
```

典型替代方式：

- 饼图 / 环形图：改成 dot-ring、bead ring、waffle 或 100% stacked strip。
- 面积图：用阶梯矩形 + polyline 表达，不用封闭 path。
- 雷达图：改成 spokes / scorecard，不画多边形填充。
- 阴影：用实色偏移图形，不用 blur / filter。

详细规则见 [`RULES.md`](RULES.md)。

## 使用方式

安装好 Skill 后，可以直接对 Agent 说：

```text
用这个 Excel 数据做一套飞书画板图表模板，9 种配色，每张图都要可编辑，并输出数据校验报告。
```

或者：

```text
把这份运营复盘内容整理成飞书画板，风格要商务、克制、有设计感。
```

也可以指定图表类型：

```text
用 100% Stacked Strip 表达商品销售额占比，用 Matrix / Waffle 表达月度 GMV 占比。
```

Agent 应该执行的流程：

1. 读取数据源，识别 sheet、字段、单位和可用指标。
2. 为每张图选择合适的图表类型，避免一套图里全是相似条形图。
3. 选择或继承一套视觉风格。
4. 生成可编辑 SVG。
5. 渲染 PNG 预览并检查重叠、错位、文字溢出、错误轴标签、毛边等问题。
6. 输出数据校验报告。
7. 如果有飞书画板 token，则通过 CLI 写入飞书并导出真实画板预览。

## 飞书 CLI 前置条件

需要本机具备：

- Node.js 20+
- 飞书 / Lark 账号
- `lark-cli`
- `@larksuite/whiteboard-cli`

安装和登录：

```bash
npm install -g @larksuite/cli
lark-cli config init
lark-cli auth login
```

检查环境：

```bash
bash scripts/preflight.sh
```

## 写入飞书画板

当已有目标 whiteboard token 时，可以将 SVG 转成飞书白板 OpenAPI 节点并写入：

```bash
npx -y @larksuite/whiteboard-cli@^0.2.11 \
  -i output/diagram.svg --to openapi --format json \
| lark-cli whiteboard +update \
  --whiteboard-token <whiteboard-token> \
  --source - \
  --input_format raw \
  --idempotent-token <unique-token> \
  --overwrite \
  --as user
```

写入后导出真实画板预览：

```bash
lark-cli whiteboard +query \
  --whiteboard-token <whiteboard-token> \
  --output_as image \
  --output output/live-board.png \
  --as user
```

如果还没有白板，可以先创建带空白 whiteboard block 的飞书文档，再把返回的 block token 作为目标写入。具体命令见 [`RULES.md`](RULES.md)。

## 文件结构

```text
pretty-feishu-chart/
├── SKILL.md              # Agent 入口：什么时候触发、怎么执行
├── RULES.md              # 飞书 SVG 画板硬规则和 CLI 命令
├── CATALOG.md            # 9 套图表主题与配色说明
├── assets/chart-themes/  # 9 套图表主题预览图
├── scripts/preflight.sh  # 本地环境检查
├── assets/               # 风格预览等静态资源
└── README.md             # 项目说明
```

## 设计原则

- **数据优先**：先校验字段和计算口径，再画图。
- **可编辑优先**：宁愿用 dot-ring / waffle，也不使用会被飞书压扁的 path 饼图。
- **风格统一**：一套图里控制主色、辅助色、背景、墨色，不做杂乱彩虹图。
- **预览必查**：生成后必须看 PNG，修掉重叠、溢出、截断和错误标签。
- **真实写入验证**：最终以飞书画板查询结果为准，不能只看本地 SVG。

## 常见问题

### 为什么不用真正的饼图？

SVG 饼图通常依赖 arc path。飞书画板里 path 很容易变成不可编辑图片，所以本 Skill 默认用 dot-ring、bead ring、waffle 或 100% stacked strip 替代。

### 为什么 PNG 预览和飞书里文字颜色可能不完全一致？

飞书画板导出图片时，文字颜色有时不完全可靠。布局、形状和填充可以看导出图；文字颜色最好结合 live board 或 raw 节点结果确认。

### 能不能做很复杂的视觉风格？

可以，但需要保持在飞书可编辑元素范围内。不能依赖 blur、渐变、透明叠加、复杂插画路径。复杂感主要通过版式、颜色层级、形状组合和数据叙事实现。

## License

MIT. Built for Feishu / Lark whiteboard workflows with `@larksuite/cli` and `@larksuite/whiteboard-cli`.
