# PaperTracker

论文投稿进度与目标期刊管理工具 —— 一个离线、便携的 Windows 桌面应用。

记录每篇论文投到哪个期刊、现在处于哪个审稿状态、每一轮发生了什么；
同时维护自己的期刊库（全称 / 缩写 / 分区 / OA 模式）和合作作者库（含 ORCID）。
数据只存在你自己的电脑上，不联网、不上传、不写注册表。

## 下载与安装

到 [Releases](https://github.com/chenvvenxin/PaperTracker/releases/latest) 下载最新版的
`PaperTracker-x.y.z-win64.zip`，解压到任意文件夹，双击 `PaperTracker.exe` 即可运行。

- 免安装：不需要 Python，不需要联网，不写注册表
- 便携：整个文件夹拷到 U 盘或另一台电脑，数据原样带过去
- 升级：用新版的 `PaperTracker.exe` 和 `_internal\` 覆盖旧文件，`data\` 目录保持不动

## 功能

**我的论文进度**

- 每篇论文一张卡片，展示目标刊物、类型（期刊 / 会议）、作者、当前状态
- 状态覆盖投稿全流程：`Draft` / `Submitted` / `With Editor` / `Under Review` /
  `Required Reviews Completed` / `Decision in Process` / `Major Revision` / `Minor Revision` /
  `Accepted` / `Rejected` / `Published`
- 每篇论文保留多轮投稿时间轴（最新一轮在最前，超过三轮可展开），状态每次变化都有记录
- 顶部统计卡片按状态分组，点击即可筛选；支持关键词搜索与状态筛选
- 「更新进度 / 转投」：记一次状态变化；被拒后可勾选开启新一轮转投并指定新目标刊物

**期刊库**

- 卡片式期刊库，维护全称、缩写、出版社，以及 JCR 分区、中科院分区、OA 模式等标签
- 一律按首字母排序，可按分区 / OA 筛选；新增论文时只显示缩写供点选

**合作作者**

- 卡片式作者库，维护姓名、单位、邮箱、ORCID 与备注
- 新增 / 编辑论文时点选即可加入，支持拖拽调整作者顺序，可指定多位通讯作者

**其它**

- 投稿日期用日历选择；界面支持浅色 / 深色两套主题
- 状态栏可查看与更改数据位置；「导出备份 / 导入备份」可另存或恢复 JSON

## 数据存在哪

便携版默认把数据放在程序目录的 `data\paperdata.json`，数据跟着程序走。

| 文件 / 目录 | 说明 |
| --- | --- |
| `PaperTracker.exe` | 主程序，双击运行 |
| `_internal\` | 运行所需的全部依赖，请勿删除或改名 |
| `data\` | 你的数据：论文进度、期刊库、合作作者、界面偏好 |
| `portable.flag` | 便携模式标记；删掉后数据改存到 `%APPDATA%\PaperTracker` |
| `pt_config.json` | 你自定义的数据位置（没有自定义时不会出现） |
| `build_info.json` | 构建信息 |

想换位置（比如放进 OneDrive / 坚果云等同步盘，多台电脑共用一份）：
点窗口右下角状态栏的「数据位置」→ 浏览… → 选文件夹 → 确定。现有数据会自动复制过去，
设置记在程序目录的 `pt_config.json` 里；想改回默认位置，在同一窗口点「恢复默认位置」。

备份与迁移：软件内「导出备份」另存一份 JSON，「导入备份」恢复；
也可以直接复制 `data\paperdata.json`，二者等价。

**注意：发布包里 `data\` 是空白骨架，不含任何个人数据。**

## 常见问题

1. 双击没反应或闪退：多为杀毒软件拦截，请把整个文件夹加入信任 / 白名单。
2. 换电脑使用：整个文件夹一起复制，不要只拷 exe。
3. 想退回「数据存到用户目录」的普通模式：删掉 `portable.flag`（记得先导出备份）。

## 从源码运行

环境：Windows、Python 3.11、[PySide6](https://pypi.org/project/PySide6/)（开发时用的是 6.12）。

```bash
pip install PySide6
python app.py                      # 普通模式，数据在 %APPDATA%\PaperTracker
python dev/run_dev.py --portable   # 便携模式，数据写在 <项目>\data
python dev/run_dev.py --selftest   # 离屏自检，不弹窗
```

## 构建便携版

需要 PyInstaller。打包脚本在 `dev/`，产物输出到 `release/`。

```bash
dev\build_release.bat              # 双击：弹出版本号输入框（默认填当前版本号）
python dev/build_release.py --version 1.2.0   # 直接指定版本号，不弹框
python dev/update_release.py       # 就地更新已发布版本，只换程序、保留 data/
```

版本号只允许数字和点、1~4 段（如 `1.2.0`），填写后会同步写回 `app.py` 的 `APP_VERSION`，
exe 文件属性、zip 文件名与 `build_info.json` 都会跟着变。

## 目录结构

```
app.py          主程序：界面结构与数据逻辑
ui_theme.py     配色、QSS 与通用组件（改视觉只动这里）
dev/            本地调试、打包、更新工具链（run_dev / build_release / update_release）
release/        构建产物（便携版目录与 zip），不入库
```

数据文件 `paperdata.json` 三个顶层键：`papers[]`（论文，含目标刊物、作者、状态与轮次）、
`targetJournals[]`（期刊，含全称与缩写）、`coauthors[]`（合作作者，含 ORCID）。
旧数据缺少新字段时，程序启动会自动补齐，无需手动迁移。

## 联系方式

chenvvenxin@126.com（也可以在软件右下角状态栏点「关于」查看）
