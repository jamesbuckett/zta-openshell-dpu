# ZTA OpenShell DPU

[![License](https://img.shields.io/github/license/jamesbuckett/zta-openshell-dpu)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/jamesbuckett/zta-openshell-dpu?style=social)](https://github.com/jamesbuckett/zta-openshell-dpu/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/jamesbuckett/zta-openshell-dpu)](https://github.com/jamesbuckett/zta-openshell-dpu/commits)
[![Open issues](https://img.shields.io/github/issues/jamesbuckett/zta-openshell-dpu)](https://github.com/jamesbuckett/zta-openshell-dpu/issues)

> How NVIDIA OpenShell and BlueField-4 DPUs enforce a hardware kill switch for rogue AI agents

## About

Explains, in one self-contained HTML page, how NVIDIA OpenShell contains autonomous AI agents in software with Landlock, seccomp and a policy-checked Supervisor, and how NVIDIA Sentry on BlueField-4 DPUs adds an out-of-band hardware kill switch that survives a compromised host. Written for infrastructure engineers, hosting operators and security architects who know containers, VMs and networks but are new to agent safety. Covers the threat model, both layers, a clickable six-stage kill-switch walkthrough drawn in CALM notation, a trust-domain comparison, deployment realities, a glossary and a six-question quiz. Sources every claim to NVIDIA's Open Agent Safety Platform launch of 28 September 2026, the OpenShell announcement at GTC in March 2026 and the OpenShell v0.1.14 documentation, and labels NVIDIA's own claims as such.

## Usage

Open the page directly in a browser; it has no build step and no dependencies beyond an optional Google Font.

```bash
git clone https://github.com/jamesbuckett/zta-openshell-dpu.git
cd zta-openshell-dpu
xdg-open index.html   # macOS: open index.html
```

Or serve it locally and browse to http://localhost:8000:

```bash
python3 -m http.server 8000
```

A hosted copy is at https://zta-openshell-dpu.vercel.app.

## Contributing

Issues and pull requests welcome. Please open an issue first to discuss substantial changes.

## License

[MIT](LICENSE) © 2026 James Buckett
