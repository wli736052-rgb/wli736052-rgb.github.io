# 车安 · 电动车防盗终端 · 实时看板

电动车防盗终端的实时监控看板（静态版）。

- 数据链路：MPU6500 → I2C → EG800Z → 4G Cat.1 → MQTT
- 页面通过 MQTT over WebSocket 直连公共 broker（浏览器端订阅，无需后端）
- 部署方式：GitHub Pages

## 本地预览

直接用浏览器打开 `index.html` 即可（或使用任意静态文件服务器）。
