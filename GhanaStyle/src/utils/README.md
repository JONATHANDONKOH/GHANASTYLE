# 🧮 Utils Folder

This folder contains all **utility functions, constants, and reusable helpers** used across the GhanaStyle frontend.

These functions help keep your components and pages clean by moving small, repeated logic out of the UI files.

---

## 📁 Folder Structure Example

---

## 🧱 Purpose

The purpose of this folder is to store **small, reusable JavaScript utilities** that can be imported anywhere in the project.

They should:
- Contain **no UI code**  
- Be **pure functions** (no side effects)  
- Help with data formatting, validation, or configuration  

---

## ⚙️ Example: Format Function

```js
// utils/formatCurrency.js
export const formatCurrency = (amount) => {
  return `₵${amount.toFixed(2)}`;
};
