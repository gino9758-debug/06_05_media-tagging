# media-tagging

影音打标分类 - 06_05_media-tagging（时间/主题/场地/人员四维标签落地）

## 这个技能做什么

影音素材打标与分类。把四维标签（时间/主题/场地/人员）落到三重可检索载体：文件名（主人物）、XMP/IPTC 内嵌关键词（全部人物与主题）、索引表（聚合检索）；并按目录规则完成主题分类归位。

## 什么时候会触发

- 打标签
- 贴标签
- 加标签
- 分类
- 主题归类
- XMP
- IPTC
- 关键词
- 元数据
- 索引表
- digiKam
- exiftool 写标签
- 给照片加人物/场景标注。人物标签只写「已确认」的照片（识别结果来自 media-face）
- 不负责识别人脸；目录结构调整与命名由 file-naming-workflow/media-ingest 负责。

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── media-tagging/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
media-tagging/
  ├── references/
  │   └── tagging.md
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
