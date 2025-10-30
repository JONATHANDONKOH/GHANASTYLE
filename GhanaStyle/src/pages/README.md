# 📄 Pages Folder

This folder contains all **page-level components** (full screens or routes) for the GhanaStyle frontend.

Each page represents a **complete user view** in the application and is made up of multiple reusable components imported from the `components/` folder.

---


---

## 🧱 Page Guidelines

- 🧩 Each file in this folder represents a **React page (screen)**.
- 📦 Pages **should not contain business logic** — only UI structure and data consumption.
- ⚙️ Fetch data from Firebase or APIs through the **services** folder (e.g., `import { fetchProducts } from "@/services/productService"`).
- 💅 Use components from the `components/` folder for building layouts.
- 🚫 Do not define global state here — use React Context or hooks in a separate folder if needed.

---

## 🧩 Example Page (Store.jsx)

```jsx
//pages/Store.jsx
import { useEffect, useState } from "react";
import Navbar from "../components/layout/Navbar";
import ProductCard from "../components/marketplace/ProductCard";
import { fetchProducts } from "../services/productService";

export default function Store() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetchProducts().then(setProducts);
  }, []);

  return (
    <>
      <Navbar />
      <div className="grid grid-cols-2 md:grid-cols-3 gap-6 p-4">
        {products.map((product, index) => (
          <ProductCard key={index} {...product} />
        ))}
      </div>
    </>
  );
}

if you seem distructed seek ai