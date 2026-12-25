# Windows Desktop Portfolio

![Windows Desktop Portfolio: a picture of the project above a band with its logo, its name and windows.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Windows-Simulaing-System-GUI/images/banner.jpg)

A portfolio site that opens as a Windows 10 style desktop. Instead of scrolling through sections, visitors unlock a lock screen, use a start menu and taskbar, and open draggable windows. Each "application" shows part of the portfolio (about me, education, projects, skills, resume, contact) or a small working tool (a rich-text editor, a spreadsheet, a mail form).

It is an ordinary React single-page app; the operating system is only the interface metaphor. It is not affiliated with Microsoft.

**Live demo:** https://windows.dawidolko.pl

## Credits

This repository is an adaptation of [Portfolio_OS_Theme](https://github.com/srinibasbiswal/Portfolio_OS_Theme) by [Srinibas Biswal](https://github.com/srinibasbiswal), released under the MIT licence. The [LICENSE](https://github.com/dawidolko/Windows-Simulaing-System-GUI/blob/main/LICENSE) keeps both notices: Copyright (c) 2020 Srinibas Biswal and Copyright (c) 2024 Dawid Olko.

According to [`CREDITS.md`](https://github.com/dawidolko/Windows-Simulaing-System-GUI/blob/main/CREDITS.md) and the commit history, this fork:

- replaced the profile content and CV with Dawid Olko's own
- adapted the styling and applications
- dropped the Fabric icon fonts and draws interface icons from Fluent UI System Icons paths (`src/fluentIcons.js`)
- added an accessibility panel, reduced-motion support, a canonical URL, `sitemap.xml`, a generated `404.html` and a PWA service worker

## Features

- Lock screen, sign-in, shutdown and a "blue screen" 404 view, switched by Redux system state
- Desktop with icons, right-click context menu, start menu, taskbar, clock, calendar overlay and action center
- Draggable windows (`react-draggable`)
- Apps: About Me (with Education, Projects, Skills, Resume, Contact Me tabs), VSCode, JIO Saavn, Chrome, Mail, Word (Quill editor), Spreadsheet, Settings (background)
- Mail, Word and Spreadsheet are lazy-loaded
- Contact form that sends through EmailJS from the browser
- Installable as a PWA (`public/pwa.js`, `public/sw.js`)

![Windows Desktop Portfolio on a desktop screen](https://raw.githubusercontent.com/dawidolko/Windows-Simulaing-System-GUI/main/docs/readme/desktop.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/Windows-Simulaing-System-GUI/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | React 17, Create React App (`react-scripts` 5) |
| State / routing | Redux 4, React Redux 7, React Router 5 |
| UI | Fluent UI React 8, UIkit 3, Sass |
| Windows and menus | `react-draggable`, `react-contexify` |
| Apps | Quill / `react-quilljs`, `react-spreadsheet`, `react-calendar` |
| Time | `moment-timezone`, `react-moment`, `react-live-clock` |
| Email | `emailjs-com` |
| Tests | Testing Library (React, jest-dom, user-event) |

## Related projects

Four desktop-simulator portfolios share this idea, each on a different stack: Windows (this repo), [Ubuntu](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI), [macOS](https://github.com/dawidolko/Macos-Simulaing-System-GUI) and [Deepin Linux](https://github.com/dawidolko/Linux-Simulaing-System-GUI).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
