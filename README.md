# Insurance Tools（保险工具）

https://daninmontreal.github.io/insurance-tools/ （2026-12-27 从 mtl-tools 独立）
中英双语，语言与 mtl-tools 共享（同域名 localStorage `mtlToolsLang`）。版本号在首页底部。

- `index.html` — 保险主页（信息登记 / 房产查询 / 车辆评估 / 保单整理入口）
- `intake.html` + `licence.js` + `vin.js` — 客户资料表（驾照 OCR、VIN 解码，本地处理）
- `policy-organizer.html` / `policy-formatter.html` — 保单续保整理 / 格式化（本地处理）
- `eval.html` + `eval-data.json` — 车辆保险评估（IBC 风险指数）
- `libs/` — Tesseract OCR 引擎与语言包、xlsx 解析库
- `tools/update_eval_data.py` + `.github/workflows/update-eval-data.yml` — 每月 1 号自动更新 IBC 数据到 `eval-data.json`
