# Product Requirements Document (PRD)

## Project Name

Vue Shadcn Chat Components (Open Source NPM Package)

## Overview

The project is an open-source NPM package that provides a collection of composite Vue + Shadcn components designed specifically for building AI chat applications. These components aim to help developers quickly build interfaces similar to ChatGPT, Claude, or other chat-based AI applications, with high-quality UI and easy integration.

In addition to the package, the project includes a static website (landing + documentation) that showcases the available components, usage examples, and guides.

---

## Goals

- Provide an NPM package with ready-to-use Vue + Shadcn chat components.
- Make it simple to build AI chat interfaces (ChatGPT-like UIs).
- Ensure extensibility so developers can customize and extend components easily.
- Provide a landing + documentation site to showcase and explain usage.
- Deliver prebuilt light/dark themes with customization options for each component.
- Provide clear README with installation, usage, development setup, and publishing instructions.

---

## Key Features

### Component Library (NPM Package)

1. **Chat Container**

   - Main layout container for chat apps.
   - Handles responsive design.
   - Supports light/dark mode (prebuilt themes).
   - Customization options via props and Tailwind classes.

2. **Message Bubble**

   - User and AI message styles.
   - Variants: text, markdown, code block, image.
   - Copy-to-clipboard support for code.
   - Themed styles (light/dark, customizable).

3. **Message List**

   - Scrollable list container.
   - Auto-scroll to latest message.
   - Virtualized rendering for large chats.

4. **Message Input**

   - Textarea with autosize.
   - Support for slash commands (/search, /clear).
   - Attachment support (images, files).
   - Send button + keyboard shortcuts.

5. **Chat Header**

   - Title, subtitle, and status indicators (online, typing).
   - Optional action buttons (settings, clear chat, export).

6. **Chat Sidebar**

   - For history, conversations, or agent selection.
   - Collapsible.
   - Included in MVP for ChatGPT-like UI completeness.

7. **Typing Indicator**

   - Animated dots.
   - Configurable avatar support.

8. **System/Notification Messages**

   - Inline notifications (e.g., "Conversation started", "Model switched").

9. **Avatars**

   - User and AI avatars with customization options.

10. **Composite Example Layouts**

- Pre-built ChatGPT-like layout: Sidebar + chat view template.

### Documentation & Website

- **Landing Page**

  - Overview of the project.
  - Quick install guide.
  - Showcase with vue components.
  - Landing page website should be in Vue to use the same vue components we offer.

- **Documentation**

  - Component usage examples (Vue + Shadcn code snippets).
  - Theming & customization guide (prebuilt + custom options).
  - Best practices for AI chat UX.
  - API reference for each component.
  - FAQ & Troubleshooting.

- **Examples**

  - Static code examples only (no interactive playground initially).
  - Example ChatGPT-like app implementation.

- **README.md Requirements**
  - **Installation Guide** with NPM/Yarn/PNPM commands.
  - **Basic Usage** examples (importing and using components).
  - **Theming instructions** (light/dark + customization).
  - **Development Setup** (how to clone, install deps, run dev server).
  - **Publishing Instructions** (how to build and publish package to NPM).

---

## Tech Stack

- **Framework:** Vue 3
- **Styling:** Tailwind CSS (via Shadcn components)
- **Package Management:** NPM + Vite build
- **Docs/Landing:** VitePress (Markdown-based)

---

## Deliverables

1. NPM package: `@MaestroError/vue-shadcn-chat-components`
2. Component library with docs and examples.
3. Static website with landing + documentation.
4. Complete README.md with install, usage, dev setup, and publish instructions.

---

## Repo Structure Recommendation

- **Monorepo Approach (Preferred):**

  - Use a monorepo with package + docs in separate workspaces.
  - Ensures single source of truth.
  - Keep docs dependencies isolated from package by using `pnpm`/`yarn workspaces`.
  - Consumers installing the NPM package will **not** download docs/website dependencies, since only the published package content is included in the NPM distribution.

- **Why Not Separate Repos?**
  - While cleaner, it adds maintenance overhead.
  - Monorepo ensures easier cross-references, shared config, and CI/CD pipeline management.

---

## Roadmap

- **MVP (v0.1.0)**

  - Full ChatGPT UI components: Chat Container, Message Bubble, Message List, Message Input, Sidebar, Header, Avatars, Typing Indicator, System Messages.
  - Prebuilt light/dark themes with customization options.
  - Basic docs site (installation + usage + examples).
  - README.md with install, usage, dev setup, and publish instructions.

- **v0.2.0**

  - Composite layouts (ChatGPT clone example).
  - Expand documentation with best practices.

- **v0.3.0**

  - Additional utilities and enhancements.
  - More theme variations.

- **v1.0.0**
  - Polished release with full docs + landing.
  - Community contributions & templates.

---

## Success Metrics

- NPM downloads per month.
- GitHub stars and contributors.
- Adoption by AI projects (tracked by mentions or showcases).
- Positive feedback from developers (issues, PRs, discussions).

---

## License

- MIT License (open-source friendly).
