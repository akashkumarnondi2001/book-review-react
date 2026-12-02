# 📚 Book Review Web Application (React + Vite + Tailwind CSS)

A modern, responsive **Book Review & Reading List** web application built with **React**, **Vite**, and **Tailwind CSS**. Users can explore curated books, inspect detailed ratings and reviews, and organize their reading lists through a fast, component-driven frontend interface.

---

### ✨ Key Features

* **Interactive Book Catalog:** Browse featured books loaded dynamically from structured JSON data (`public/book.json`) with cover artwork, author details, categories, and ratings.
* **Detailed Book View:** Inspect individual book summaries, review breakdowns, page counts, and publisher metadata.
* **Reading List & Wishlist Management:** Add and track books across custom reading states (e.g., *Read Books* and *Wishlist*) with sorting and filtering capabilities.
* **Responsive UI/UX:** Mobile-first, clean interface styled with **Tailwind CSS** for seamless viewing across desktop, tablet, and mobile devices.

---

### 🛠️ Tech Stack

* **Frontend Framework:** React (`App.jsx`, modular `Components/`)
* **Build Tool & Dev Server:** Vite (`vite.config.js`)
* **Styling:** Tailwind CSS & PostCSS (`tailwind.config.js`, `postcss.config.js`)
* **Data & Assets:** Structured JSON (`public/book.json`) & static media (`public/img/`)
* **Code Quality:** ESLint (`.eslintrc.cjs`)

---

### 📂 Project Structure

```text
├── public/
│   ├── img/                # Book cover images and UI graphics
│   ├── _redirects          # SPA routing configuration for Netlify/static hosting
│   ├── book.json           # Structured book catalog dataset
│   └── logo.png            # Application logo
├── src/
│   ├── Components/         # Modular React UI components
│   ├── App.jsx             # Root application layout and routing
│   ├── App.css             # Custom component styles
│   ├── index.css           # Tailwind CSS directives and global styles
│   └── main.jsx            # React DOM entry point
├── index.html              # HTML entry template
├── package.json            # Project dependencies and scripts
├── tailwind.config.js      # Tailwind CSS configuration
└── vite.config.js          # Vite bundler configuration
```

---

### 🚀 Getting Started (Run Locally)

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd book-review-react
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Start the development server:**
   ```bash
   npm run dev
   ```
4. **Open in browser:** Navigate to `http://localhost:5173](https://books-vibee.netlify.app/blogs`.

---

### 🌐 Deployment Ready
Includes `public/_redirects` for single-page application (SPA) client-side routing, making it ready for instant deployment on **Netlify** or **Vercel** via `npm run build`.
