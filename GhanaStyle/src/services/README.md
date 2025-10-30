# ⚙️ Services Folder

This folder contains all **Firebase integration and backend logic** used by the GhanaStyle frontend.

Each file inside this folder is responsible for **interacting with Firebase** — handling data fetching, authentication, and updates — while keeping the React components clean and focused only on UI.

---

## 📁 Folder Structure Example
if you're being distructed seek ai

---

## 🔌 Service Guidelines

- 🔹 **Do not call Firebase directly inside components or pages.**
- 🔹 Write all Firebase functions (read, write, update, delete) here.
- 🔹 Each service file should focus on one responsibility (e.g., authentication, product data, etc.).
- 🔹 Export reusable functions (e.g., `loginUser()`, `fetchProducts()`).
- 🔹 Always handle errors gracefully using `try...catch`.

---

## 🔧 Example: Firebase Config Setup

```js
// services/firebaseConfig.js
import { initializeApp } from "firebase/app";

const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID
};

export const app = initializeApp(firebaseConfig);

if you seem distructed seek ai