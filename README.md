# VPN 节点测试 / VPN Node Tester

**在线测试 / Live demo: https://6699wuo.yzz.me/**

挂上 VPN 后打开页面，测试当前代理节点的出口 IP、所在地、运营商、机房/家宽类型、IP 纯净度、延迟与网速，以及常用网站连通性和 WebRTC/IPv6/时区泄漏。

Open the page while your VPN is on to test the current node's exit IP, location, ISP, hosting/residential type, IP purity score, latency and speed, plus reachability of common sites and WebRTC/IPv6/timezone leaks.

## 使用 / Usage

直接用浏览器打开 `index.html` 即可，无需构建、无需后端。所有检测都在浏览器里走当前连接实测，测速约耗 20–60MB 流量。

Just open `index.html` in a browser. No build step, no backend. All checks run in the browser over your current connection; the speed test uses roughly 20–60MB of data.

## 说明 / Notes

- 纯净度分由多个公开 IP 数据库交叉估算，仅供参考。
- Purity score is an estimate cross-checked from several public IP databases, for reference only.

## 帮忙测试 / Help test

欢迎挂不同地区的 VPN 节点帮忙测试：页面卡不卡、检测准不准、哪些接口失败。请把节点地区、浏览器、延迟/网速结果和遇到的问题发到 Issues，我们会根据反馈持续优化。注意不要贴出你的真实 IP 和账号信息。

Help wanted: test with VPN nodes in different regions — is the page laggy, are results accurate, which checks fail? Please share node region, browser, latency/speed results and issues via Issues. Do not post your real IP or account details.

## 免责声明 / Disclaimer

本项目为 AI 制作，检测结果仅供参考，不保证准确性；请勿用于违法用途，使用风险自担。

This project was made by AI. Results are for reference only with no guarantee of accuracy; do not use for unlawful purposes, use at your own risk.

## License

MIT
