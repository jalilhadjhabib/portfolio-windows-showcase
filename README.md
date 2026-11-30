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

## Screenshots

<img src="assets/showcase/about.jpg" alt="About app styled like Windows 11 Settings" width="720">

<img src="assets/showcase/experience.jpg" alt="Experience app with the current role and internships" width="720">

<img src="assets/showcase/projects.jpg" alt="Portfolio app styled like the Microsoft Store library" width="720">

<img src="assets/showcase/skills.jpg" alt="Skills app with category filters" width="720">

<img src="assets/showcase/contact.jpg" alt="Contact app styled like Outlook" width="720">

<img src="assets/showcase/paint.jpg" alt="Paint with the Windows 11 ribbon" width="720">

This repository is a public showcase: it documents the project and does not contain the application source code.
