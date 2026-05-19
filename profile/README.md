# ahmadsonji-apps

Public apps and tools by [AhmadSONJI](https://github.com/ahmad1508) — blog: [ahmadsonji.fr](https://ahmadsonji.fr).

## Apps

### [pentest-doc](https://github.com/ahmadsonji-apps/pentest-doc) · live: [pentest-doc.ahmadsonji.fr](https://pentest-doc.ahmadsonji.fr:16443)

Filter-driven knowledge base of Active Directory attacks. Tell it what you observe in your environment (creds, signing posture, delegation rights, unpatched OS...) and it surfaces the attacks that actually fit, with copy-ready commands and references to HackTricks / PayloadsAllTheThings / vendor docs / MITRE.

Next.js 14 (static export) + Tailwind. No telemetry, runs offline.

### [pentest-scanning-tool](https://github.com/ahmadsonji-apps/pentest-scanning-tool)

BlackBox pentesting scanner. Flask + a pile of recon modules, served behind nginx with strict IP allowlisting.

## Notes

- Both apps deploy through GitHub Actions on a self-hosted runner.
- For authorized testing only.
