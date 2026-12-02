# ✅ Todos API v2 — Usuarios y categorías

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?logo=sequelize&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

Evolución de [todos-backend](https://github.com/AngelHerreraZe/todos-backend): las tareas ahora pertenecen a **usuarios** y se organizan por **categorías**, con relaciones entre modelos en Sequelize.

## ✨ Características

- Modelos relacionados: `users` → `todos` ← `categories`.
- Consultas con *includes* para traer las tareas de un usuario con su categoría.
- CRUD de tareas, alta de usuarios y categorías.
- CORS habilitado y logs con morgan.

## 📡 Endpoints

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| GET | `/api/v1/users` | Listar usuarios |
| POST | `/api/v1/users` | Crear usuario |
| POST | `/api/v1/category` | Crear categoría |
| GET | `/api/v1/todos` | Listar tareas |
| GET | `/api/v1/todos/user/:userId/todos` | Tareas de un usuario |
| POST | `/api/v1/user/:userId/category/:categoryId/todos` | Crear tarea |
| PUT | `/api/v1/todos/:userId/todo/:todoId` | Actualizar tarea |
| DELETE | `/api/v1/todos/:todoId` | Eliminar tarea |

## 🚀 Cómo ejecutarlo

Requisitos: **Node 18+** y **PostgreSQL**.

1. Crea la base de datos y ajusta la conexión en `src/utils/database.js`.
2. Ejecuta:

```bash
npm install
npm run dev      # http://localhost:8000
```

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
