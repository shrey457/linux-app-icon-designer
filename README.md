# Linux App Icon Designer (Agent Skill)

I made this mostly for my own use while building Linux desktop apps (like [Acer Control Center](https://github.com/shrey457/Acer-Control-Center), [Clevo Fan Control](https://github.com/shrey457/Clevo-Fan-Control), and [Clevo Keyboard Backlight](https://github.com/shrey457/Clevo-Keyboard-Linux)), since I kept having to repeat the same icon layout, sizing, and packaging rules to AI coding agents. It's an open-source Agent Skill that teaches them how to design, critique, and package icons following the official guidelines for GNOME (Adwaita), KDE Plasma (Breeze), elementary OS, Ubuntu (Yaru/Suru), and the freedesktop.org Icon Theme Specification.

I'm keeping it public in case it's useful to anyone else building Linux apps.

## Install

Clone it directly into your agent's skills directory:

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

If your tool uses a custom skills folder, drop the repo folder containing `SKILL.md` inside it. For web-based AI tools that don't support local skills, copy the contents of `SKILL.md` straight into your project instructions or prompt.

## Usage Examples

* `"Design a 128x128 SVG app icon and 16x16 symbolic icon for a Linux Markdown editor targeting GNOME and Flathub."`
* `"Review my SVG app icon against elementary OS iconography guidelines and give me the Meson install rules."`
* `"Generate a freedesktop.org hicolor directory layout and .desktop file entry for io.github.shrey457.MyApp."`

## Official References

* freedesktop.org Icon Theme Specification
* GNOME App Icons HIG & UI Icons HIG
* elementary OS Iconography HIG, Packaging Icons, & Brand Palette
* Ubuntu Yaru / Suru Icon Creation Wiki
* KDE Breeze Icons

## License

Apache-2.0 — see [LICENSE](LICENSE).

## Author

Built by [Shreyash Chaturvedi (@shrey457)](https://github.com/shrey457).
