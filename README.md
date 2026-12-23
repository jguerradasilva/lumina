<div align="center">

# 🌞 Lumina

### An accessible productivity platform for inclusive focus and task management

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vitest](https://img.shields.io/badge/Vitest-4-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

*An accessibility-first web application for tasks, focus mode, and Pomodoro routines.*

[About](#-about) • [Features](#-features) • [Installation](#-installation-and-setup) • [Accessibility](#-accessibility) • [Technology](#technology-stack)

</div>

---

## 📖 About

Lumina was created for the FIAP Inclusive Hackathon. It focuses on productivity and inclusive design for neurodiverse users, including people with ADHD and autism, through task management, focus tools, and keyboard-accessible interactions.

## ✨ Features

- 🗂️ Task board with columns and cards
- ⏰ Pomodoro timer and focus mode
- ⌨️ Keyboard navigation across primary flows
- ♿ ARIA labels, semantic controls, and accessible overlays
- 🎨 High-contrast, dark-mode, and font-size settings
- 📱 Responsive interface
- 🧪 Unit testing, linting, and type checking

## 🚀 Installation and Setup

### ✅ Prerequisites

- Node.js 18 or 20
- npm 10+

### ⚙️ Initial Setup

```bash
git clone https://github.com/jguerradasilva/lumina.git
cd lumina/lumina-work
npm install
npm start
```

Open [http://localhost:4200](http://localhost:4200).

## 📁 Project Structure

```text
lumina/
└── lumina-work/
    ├── src/
    │   └── app/
    │       ├── presentation/
    │       ├── domain/
    │       ├── model/
    │       └── services/
    ├── angular.json
    ├── package.json
    └── README.md
```

## ♿ Accessibility

Lumina is designed with inclusive interaction in mind:

- Keyboard support for buttons, panels, modals, and core workflows
- ARIA labels and meaningful control semantics
- High-contrast and dark-mode options
- Configurable font size
- Responsive layouts for a range of devices

<a id="technology-stack"></a>

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Angular 21 | Web application framework |
| TypeScript | Type-safe application logic |
| Angular Material | UI components |
| SCSS | Styling |
| Vitest | Unit testing |
| ESLint and Prettier | Code quality and formatting |

## 💻 Development

```bash
npm start
npm test
npm run lint
npm run lint:fix
npm run typecheck
npm run build
```

## 📚 Documentation and Resources

- [Angular Documentation](https://angular.dev/)
- [Angular Accessibility](https://angular.dev/best-practices/a11y)
- [Vitest Documentation](https://vitest.dev/)

## 🤝 Contributing

Contributions are welcome. Please preserve keyboard access and run the relevant tests, linting, and type checks before opening a pull request.

## 📄 License

No license has been specified yet. All rights are reserved unless the repository owner adds a license file.

## 👤 Author

**Developed by:** [@jguerradasilva](https://github.com/jguerradasilva)

- LinkedIn: [jguerradasilva](https://www.linkedin.com/in/jguerradasilva/)
- GitHub: [@jguerradasilva](https://github.com/jguerradasilva)

## 📊 Project Status

![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Accessibility-purple?style=flat-square)

<div align="center">

### ⭐ If this project was useful, consider giving it a star!

**Version:** Current | **Last Update:** December 2026

</div>