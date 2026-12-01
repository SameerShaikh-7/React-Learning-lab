# The Analogy — Curated Heritage Timepieces

A modern, luxury single-page e-commerce & product management web application built with **React**, **TypeScript**, **Vite**, and **Tailwind CSS**, backed by a local **JSON Server** REST API.

---

## ✨ Features

- **Curated Storefront**: Editorial luxury dark UI showcasing heritage timepieces and products.
- **Full CRUD Product Management**: Add new products, view product details, edit existing items, and delete products.
- **Interactive Cart System**: Add items to cart, manage quantities, and persist cart state via JSON Server.
- **Real-time Feedback**: Toast notifications powered by `react-toastify` for all user actions.
- **Responsive Design**: Clean, mobile-friendly layout styled with Tailwind CSS v4.

---

## 🛠️ Tech Stack

- **Language:** TypeScript (`.ts` / `.tsx`)
- **Framework:** React 19 + Vite
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
- **Routing:** React Router v7
- **Icons & UI:** Lucide React, React Toastify
- **Mock Backend:** JSON Server (`src/JSON/db.json`)

---

## 🚀 Getting Started (Run Locally)

### 1. Install Dependencies
```bash
npm install
```

### 2. Start the Backend (JSON Server)
Open your **first terminal** in the project root (`PR-4`) and run:
```bash
npx json-server --watch src/JSON/db.json --port 3000
```
> This starts the local REST API at `http://localhost:3000`.

### 3. Start the Frontend (Vite Dev Server)
Open a **second terminal** in the same folder and run:
```bash
npm run dev
```
> Open the local URL shown in your terminal (usually `http://localhost:5173`) in your browser.

---

## 📁 Project Structure

```text
PR-4/
├── src/
│   ├── components/     # Header & Footer components
│   ├── JSON/
│   │   └── db.json     # Local JSON Server database
│   ├── page/           # Home, Add/Edit/View Product, Product Detail, Cart & 404 pages
│   ├── router/         # Application routes
│   ├── Services/       # Product & Cart API service functions
│   └── utils/          # TypeScript types & globals
├── package.json
└── README.md
```
