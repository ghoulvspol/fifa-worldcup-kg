# FIFA 世界杯知识图谱

> 1930 → 2026，把世界杯 96 年的赛事、战术、国家队、人物、名场面，整理成一张可以漫游的中文知识图谱。

线上预览：**https://ghoulvspol.github.io/fifa-worldcup-kg/**

## 内容规模

- **23 届赛事档案**（1930 乌拉圭 → 2026 美加墨）
- **25 张战术与规则演变概念卡**（WM 阵型 → 全攻全守 → Tiki-Taka → Gegenpressing；越位规则 → VAR → 半自动越位）
- **12 支主角国家队档案**（巴西 5 冠 / 德国 4 冠 / 意大利 4 冠 / 阿根廷 3 冠 / 法国 2 冠 / 乌拉圭 2 冠 ...）
- **18 张传奇人物档案**（贝利 / 马拉多纳 / 贝肯鲍尔 / 克鲁伊夫 / 齐达内 / 梅西 / C 罗 / 姆巴佩 / ...）
- **10 场经典比赛档案**（1950 马拉卡纳打击 / 1986 上帝之手 / 2022 决赛 ...）
- **6 个索引页 + 首页**

共 **95 个页面**、**1839 处双向链接**。

## 项目结构

```
fifa-worldcup-kg/
├── vault/                    # Obsidian vault（markdown 源文件）
│   ├── tournaments/          # 23 届赛事
│   ├── concepts/             # 25 张概念卡
│   ├── teams/                # 12 支国家队
│   ├── players/              # 18 张人物档案
│   ├── matches/              # 10 场经典比赛
│   ├── index-pages/          # 6 个索引页
│   └── 欢迎.md               # 首页
├── assets-fifa/              # favicon
├── build_site.py             # 静态站点构建脚本
├── docs/                     # 构建产物（GitHub Pages 服务目录）
└── SHARED_WIKILINKS.md       # 全项目共享 wikilinks 词表
```

## 本地构建

```bash
# 安装依赖
pip3 install markdown pyyaml pillow

# 构建（输出到 docs/）
python3 build_site.py

# 本地预览
cd docs && python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

GitHub Pages 已配置为从 `main` 分支的 `docs/` 目录服务。
push 后 1-2 分钟自动生效。

## 视觉与结构

参考姊妹站 [bezos.feima.ai](https://bezos.feima.ai/) 与 [musk.feima.ai](https://musk.feima.ai/)：
Notion 暖米色背景 + 海军蓝侧栏 + 金色强调 + 反向链接面板。

## 致谢

本站完全开源 · 使用 [Claude Code](https://claude.com/claude-code) 协作完成
