# Interactive Windows 11 desktop portfolio

A Windows 11 desktop rebuilt in plain HTML, CSS and JavaScript, without a framework. It presents my experience, education, skills and projects as native-feeling Windows apps.

**Live demo: [jalilhadjhabib.com/desktop/](https://jalilhadjhabib.com/desktop/)** · It also opens full screen from the "Proof" section of [jalilhadjhabib.com](https://jalilhadjhabib.com/).

## What it does

- Lock screen, sign-in and a desktop with Start menu, taskbar, search, notifications and quick settings.
- Windows you can open, move, resize, snap, minimize, maximize and close; apps open maximized.
- Fluent-style apps: About (Settings › System › About), Experience, Education & certifications, Skills and Portfolio (Microsoft Store library), Expertise (system tool), Contact (Outlook-like compose), résumé reader.
- Paint with a Windows 11 ribbon: pencil, brushes, shapes, fill, text, eraser, colour picker, selection, rotate and flip, undo/redo and PNG export.
- Terminal with commands, File Explorer, media players and Settings.
- English or French, light or dark theme, shared with the main portfolio.

## Architecture

Static HTML, CSS and JavaScript. Profile and project data live in one data file that both the desktop and the main portfolio read. A PHP endpoint with CSRF protection and rate limiting sends contact messages. GitHub Actions builds and deploys the site to a VPS.

## My role

I designed and built the desktop, its apps and its deployment, and I maintain its content.

## Desktop

<p align="center"><img src="assets/screens/start-desktop.webp" width="88%" alt="Windows 11 desktop with the Start menu open"></p>
<p align="center"><img src="assets/screens/about-desktop.webp" width="88%" alt="About app styled like Windows 11 Settings"></p>
<p align="center"><img src="assets/screens/chrome-desktop.webp" width="88%" alt="Chrome new tab with project tiles"></p>
<p align="center"><img src="assets/screens/terminal-desktop.webp" width="88%" alt="Terminal running winfetch"></p>
<p align="center"><img src="assets/screens/paint-desktop.webp" width="88%" alt="Paint with the Windows 11 ribbon"></p>
<p align="center"><img src="assets/screens/settings-desktop.webp" width="88%" alt="Settings, personalization page"></p>
<p align="center"><img src="assets/screens/about-dark-desktop.webp" width="88%" alt="About app in dark theme"></p>

## On mobile

<p align="center">
  <img src="assets/screens/lock-mobile.webp" width="30%" alt="Lock screen on mobile">
  <img src="assets/screens/start-mobile.webp" width="30%" alt="Start menu on mobile">
  <img src="assets/screens/projects-mobile.webp" width="30%" alt="Portfolio app on mobile">
</p>

<sub>Screenshots of the live site.</sub>

This repository is a public showcase: it documents the project and does not contain the application source code.
