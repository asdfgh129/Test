# free-nodes-collect 定时 dispatch — 执行记忆

## 2026-12-01 21:06 (首次记录)
- 结果：**未能触发**（环境路径失效，非脚本逻辑失败）
- 原因：
  1. `C:\Users\bemin\.workbuddy\binaries\python\versions\3.13.12\python.exe` 不存在（`versions/` 下仅有 `.locks/` 和 `current`）
  2. `C:\Users\bemin\WorkBuddy\Test\free-nodes\src\ci_dispatch.py` 不存在，`free-nodes/src/` 为空目录；全工作区 glob `**/ci_dispatch*.py` 无结果
- 处理：按规则未重试、未改用其它通道采集、未改动任何文件
- 待办：需用户恢复 python 运行时与 ci_dispatch.py（或提供新路径），否则本定时任务会持续失败；22:00 主窗口按设计兜底

## 已知背景（沿用既定结论，勿再排查）
- 仓库 cron 被 GitHub 稳定延迟 5~9 小时，13:05Z/13:20Z 实际落在 18:20Z~22:19Z 启动，cron 路径不可依赖
- 改为北京时间 21:05 用 workflow_dispatch 主动触发；api.github.com 直连可用，无需代理
- 单次采集约 9~11 分钟；退出码 0=已触发，1/2=触发失败（只报首行原因），60 秒内查不到 run id 视为成功排队
