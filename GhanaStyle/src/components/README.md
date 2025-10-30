# 🧩 Components Folder

This folder contains all **reusable UI components** used throughout the GhanaStyle frontend.

Each component is designed to be **modular**, **reusable**, and **presentational** —
 meaning it focuses only on displaying data, not fetching or processing it.

---



---

## 🧱 Component Guidelines

- 🔹 Each component should be written as a **functional component** (using React Hooks).  
- 🔹 Use **Tailwind CSS classes** for styling — do not use inline styles unless necessary.  
- 🔹 Keep components small and focused on one task.  
- 🔹 Place related components in their own subfolders (e.g., `auth/`, `layout/`, `marketplace/`).  
- 🔹 **Do not** write Firebase or API calls inside components — instead, import logic from `services/`.

---

## 🧩 Example Component

```jsx
// components/marketplace/ProductCard.jsx
import PropTypes from "prop-types"

export default function ProductCard({ name, price, image }) {
  return (
    <div className="p-4 bg-white rounded-2xl shadow hover:shadow-lg transition">
      <img src={image} alt={name} className="w-full h-48 object-cover rounded-xl" />
      <h3 className="mt-2 text-lg font-semibold">{name}</h3>
      <p className="text-green-600 font-medium">₵{price}</p>
    </div>
  )
}

ProductCard.propTypes = {
  name: PropTypes.string.isRequired,
  price: PropTypes.number.isRequired,
  image: PropTypes.string.isRequired,
}
