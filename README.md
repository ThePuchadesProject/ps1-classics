<div align="center">
  <img src="./public/img/favicon.ico" alt="The Puchades Project Logo" width="64" />
  <h1>PS1 Classics</h1>
  <p><a href="#english">English</a> | <a href="#español">Español</a></p>
</div>

<p align="center">
  <img src="./docs/screenshots/ps1classics_1.png" alt="PS1 Classics - Store" width="85%" />
</p>

---

<a name="english"></a>

## English

Retro PlayStation 1 game store built with **React**, **TypeScript**, and **Vite** to practice state management, reducer patterns, and responsive UI design.

**Live Demo:** [ps1classics.thepuchadesproject.com](https://ps1classics.thepuchadesproject.com)

### What the project does

This application showcases a catalog of classic PS1 games with cover art, descriptions, and pricing in euros. Users can filter games in real time by name, add titles to a shopping cart, adjust item quantities (between 1 and 5 units per game), remove individual items, or clear the cart completely. Cart state is automatically persisted in `localStorage` so selections remain saved across page reloads.

### Tech Stack

* **Library:** React 19
* **Language:** TypeScript
* **Build Tool:** Vite
* **State Management:** React Hooks (`useReducer`, `useState`, `useEffect`, `useMemo`)
* **Styling & Fonts:** Bootstrap 5, Custom CSS, Google Fonts (*Chakra Petch*, *Outfit*)
* **Linting:** oxlint

### Roadmap

- [x] Initial store setup with React, Vite, and retro PS1 styling
- [x] Game catalog display with cover art, description, and pricing in euros
- [x] Shopping cart with add, remove, quantity controls, and clear cart functionality
- [x] Persistent cart state using `localStorage`
- [x] Migration from JavaScript to TypeScript with typed models and components
- [x] Logic organization with custom hooks and state migration from `useState` to `useReducer`
- [x] Real-time search input with `useMemo` filtering and quick clear button

### Local Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ThePuchadesProject/ps1-classics.git
   cd ps1-classics
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```
   The application will be available locally at `http://localhost:5173`.

### Credits & Disclaimer

* PS1 logo by [Goh_billy](https://www.reddit.com/user/Goh_billy/).
* Controller art by [Andrey N](https://www.artstation.com/hobbits).
* *Disclaimer:* PlayStation and PS1 are trademarks of Sony Interactive Entertainment. This is a personal practice project with no commercial purpose.

---

<a name="español"></a>

## Español

Tienda retro de juegos de PlayStation 1 construida con **React**, **TypeScript** y **Vite** para practicar la gestión de estado, el patrón reducer y el diseño de interfaces responsivas.

**Demo en vivo:** [ps1classics.thepuchadesproject.com](https://ps1classics.thepuchadesproject.com)

### Qué hace el proyecto

Esta aplicación muestra un catálogo de juegos clásicos de PS1 con carátula, descripción y precio en euros. Los usuarios pueden filtrar juegos en tiempo real por nombre, añadir títulos al carrito de compra, ajustar las cantidades (entre 1 y 5 unidades por juego), eliminar artículos individuales o vaciar el carrito por completo. El estado del carrito se guarda automáticamente en `localStorage` para mantener la selección al recargar la página.

### Tech Stack

* **Librería:** React 19
* **Lenguaje:** TypeScript
* **Build Tool:** Vite
* **Gestión de estado:** React Hooks (`useReducer`, `useState`, `useEffect`, `useMemo`)
* **Estilos y Fuentes:** Bootstrap 5, CSS personalizado, Google Fonts (*Chakra Petch*, *Outfit*)
* **Linter:** oxlint

### Roadmap

- [x] Configuración inicial de la tienda con React, Vite y estilo retro de PS1
- [x] Catálogo de juegos con carátula, descripción y precios en euros
- [x] Carrito de compra con añadir, eliminar, control de cantidades y vaciado completo
- [x] Persistencia del carrito en `localStorage`
- [x] Migración de JavaScript a TypeScript con modelos y componentes tipados
- [x] Organización de la lógica con custom hooks y migración de `useState` a `useReducer`
- [x] Buscador en tiempo real con filtrado mediante `useMemo` y botón para limpiar búsqueda

### Instalación local

1. Clona este repositorio:
   ```bash
   git clone https://github.com/ThePuchadesProject/ps1-classics.git
   cd ps1-classics
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible localmente en `http://localhost:5173`.

### Créditos y aviso legal

* Logo de PS1 por [Goh_billy](https://www.reddit.com/user/Goh_billy/).
* Arte del mando por [Andrey N](https://www.artstation.com/hobbits).
* *Aviso:* PlayStation y PS1 son marcas registradas de Sony Interactive Entertainment. Este es un proyecto personal de aprendizaje sin fines comerciales.

---

## Author / Autor

* **The Puchades Project** - [thepuchadesproject.com](https://thepuchadesproject.com)
