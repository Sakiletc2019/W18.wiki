# 🐞 Known Issues & Roadblocks — W18 TypeScript Execution Engine

The W18 TypeScript Execution Engine is currently under active development. While the core functionality is in place for both the Deno-based version and the native Chromium-integrated version, a few known issues remain.

---

## ❗️ Current Issues (Deno-based TS Version)

- 🔸 **Limited Browser Support**  
  The Deno-based engine works only in CLI environments — browsers do not natively support execution via Deno.

- 🔸 **Memory Consumption**  
  Execution of large TypeScript files may result in higher memory usage due to lack of JIT optimization.

- 🔸 **File-based Imports Only**  
  Deno's permission system restricts dynamic runtime imports from arbitrary URLs without explicit flags.

---

## ❗️ Current Issues (C++ Chromium Integration)

- 🔸 **Incomplete Module Resolution**  
  `import` and `export` statements within `<script type="ts">` blocks are not fully resolved yet.

- 🔸 **DOM Integration Delay**  
  TypeScript DOM operations run asynchronously due to parser delay between HTML and W18 runtime.

- 🔸 **DevTools Debugging**  
  Currently, TypeScript stack traces do not show up properly in Chrome DevTools while using W18.

- 🔸 **Unsupported Advanced TS Features**  
  Some advanced features like:
  - Decorators
  - Abstract classes
  - Namespaces  
  are partially supported or under testing.

- 🔸 **Security & Sandboxing**  
  Native execution in Chromium requires secure sandboxing. Isolation from window/global scope is still being evaluated.

---

## 🧩 Solved Issues

- ✅ Basic TS parsing in Chromium using C++
- ✅ Execution of primitive and function-based TS inside browser
- ✅ Script type detection via `<script type="ts">` and `<script type="typescript">`
- ✅ Working bytecode interpreter in C++ version of W18

---

## 🔄 In Progress

- [ ] `import`/`export` resolution in browser
- [ ] Full stack trace integration in DevTools
- [ ] Type checking and TS diagnostics in real-time
- [ ] Support for `tsconfig.json` browser override
- [ ] Native JSX/TSX support

---

## 💬 Suggestions / Contribution

If you have ideas, suggestions, or want to contribute fixes:

- Open an [issue](https://github.com/your-username/w18-typescript-execution-engine/issues)
- Submit a Pull Request
- Contact Sakil Akhtar via GitHub Discussions

---

_Last Updated: 18 May 2025 — 2:00 PM IST_  
_Maintained by: Sakil Akhtar_
