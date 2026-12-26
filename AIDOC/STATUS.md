# 项目状态 — Godot 源码研究（D:\github\godot）

最后更新：2026-12-26 16:35（由 DeepSeek 更新）
本文件是《AIDOC 项目进度与目标跟踪规程》在本目录的入口，规程正文见 `D:\github\offline_renderer\AIDOC\README.md`。

## 一句话定位

阅读与理解 Godot 4.9 dev 源码（`master`，提交 `1d0a6fe`）；曾评估"剥离渲染管线"，已改为独立渲染器项目并迁出。

## 当前里程碑

无进行中的里程碑（按需启动）。

关联项目 **offline_renderer** 继续推进中，进度不在本文件维护：见 `D:\github\offline_renderer\AIDOC\STATUS.md`（2026-12-26：M2 进行中，T-101/T-102/T-103 已完成，Next up T-104 glTF 场景加载）。

## 已完成（均已验证）

| 日期 | 事项 | 验证方式与结果 |
|---|---|---|
| 2026-12-26 | 源码架构阅读指南 `architecture/GODOT_ARCHITECTURE_GUIDE.md` | 五个子系统分析经源码核对后整合 |
| 2026-12-26 | 渲染管线剥离设计 + P0 验证 | `tests/servers/rendering/test_rendering_device_headless.cpp` 通过（1 用例 18 断言），结果见设计文档 9.1 节 |

## 进行中

无。

## 下一项（Next up）

无预设任务。可选方向：若回到 Godot 方向，可继续剥离设计的 P1；否则本目录仅作参考资料维护。

## 构建与验证（Godot）

```
cd D:\github\godot
C:\Users\caizheng.huang\AppData\Local\Programs\Python\Python312\Scripts\scons.exe platform=windows target=template_debug tests=yes accesskit=no d3d12=no -j16
bin\godot.windows.template_debug.x86_64.console.exe --test --test-case="[RenderingDevice]*"
```

预期：构建退出码 0；测试输出 `test cases: 1 | 1 passed`。环境细节见 `D:\github\offline_renderer\AIDOC\howto\ENVIRONMENT.md`，Godot 构建另需 Python 模块 `zstandard`。

## 阻塞 / 风险

- 无阻塞。
- `AIDOC/` 已在分支 **`godot_mine`** 纳入版本管理（首个 AIDOC 提交 `a38fbad06e`，其后有本次交接更新）；该分支本地领先 `origin/godot_mine`，需在 GitHub Desktop 推送。Godot 源码（`master` = `1d0a6fe`）未改动。
- `CODELY.md`、`tests/servers/rendering/test_rendering_device_headless.cpp` 仍未跟踪；`.codely-cli/` 在 `.git/info/exclude` 中。换机时请整盘拷贝 `D:\github\godot` 或另行保留未跟踪文件。

## 本次未验证事项

无。
