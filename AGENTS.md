## 📖 Project Context
- **Project:** Vue Shadcn Chat Components (`@MaestroError/vue-shadcn-chat-components`)
- **Reference PRD:** [`./PRD.md`](./PRD.md)
- **Logging:** After important change (new component, big fix, docs update), append an entry in [`./LOG.md`](./LOG.md) with details, timestamp, and context as `<log-example>` defined in [`./LOG.md`](./LOG.md).

---

## 🏗 Build Instructions

### Install
```bash
npm install
```

### Build Package
```bash
npm run build
# outputs ESM + CJS + Types
```
- Ensure `dist/` contains tree-shakeable ESM modules.
- Ensure package structure to be installable from npm as well as accessible via CDN
- `package.json` must include correct `main`, `module`, and `types`.

### Dev Server
```bash
npm run dev
```
- Runs component library in dev mode.
- Uses Vite.

### Docs Website
```bash
npm run docs:dev   # local development of VitePress site
npm run docs:build # build static docs site
```
- Docs live in `docs/` workspace.
- Keep docs dependencies isolated from published package.

---

## 🧪 Testing
- All components should have basic tests:
  - **Unit Tests:** Vue Test Utils / Vitest.
  - **Snapshot Tests:** for rendered output.
- Run tests with:
```bash
npm run test
```
- CI should fail if tests or builds break.

---

## 📦 NPM Publishing
1. Increment version using SemVer (`patch`, `minor`, or `major`).
   ```bash
   npm version patch
   ```
2. Build package.
   ```bash
   npm run build
   ```
3. Publish only package workspace (not docs):
   ```bash
   npm publish --access public
   ```

---

## 📝 Coding Conventions

### Components
- Written in **Vue 3 (SFC)** with `<script setup>`.
- Styled using **Tailwind (Shadcn conventions)**.
- Must support both **light and dark themes**.
- Props should be typed with **TypeScript**.

### Naming
- Use **PascalCase** for components.
- Use **kebab-case** for file names.
- Example: `MessageBubble.vue` → `<MessageBubble />`.

### Imports
```ts
import { MessageBubble } from "@MaestroError/vue-shadcn-chat-components";
```
- Ensure tree-shakeable exports from `index.ts`.

---

##  Checklist
- [ ] Review [`./PRD.md`](./PRD.md).
- [ ] Implement change in the correct workspace.
- [ ] Run build + tests locally.
- [ ] Ensure typings + exports are correct.
- [ ] If usage changed, update or add docs in Readme.md.
- [ ] If change is big or important, Log the change in [`./LOG.md`](./LOG.md).
- [ ] Commit with a proper conventional message.

