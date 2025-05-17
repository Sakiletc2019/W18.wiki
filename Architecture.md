# 🧠 Architecture of W18 Engine

W18 is designed in modular layers that allow flexible execution of TypeScript code:

---

## 🌐 Phase 1: Deno-based TS Runtime

- Written in TypeScript
- Uses Deno 2.0 runtime for execution
- Suitable for CLI and testing

---

## ⚙️ Phase 2: C++ Core Engine

- Rewritten in C++ for performance and browser integration
- Engine interfaces with Chromium’s V8 and HTML parser
- Detects `<script type="ts">` and executes using W18

---

## 🧱 Module Breakdown

- **Lexer & Parser** – Parses TypeScript syntax
- **AST Builder** – Constructs abstract syntax tree
- **Bytecode Generator** – Converts AST to intermediate bytecode
- **VM** – Executes bytecode in native runtime
