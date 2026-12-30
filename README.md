# Linux App Icon Designer (Agent Skill)

An open-source [Agent Skill](https://agentskills.io) that teaches AI coding agents how to design, critique, and package Linux desktop app icons following official guidelines for **GNOME (Adwaita)**, **KDE Plasma (Breeze)**, **elementary OS**, **Ubuntu (Yaru/Suru)**, and the **freedesktop.org Icon Theme Specification**.

## Install

Clone directly into your agent's skills directory:

### Claude Code
```bash
# Global (all projects)
git clone [https://github.com/shrey457/linux-app-icon-designer.git](https://github.com/shrey457/linux-app-icon-designer.git) ~/.claude/skills/linux-app-icon-designer

# Project-local
git clone [https://github.com/shrey457/linux-app-icon-designer.git](https://github.com/shrey457/linux-app-icon-designer.git) .claude/skills/linux-app-icon-designer
```

### OpenAI Codex / OpenCode / Antigravity
```bash
# Global (all projects)
git clone [https://github.com/shrey457/linux-app-icon-designer.git](https://github.com/shrey457/linux-app-icon-designer.git) ~/.agents/skills/linux-app-icon-designer

# Project-local
git clone [https://github.com/shrey457/linux-app-icon-designer.git](https://github.com/shrey457/linux-app-icon-designer.git) .agents/skills/linux-app-icon-designer
```

*(If a tool uses a custom skills folder, place the repo folder containing `SKILL.md` inside that directory. For web-based AI tools without local skills, copy the contents of `SKILL.md` directly into your project instructions or prompt.)*

## Usage Examples

- *"Design a 128x128 SVG app icon and 16x16 symbolic icon for a Linux Markdown editor targeting GNOME and Flathub."*
- *"Review my SVG app icon against elementary OS iconography guidelines and give me the Meson install rules."*
- *"Generate a freedesktop.org `hicolor` directory layout and `.desktop` file entry for `io.github.shrey457.MyApp`."*

## Official References

- [freedesktop.org Icon Theme Specification](https://specifications.freedesktop.org/icon-theme/latest)
- [GNOME App Icons HIG](https://developer.gnome.org/hig/guidelines/app-icons.html) & [UI Icons HIG](https://developer.gnome.org/hig/guidelines/ui-icons.html)
- [elementary OS Iconography HIG](https://docs.elementary.io/hig/reference/iconography), [Packaging Icons](https://docs.elementary.io/develop/writing-apps/our-first-app/icons), & [Brand Palette](https://elementary.io/brand)
- [Ubuntu Yaru / Suru Icon Creation Wiki](https://github.com/ubuntu/yaru/wiki/%234-Help-for-creating-yaru-icons)
- [KDE Breeze Icons](https://develop.kde.org/frameworks/breeze-icons/)

## License

Apache-2.0 — see [LICENSE](./LICENSE).