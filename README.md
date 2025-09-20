# 🎸 Guitar Store - Vue 3 + Vite Project

This is a practice project developed with **Vue 3** and **Vite**, which simulates a guitar sales page.
The objective is to **learn Vue step by step**, applying best practices and exploring different components and features of the framework.

---

## 🚀 Technologies used

- [Vue 3](https://vuejs.org/) with `<script setup>`
- [Vite](https://vitejs.dev/) for rapid development
- [JavaScript ES6+](https://developer.mozilla.org/es/docs/Web/JavaScript)
- [CSS3](https://developer.mozilla.org/es/docs/Web/CSS) with simple styles (Tailwind can be integrated in the future)

---

## ✨ Implemented Features

- Dynamic list of guitars from a local database (`db.js`).
- Reusable components in Vue (`GuitarraCard`, `Header`, `Footer`, etc.).
- **Props** for passing data between parent and child components.
- **Events** for user interaction (e.g., deleting guitars with a button).
- State management with `ref` and Vue reactivity.
- Best practices for code and folder organization.

---

## 📂 Basic project structure

src/
├─ assets/ # Imágenes y recursos
├─ components/ # Componentes de Vue
│ ├─ GuitarraCard.vue
│ ├─ Header.vue
│ └─ Footer.vue
├─ data/ # Datos simulados (db.js)
├─ App.vue # Componente raíz
└─ main.js # Punto de entrada de la app

---

## 🎯 Learning Objectives

- Understand how Vue's **virtual DOM** works.
- Practice using **props** and **emit**.
- Implement dynamic rendering logic with `v-for` and `v-if`.
- Manage reactive state with `ref` and `reactive`.
- Follow a clear and scalable structure in Vue projects.

---

## 🛠️ Installation and Use

```bash
# Install dependencies
npm install

# Run in development mode
npm run dev

# Generate production version
npm run build
```
