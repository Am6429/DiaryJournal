# DiaryJournal — 构建与安装说明

> 个人日记 & 学习日志桌面应用（Windows）。本文面向开发者/发布者；面向非技术用户的说明见 `packaging/安装说明.txt`。

## 1. 构建（打包 exe）

**构建机要求**：Windows 10/11 x64、Python 3.13（已在 3.13.14 验证）、Git for Windows（仅运行时需要，构建不依赖）。

```powershell
cd diary-app
powershell -NoProfile -ExecutionPolicy Bypass -File packaging\build.ps1        # 安装依赖 + 打包
powershell -NoProfile -ExecutionPolicy Bypass -File packaging\build.ps1 -RunTests   # 先跑测试再打包
```

或直接双击 `packaging\build.bat`。脚本内部执行等价于：

```powershell
python -m pip install -r requirements.txt
python -m pip install -r requirements-build.txt
python -m PyInstaller --clean --noconfirm packaging/diary.spec
```

**产物**：`diary-app/dist/DiaryJournal/DiaryJournal.exe` + `diary-app/dist/DiaryJournal/_internal/`（onedir，约 131 MB）。
发布时把整个 `DiaryJournal/` 目录打成 zip（如 `DiaryJournal-1.0.0-win64.zip`）。**不要**只分发 exe，`_internal/` 必须随行。

**版本号**：唯一来源 `packaging/version.txt`（VERSIONINFO），发布前同步改 `filevers / prodvers / FileVersion / ProductVersion` 四处。

**已验证版本（构建机固化）**：

| 组件 | 版本 |
|---|---|
| Python | 3.13.14 |
| PyInstaller | 6.22.3（`requirements-build.txt`） |
| PySide6 | 6.12.1 |
| GitPython | 3.2.1 |
| PyGithub | 2.10.0 |
| keyring | 25.7.0（Windows 后端，依赖 pywin32-ctypes 0.2.3） |
| python-frontmatter | 1.3.0（PyYAML 6.0.4） |
| Jinja2 | 3.1.6 |
| pytest | 9.2.0（仅开发/测试，打包排除） |

## 2. 安装 / 升级 / 卸载

- **安装**：解压 zip 到任意**可写**目录（不要放在 `C:\Program Files` 或 OneDrive 同步目录），双击 `DiaryJournal.exe`。无需安装 Python。
- **升级**：解压新版**覆盖程序目录**（`DiaryJournal.exe` + `_internal/`）。用户数据在数据根（见 §3），与程序目录分离，不受影响。旧版配置若含已作废字段（`artifact_dir`）会在首次启动时自动迁移并写回（`config_version` 2）。
- **卸载**：删除程序目录即可；如需彻底清除，再删除数据根「文档\MyJournal」与 Windows 凭据管理器中 `DiaryJournal/default` 条目。
- **外部依赖**：同步功能需要 [Git for Windows](https://git-scm.com/download/win)。未安装时应用仍可本地使用，状态栏提示「未检测到 Git，同步功能不可用」。
- **未签名预期**：首次运行 SmartScreen 会提示「已保护你的电脑」→ 点「更多信息」→「仍要运行」；杀软可能拦截，请「恢复 + 信任」。正式发布建议 `signtool sign`（OV/EV 证书）。

## 3. 目录与路径规划

```
程序目录（只读，升级时整体覆盖）
D:\Apps\DiaryJournal\
├── DiaryJournal.exe
└── _internal\                       Qt 运行时、Python、resources\templates\*.md.j2（内置模板）

用户数据目录（可写，独立 git 仓库；备份 = 复制整个文件夹）
文档\MyJournal\                      ← data_root；可用环境变量 DIARY_ROOT 覆盖
├── config.toml                      配置（扁平键；token 绝不在此）
├── .pending.json                    待同步队列（不入库）
├── .sync-conflicts.log              pull-rebase 冲突日志（不入库）
├── diary\YYYY-MM-DD.md              日记（一天一文件）
├── study\YYYY-MM-DD.md              学习日志
├── study\attachments\YYYY-MM-DD\    学习产物附件（≤50MB/文件）
├── templates\diary.md.j2 / study.md.j2   用户模板（首启从包内复制，可编辑）
└── .backup\                         本地备份（每日期最近 5 份，不入库）

系统
Windows 凭据管理器                   service=DiaryJournal, user=default → GitHub PAT
```

**硬约束**：程序永不写安装目录；配置不用 `%APPDATA%`（拍板：随数据仓库备份）；路径/编码/日期取值一律经 `core.paths.PathConventions`。

## 4. 首次运行引导（7 步，`main.py` 内联）

1. 单实例互斥 `CreateMutexW("DiaryJournal_SingleInstance")`；重复启动仅激活既有窗口。
2. 读 `data_root/config.toml`；缺失/损坏写默认值。
3. 建目录 `diary / study / study/attachments / templates / .backup`。
4. 复制包内 `resources/templates/*.md.j2` → `data_root/templates/`（已存在不覆盖）。
5. 检测 git（`find_git()`：常见安装路径 → `shutil.which`）；缺失仅本地模式。
6. 首次同步引导：弹「设置」填仓库地址 + PAT → PAT 写凭据管理器 → PyGithub「测试连接」（可跳过）。
7. 打开当天日记：存在 → 读取；不存在 → 用户模板（损坏回退内置默认）渲染一次并标脏。

## 5. 故障排查表

| 现象 | 原因 | 处置 |
|---|---|---|
| 双击闪退 / `Failed to execute script main` | 缺 DLL 或隐式导入缺失 | 用 `python -m PyInstaller --debug all --clean --noconfirm packaging/diary.spec` 重建定位；确认 `_internal\` 含 `python313.dll`、`VCRUNTIME140.dll`、`PySide6\plugins\platforms\qwindows.dll`；补 `hiddenimports` |
| 模板 FileNotFoundError，或配置写进程序目录 | 误用相对路径/`cwd()` 而非 `_MEIPASS` / `data_root` | 内置模板统一走 `PathConventions.builtin_templates_dir()`（onedir 下 `_MEIPASS` = `_internal`）；数据一律写 `data_root` |
| 状态栏「未检测到 Git，同步功能不可用」 | 未装 Git for Windows 或 PATH 未刷新 | 安装 Git；`find_git()` 已覆盖 `Program Files\Git` 等常见路径；本地编辑不受影响 |
| 提交报 `token_invalid` / 读不到 token | keyring 后端未打包、或 token 未写入凭据管理器 | 确认 spec 含 `hiddenimports: keyring.backends.Windows, win32ctypes.*`；重走「设置 → 保存令牌 → 测试连接」 |
| 杀软拦截 / 隔离 exe | 未签名、UPX 加壳、onefile 自解压行为 | 已采用 onedir + 禁 UPX + VERSIONINFO；正式签名；误报申诉；指导用户恢复隔离 |
| 提交报 `repo_missing`（已装 git、仓库存在） | 仓库地址无法解析 / 非 GitHub 地址 / token 账号与 owner 不一致 | 检查 `remote_url` 形如 `https://github.com/<owner>/<repo>.git`，不含用户名或 token |
| 提交报 `no_network` | 断网、代理、DNS | 恢复网络后点「提交到 GitHub」或重启应用自动补传（`.pending.json`） |
| 「已阻断提交：疑似敏感信息」 | 正文/附件含 PAT / 私钥等高置信特征 | 按提示行号删除敏感内容后重试；未入队、未推送 |

## 6. 同步语义速查

- 链路：`preflight → check_size(50MB) → 敏感扫描 → token 校验/远程仓确保 → init_repo → commit → pull --rebase → push`
- 本地为准：同路径多次提交 = 多个 commit，远端为最新，历史可回滚。
- `pull --rebase` 冲突：保留本地并写 `.sync-conflicts.log`；无法继续则 `rebase --abort` 后 `push --force-with-lease`（仅当前分支、带远端校验）。
- 失败原因五元组：`no_token / no_network / repo_missing / token_invalid / too_large`。前四者入队待补传（启动 / 手动 / 定时触发）；`too_large` 与敏感扫描阻断不入队。
- 入队时机：diary 仅「提交到 GitHub」按钮触发；study 走三选一附件流程，附件与 `study.md` 同一 commit。
- 定时自动提交：应用内 QTimer，到 `auto_commit_time` 提交当天已存在的日记与学习日志（无附件）；关机/未运行时不触发，下次启动由补传兜底（未采用 Windows 计划任务：需额外注册表/权限，且与单实例互斥冲突）。

## 7. 测试

```powershell
cd diary-app
python -m pytest -q
```

覆盖：模板白名单/回退（源4 7 条）、storage 编辑语义与备份、config 扁平键与迁移、pending 队列、附件收集/两段式复制/段落幂等、敏感扫描、sync 五元组映射（打桩）、**真实 git 集成**（本地 bare 仓库：同日两次提交、跨机冲突保留本地）。

## 8. 发布清单

- [ ] `DiaryJournal-1.0.0-win64.zip`（整个 `DiaryJournal/` 目录）
- [ ] `安装说明.txt`（`packaging/安装说明.txt`）
- [ ] 可选：Inno Setup `setup.exe`；Git for Windows 安装包
- [ ] `version.txt` 四处版本号已 bump；`python -m pytest -q` 全绿；干净机器双击验证
