# 野鸭寻乡记 V1.01版（修复版）

白猫HTML / CCW 导出的单文件项目，因单文件超过 GitHub 100 MB 限制，已拆分为分片：

- `index.html` — 页面外壳 + 加载器
- `runtime.js` — 原内联运行时（等价于原 data URI 脚本）
- `data/p1.bin … p6.bin` — 项目 JSON 的 6 个连续分片，页面启动时按序取回并拼成完整配置

访问：https://ac-xiaotian.github.io/yeyaxunxiangji_for_ccw/
