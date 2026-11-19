# 公众号排版优化 Skill【可改：标题】

把「文章写完了但不知道怎么排」交给 AI。这个 Skill 不改原文一个字，只做信息层级重排、小标题拆分、留白节奏与配色建议，输出可直接粘贴进编辑器的最终稿。

> 【可改：上面这段简介，可以换成你自己的卖点话术】

## 它能做什么

- 把长文切成信息单元，标注每个单元的角色（钩子 / 论点 / 论据 / 金句 / 结论）
- 按固定骨架重排结构：问题—痛点—方案—行动 / 现象—原因—影响—对策 / 故事—转折—启示—收尾
- 生成配色方案与 SVG 占位图（封面 / 章节分隔 / 结尾引导）
- 交付三份文件：排版稿、配图清单、结构说明

## 它不做什么

- 不改原文任何文字（不改稿、不润色、不补内容）
- 不生成真实配图，只给占位图与配色建议

## 安装

### 方式一：插件市场安装（推荐）

在 Claude Code 中运行：

```
/plugin marketplace add 你的用户名/wechat-layout-tuner   # 【可改】换成你的 GitHub 用户名与仓库名
/plugin install wechat-layout-tuner@wechat-layout-toolkit
```

### 方式二：手动安装

```bash
git clone https://github.com/你的用户名/wechat-layout-tuner.git   # 【可改】
cp -r wechat-layout-tuner/skills/wechat-layout-tuner ~/.claude/skills/
```

### 方式三：项目内安装

把 `skills/wechat-layout-tuner/` 放进你的项目 `.claude/skills/` 目录。

## 使用

在 Claude Code 里直接说：

```
用 wechat-layout-tuner 帮我把这篇排一下版，原文如下：
（粘贴原文）
```

或指定配色：

```
用 wechat-layout-tuner 排版，配色用浅黄暖调。
```

## 环境要求

- Claude Code 或任何支持 SKILL.md 的 AI Agent
- 本 Skill 无脚本依赖，纯文本工作流

## 项目结构

```
wechat-layout-tuner/
├── .claude-plugin/marketplace.json   # 插件市场配置
├── skills/
│   └── wechat-layout-tuner/
│       └── SKILL.md                 # Skill 主文件
├── README.md
└── LICENSE
```

## 许可证

MIT License【可改：换成你想要的许可】
