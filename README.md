<h1 align="center" style="position: relative;">
  <br>
    <img src="./assets/shoppy-x-ray.svg" alt="logo" width="200">
  <br>
  Digital Heroes Shopify Theme
</h1>

<p align="center">
A custom Shopify storefront theme built using the Shopify Skeleton Theme as a foundation.
</p>

<p align="center">
  <a href="./LICENSE.md">
    <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  </a>
  <img src="https://img.shields.io/badge/Shopify-Theme-blue">
  <img src="https://img.shields.io/badge/Status-Development-orange">
</p>

---

# 🛍 Project Overview

This repository contains the **Digital Heroes Shopify Theme**, developed as part of a Shopify theme development assignment.

The theme is built using **Shopify's Skeleton Theme architecture** and extended with custom layout, styling, and storefront features.

The goal of this project is to demonstrate:

- Shopify theme development workflow
- Clean modular architecture
- Maintainable Liquid templates
- Responsive storefront design

---

# 🚀 Technologies Used

- Shopify **Liquid**
- **HTML5**
- **CSS3**
- **JavaScript**
- **JSON Templates**
- **Shopify CLI**
- **Git & GitHub**

---

# ⚙️ Getting Started

## Prerequisites

Before starting, install the following:

- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli)
- Node.js
- Git

If using VS Code:

- [Shopify Liquid VS Code Extension](https://shopify.dev/docs/storefronts/themes/tools/shopify-liquid-vscode)

---

# 📥 Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/digital-heroes-store.git
cd digital-heroes-store
```

---

# ▶️ Start Development Server

Run the Shopify development server:

```bash
shopify theme dev --store digital-heroes-test-assign.myshopify.com
```

Local preview:

```
http://127.0.0.1:9292
```

---

# 📂 Theme Architecture

```
.
├── assets          # CSS, JS, images, icons
├── blocks          # Reusable UI components
├── config          # Theme configuration
├── layout          # Global theme layout
├── locales         # Translation files
├── sections        # Modular page sections
├── snippets        # Reusable Liquid components
└── templates       # Page templates
```

Learn more about Shopify theme structure:

https://shopify.dev/docs/storefronts/themes/architecture

---

# 🧩 Theme Components

## Templates

Templates control how pages render in Shopify.

Examples included in this project:

```
index.json
product.json
collection.json
cart.json
page.json
search.json
404.json
```

These templates allow merchants to customize pages using Shopify's Theme Editor.

---

## Sections

Sections are reusable page components.

Examples used in this theme:

- Header
- Footer
- Product section
- Collection grid
- Search page
- Cart page
- 404 page

Sections can be customized through **Shopify schema settings**.

---

## Blocks

Blocks allow flexible layouts inside sections.

They can be:

- Added
- Removed
- Reordered

Directly from the Shopify Theme Editor.

---

# 🎨 Styling System

The theme uses a **centralized styling structure**.

Main stylesheet:

```
assets/critical.css
```

This file contains:

- CSS reset
- typography
- layout system
- responsive utilities
- product card styling
- mobile navigation
- announcement bar
- sticky add-to-cart

---

# 📱 Responsive Design

Responsive breakpoints are implemented for:

- Desktop
- Tablet
- Mobile

Grid utilities:

```
.grid-2
.grid-3
.grid-4
```

---

# 🧪 Development Workflow

Typical development process:

```
Edit theme files
↓
Shopify CLI hot reload
↓
Preview in browser
↓
Commit changes
↓
Push to GitHub
```

---

# 📜 License

This project is based on the **Shopify Skeleton Theme** and is licensed under the **MIT License**.

See:

```
LICENSE.md
```

---

# 👨‍💻 Author

**Anmol**

Shopify Theme Developer

Project created for **Digital Heroes Shopify Store Assignment**

---
