Welcome to the Litematic-Importer-WS-For-MCBE wiki!
# 📖 Litematica Importer WS For MCBE — Wiki

> 通过 WebSocket 将 **Litematica**（Java 版建筑投影）导入 **Minecraft 基岩版 (Bedrock Edition)** 的工具。
>
> **作者**：StarAwA117 & Hydrooxygen（Hydrooxygen 负责终端支持、预览、空气层裁剪等功能）

## 目录

1. [项目简介](#项目简介)
2. [快速开始](#快速开始)
3. [命令参考](#命令参考)
4. [trim / raw 模式详解](#trim--raw-模式详解)
5. [预览功能](#预览功能)
6. [导出结构文件](#导出结构文件)
7. [终端模式](#终端模式)
8. [工作原理](#工作原理)
9. [常见问题 (FAQ)](#常见问题-faq)
10. [命令帮助集中管理](#附命令帮助集中管理)

---

## 项目简介

**Litematic Importer WS For MCBE** 是一个通过 WebSocket 将 **Litematica**（Java 版建筑投影）导入 **Minecraft 基岩版** 的工具。

- 🎯 **无需本地存档** — 连接任意正在运行的基岩版世界即可导入
- 🏗️ **支持大规模建筑** — 自动分区域导入，超大建筑也不怕
- ✂️ **空气层自动裁剪** — 解决建筑悬空、破坏地形的问题
- 👁️ **虚拟预览** — 放置前先看位置和大小

---

## 快速开始

### 1. 安装

```bash
# 要求 Node.js 18+
git clone https://github.com/StarAwA117/Litematic-Importer-WS-For-MCBE.git
cd Litematic-Importer-WS-For-MCBE
npm install
```

### 2. 放入建筑文件

将 `.litematic` 文件放入项目目录下的 `litematic/` 文件夹。

### 3. 启动服务

```bash
npm start
# 或指定端口（默认 8080）
node litematic.js 8888
```

看到 `listening on ws://localhost:8080` 即启动成功。

### 4. 连接游戏

在 Minecraft 基岩版聊天栏输入：

```
/connect 127.0.0.1:8080
```

连接成功后聊天栏会显示 **"Litematic 已连接"**。

---

## 命令参考

所有命令以 `$` 为前缀，**游戏内聊天栏**和**运行脚本的终端**中均可使用。

### 速查表

| 命令 | 作用 |
|------|------|
| `$help` | 查看命令用法（可加命令名查看详情） |
| `$create` | 导入建筑投影 |
| `$preview` | 预览建筑位置与轮廓 |
| `$unpreview` | 清除预览 |
| `$export` | 导出 .mcstructure 结构文件 |
| `$list` | 查看文件列表 |
| `$search` | 搜索建筑文件 |
| `$y` | 确认导入 |
| `$n` | 取消/中断 |
| `$status` | 查看导入进度 |
| `$author` | 作者信息 |

---

### $help

```text
$help            # 列出所有命令
$help create     # 查看 create 的详细参数
```

所有命令的详细参数说明都能在 `$help <命令名>` 里看到。

### $create — 导入建筑

```text
$create <文件名> [X] [Y] [Z] [trim|raw]
```

| 参数 | 必需 | 说明 |
|------|------|------|
| 文件名 | ✅ | 可带或不带 `.litematic` 后缀，带空格需用双引号 |
| X Y Z | ❌ | 放置点坐标，留空使用玩家当前位置 |
| 模式 | ❌ | `trim`（默认）裁剪底部空气；`raw` 保留原始偏移 |

**示例：**

```text
$create my_house
$create my_house 100 64 200
$create my_house 100 64 200 raw
$create "my house" raw
```

执行后显示预览信息（尺寸 / 方块数 / 底部空气层 / 预计耗时），然后：

```
确认请发送 $y | 取消请发送 $n
```

### $preview — 虚拟预览

```text
$preview <文件名> [X] [Y] [Z] [trim|raw]
```

参数同 `$create`。预览效果：

- 🟠 **粒子边框** — 熔岩粒子勾勒建筑底部轮廓，每 4 秒刷新
- ✦ **实体标记** — 角点 `✦`、边框点 `▪`、顶部信息标签，持续显示
- 聊天栏显示尺寸与放置范围

> 实体标记需要 Minecraft **1.19.60+**（text_display 实体）；粒子边框任意版本可用。

### $unpreview — 清除预览

```text
$unpreview
```

移除所有标记实体并停止粒子刷新。

### $export — 导出结构文件

```text
$export <文件名> [导出名] [trim|raw]
```

| 参数 | 必需 | 说明 |
|------|------|------|
| 文件名 | ✅ | 源 litematic 文件名 |
| 导出名 | ❌ | 导出文件名，默认与源文件同名 |
| 模式 | ❌ | `trim`（默认推荐）/ `raw` |

导出文件写入项目目录的 **`structures/`** 文件夹。

**在游戏中使用：**

1. 将 `.mcstructure` 放入行为包 `BP/structures/` 或单机存档的 `structures/` 文件夹
2. 结构方块加载预览，或执行 `/structure load <名称>`

### $list / $search — 浏览文件

```text
$list            # 第 1 页（每页 5 个）
$list 2          # 第 2 页
$search castle   # 搜索
$search house 2  # 搜索并翻页
```

### $y / $n — 确认与取消

```text
$y   # 确认 $create 显示的预览，开始导入
$n   # 取消待确认任务，或中断正在进行的导入
```

### $status — 导入进度

```text
$status
```

显示：总进度 %、当前阶段（区域 i/n）、命令速度（命令/秒）、已耗时、预计剩余时间。

### $author

```text
$author   # StarAwA117 & Hydrooxzgen
```

---

## trim / raw 模式详解

> ⚠️ **这是本工具最重要的概念，强烈建议理解。**

**问题背景**：Litematica 文件的区域高度通常包含大量**底部空气层**——建筑最底下可能空着 3 层、甚至 50 层都是空气。直接导入会导致：

- 建筑**悬空**在放置点上方
- 导入时"清空气"步骤会**误破坏**放置点的地形

**两种模式：**

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| `trim`（默认） | 自动检测并裁剪底部空气层，建筑底部**对齐放置点地面** | 大多数情况，推荐 |
| `raw` | 保留原始高度偏移，建筑从放置点上方 N 层开始 | 需要精确还原原投影位置 |

```text
$create house           # trim（默认）
$create house raw       # 保留原始高度
```

`$create`、`$preview`、`$export` 三个命令都支持此参数。

---

## 终端模式

除了游戏内聊天栏，**运行脚本的终端**也能直接执行全部命令：

```powershell
litematic> $list
litematic> $export castle
litematic> $help
litematic> exit     # 或 quit，退出脚本
```

**规则：**

- 提示符为 `litematic>`，命令同样以 `$` 开头
- 需要游戏连接的操作（如 `$create` 查询坐标、`$status`）自动委托给当前已连接的游戏；未连接时提示无法获取坐标
- `$list` / `$search` / `$export` / `$help` 等文件操作类命令不需要游戏连接

---

## 工作原理

```
┌─────────────┐   WebSocket   ┌──────────────────┐
│  MCBE 游戏   │ ◄───────────► │  litematic.js    │
│  (聊天栏$)   │   /connect    │  (Node.js 服务)  │
└─────────────┘               └──────────────────┘
                                      │
                                      ▼
                              ┌──────────────────┐
                              │   litematic/     │
                              │  .litematic 文件  │
                              └──────────────────┘
```

**导入流程：**

1. **解析** — 读取 `.litematic`（gzip + 大端 NBT），提取方块调色板与位打包数据
2. **映射** — 通过 `generator_blocks.json` 将 Java 方块映射为基岩版方块
3. **裁剪** — 按模式裁剪底部空气层（trim）
4. **优化** — 相邻同种方块合并为 `fill` 指令，减少命令数
5. **分区域** — 超大建筑按区块（每 100 区块一个区域）分割导入
6. **导入** — 每个区域：创建 ticking area → 清空气 → 放置方块 → 删除 ticking area

**技术要点：**

- 方块指令长度上限 **461 字节**，消息按字节安全分段
- 导入期间自动创建/删除 **ticking area**（常加载区块）
- 基岩版命令包协议：`commandRequest` + `version: 17104896`

---

## 常见问题 (FAQ)

### Q: 导入时建筑悬空了？

使用默认 `trim` 模式即可自动裁剪底部空气层；若仍悬空，检查放置点 Y 坐标。

### Q: 游戏里连接不上？

1. 确认服务已启动（终端显示 `listening`）
2. 手机与电脑需在同一网络
3. 确认 `/connect 127.0.0.1:8080` 的端口与启动时一致

### Q: 预览的实体标记看不到？

需要 Minecraft **1.19.60+**（text_display 实体）。旧版本只有粒子边框。

### Q: 导出后结构方块加载不出来？

`.mcstructure` 文件需要放到正确位置：

- 行为包：`BP/structures/` 下
- 单机存档：`存档/structures/` 下
- 然后在游戏里用 `/structure load` 或结构方块加载

### Q: 终端里中文显示乱码？

PowerShell 重定向输出时的编码显示问题，实际终端与游戏内均正常。

### Q: 文件太多找不到想要的？

用 `$search <关键词>` 搜索，支持中文和英文，不区分大小写。

---

## 附：命令帮助集中管理

所有命令的描述与参数说明集中维护在 `litematic.js` 文件头部的 `COMMAND_DEFS` 表中：

```js
const COMMAND_DEFS = {
	create: {
		desc: "导入 Litematic 文件建筑投影",
		params: [
			["文件名", false, "litematic 文件名"],
			["X", true, "放置点 X 坐标（留空使用玩家位置）"],
			// ...
			["模式", true, "trim=裁剪底部空气对齐地面(默认), raw=保留原始高度偏移"]
		]
	},
	// ...
};
```

`$help` 输出自动从此表读取，修改帮助文字只需改这一处。

---

## License

MIT
