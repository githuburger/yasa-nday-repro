# YASA N-Day Vulnerability Reproduction Reports

本仓库汇总使用 [antgroup/YASA-Engine](https://github.com/antgroup/YASA-Engine) 对开源项目真实历史高危 CVE 漏洞进行静态污点追踪复现的实验报告、规则配置、SARIF 2.1.0 污点报告及实机运行截图（关联任务：`antgroup/YASA-Engine#57`）。

## 已完成复现列表

| CVE 编号 | 目标开源项目 | 语言 / 生态 | 漏洞类型 | 受影响版本 | 详细实验报告与 SARIF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CVE-2025-6514** | [`geelen/mcp-remote`](https://github.com/geelen/mcp-remote) | TypeScript / MCP SDK | OAuth 授权重定向命令注入 (CWE-78, CVSS 9.6) | `0.0.5 ~ 0.1.14` (`2a0665d`) | [CVE-2025-6514/README.md](./CVE-2025-6514/README.md) · [report.sarif](./CVE-2025-6514/report.sarif) |
| **CVE-2026-0755** | [`jamubc/gemini-mcp-tool`](https://github.com/jamubc/gemini-mcp-tool) | TypeScript / MCP SDK | 跨模块 `spawn` 命令注入与文件越权读取 (CWE-78) | `<= 1.1.5` (`8a5bc91`) | [CVE-2026-0755/README.md](./CVE-2026-0755/README.md) · [report.sarif](./CVE-2026-0755/report.sarif) |
| **CVE-2025-49596** | [`modelcontextprotocol/inspector`](https://github.com/modelcontextprotocol/inspector) | TypeScript / Express / MCP SDK | 本地代理未授权跨域命令注入 (CWE-78 / CWE-306, CVSS 9.4) | `< 0.14.1` (`03edbb01`) | [CVE-2025-49596/README.md](./CVE-2025-49596/README.md) · [report.sarif](./CVE-2025-49596/report.sarif) |
