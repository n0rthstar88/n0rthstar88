# Hi, I'm James

I design, build and operate self-hosted infrastructure, and write the software that automates it. My work centers on HuffLabs, a homelab I run to production standards: Linux and Proxmox virtualization, ZFS storage, networking, identity and monitoring, with every change documented and reversible.

**Focus areas**
- **Infrastructure:** Proxmox VE, LXC, Docker, TrueNAS/ZFS, DNS, reverse proxies, Tailscale and Cloudflare
- **Reliability:** observability with Checkmk, change-based alerting, scheduled backups and recovery runbooks
- **Security:** single sign-on, least-privilege access, default-deny firewalls and secrets encrypted at rest
- **Software:** TypeScript, Python, Go and Bash, with automated tests and versioned releases
- **AI operations:** agents that triage and remediate incidents through allowlists and audited guardrails

🌐 [hufflabs.dev](https://hufflabs.dev) · 📫 [james@hufflabs.dev](mailto:james@hufflabs.dev)

## HuffLabs, my homelab

A self-hosted environment I designed, secured and run day to day.

| Area | What I run |
|---|---|
| Virtualization | Proxmox VE with LXC containers and VMs, Docker |
| Storage and backups | TrueNAS SCALE with ZFS, scheduled guest backups, encrypted restic backups |
| Networking | Self-hosted DNS with filtering, reverse proxy with TLS, Tailscale, Cloudflare Tunnels |
| Identity and security | Authentik single sign-on, role-based firewall rules, fail2ban, recurring security audits |
| Monitoring | Checkmk, plus a [Python watchdog](https://github.com/n0rthstar88/homelab-watchdog) I built that sends alerts and takes commands in Discord |
| AI agents | An [on-call agent](https://github.com/n0rthstar88/homelab-oncall-agent) for critical alerts: known problems get an allowlisted fix, and anything else goes to AI triage, limited by a gatekeeper that logs every command and rate-limits fixes |
| Automation | Python, Bash, Lua, Go, systemd |
| Operations | Runbooks, incident write-ups and disaster recovery documentation |

Almost all of it runs on one GMKtec M6 Ultra mini PC (Ryzen 5 7640HS, 64 GB DDR5) in a 22U rack. Nothing on my home network is open to the internet: public sites come in through Cloudflare Tunnels, and I reach everything else over Tailscale.

<a href="assets/homelab/rack.webp"><img src="assets/homelab/rack.webp" width="600" alt="Diagram of the 22U rack: the Cisco 2960-X going live next, open space, the mini PC, a planned second server and UPS, and the storage shelf"></a>

<a href="assets/homelab/m6.webp"><img src="assets/homelab/m6.webp" width="806" alt="Diagram of the mini PC: traffic enters through Cloudflare Tunnels or Tailscale, and inside Proxmox are network, storage, app and monitoring services"></a>

<a href="assets/homelab/proxmox-guests.webp"><img src="assets/homelab/proxmox-guests.webp" width="806" alt="Proxmox guest list: ten containers and two VMs, each tagged by role"></a>

<a href="assets/homelab/checkmk-dashboard.webp"><img src="assets/homelab/checkmk-dashboard.webp" width="806" alt="Checkmk dashboard with graphs for the host, key services and the router"></a>

<a href="assets/homelab/dns-dashboard.webp"><img src="assets/homelab/dns-dashboard.webp" width="806" alt="Technitium DNS dashboard: about a quarter of lookups blocked in one hour"></a>

**What's next:** bring the Cisco 2960-X online (its VLANs are already set up, so the work laptop and smart-home devices each get their own network), add a rack UPS, move the M6 to 2.5 GbE, and add a Dell R730 as a second node.

## Projects

- [Brigarr](https://github.com/n0rthstar88/brigarr): a self-hosted manager for my home media library on top of Sonarr, Radarr, Prowlarr, SABnzbd and Jellyfin, with every change previewed and backed up first (screenshots use example data)

  <a href="assets/projects/brigarr-review.webp"><img align="top" src="assets/projects/brigarr-review.webp" width="370" alt="Brigarr's setup wizard reviewing every folder and library it will add before applying, with example data"></a>
  <a href="assets/projects/brigarr-library.webp"><img align="top" src="assets/projects/brigarr-library.webp" width="370" alt="Brigarr's admin library sorted into Movies, Shows, Anime and Kids, with example titles"></a>

- [Homelab On-Call Agent](https://github.com/n0rthstar88/homelab-oncall-agent): self-healing monitoring for Proxmox and Checkmk, with AI triage behind a security gatekeeper

  <a href="assets/projects/oncall-triage.webp"><img align="top" src="assets/projects/oncall-triage.webp" width="480" alt="On-call agent triage report in Discord, with example host names"></a>

- [Homelab Watchdog](https://github.com/n0rthstar88/homelab-watchdog): security and availability monitor with change-based Discord alerts and commands, in plain Python

  <a href="assets/projects/watchdog-alert.webp"><img align="top" src="assets/projects/watchdog-alert.webp" width="420" alt="Watchdog alerts in Discord, with example host names and addresses"></a>
  <br><a href="assets/projects/watchdog-ping.webp"><img align="top" src="assets/projects/watchdog-ping.webp" width="760" alt="Watchdog answering a ping command in Discord"></a>

- [HuffLabs RO](https://github.com/n0rthstar88/hufflabs-ro): a private game server for friends, reachable only over Tailscale, with an invite-only sign-up site, Windows and Linux installers, and a self-updating launcher that verifies signed updates. In Go, tested on Linux and Windows in GitHub Actions, with versioned releases

  <a href="assets/projects/ro-launcher.webp"><img align="top" src="assets/projects/ro-launcher.webp" width="370" alt="HuffLabs RO launcher downloading an update"></a>
  <a href="assets/projects/ro-signup.webp"><img align="top" src="assets/projects/ro-signup.webp" width="370" alt="HuffLabs RO invite-only sign-up page"></a>

- [PeripheralHub](https://github.com/n0rthstar88/peripheralhub): GTK4 app for keyboard, mouse, display and battery settings on Linux

  <a href="assets/projects/peripheralhub-lighting.webp"><img align="top" src="assets/projects/peripheralhub-lighting.webp" width="370" alt="PeripheralHub keyboard lighting settings"></a>
  <a href="assets/projects/peripheralhub-dpi.webp"><img align="top" src="assets/projects/peripheralhub-dpi.webp" width="370" alt="PeripheralHub mouse DPI stages"></a>

- [Snap Layouts for Omarchy](https://github.com/n0rthstar88/omarchy-snap-layouts): drag a window to the top of the screen to pick a layout

  <a href="assets/projects/snap-picker.webp"><img align="top" src="assets/projects/snap-picker.webp" width="370" alt="Dragging a window to the top of the screen shows layout choices"></a>
  <a href="assets/projects/snap-snapped.webp"><img align="top" src="assets/projects/snap-snapped.webp" width="370" alt="Windows snapped into a three-pane layout"></a>

- [Firefox BiDi MCP](https://github.com/n0rthstar88/firefox-bidi-mcp): lets AI agents drive your everyday Firefox through its built-in WebDriver BiDi remote control, with no extension to sign and an installer that keeps phishing protection and the popup blocker on. In Node.js, with headless browser tests

- [Dark Magic](https://github.com/gravestench/dark-magic/pulls?q=is%3Apr+is%3Amerged+author%3An0rthstar88): 18 merged pull requests to an open-source Diablo II engine in Go and Lua

  <a href="assets/projects/darkmagic-code.webp"><img align="top" src="assets/projects/darkmagic-code.webp" width="370" alt="Dark Magic Lua code under the project's candle logo: kill experience scaled by level difference"></a>
  <a href="assets/projects/darkmagic-prs.webp"><img align="top" src="assets/projects/darkmagic-prs.webp" width="370" alt="18 merged pull requests in the Dark Magic repository, each passing CI"></a>

