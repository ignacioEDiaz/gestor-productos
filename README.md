# Gestor de Productos

Una app para gestionar productos en inventario. Permite crear, editar, listar y eliminar registros con datos clave del producto.

## Funcionalidades

- Listar, buscar, crear, editar y borrar productos.
- Validación en el servidor según el tipo de cada campo (texto, número, fecha, booleano, opción), con mensajes claros.
- API REST: `GET /api/productos`, `GET /api/productos/:id`, `POST /api/productos`, `PUT /api/productos/:id`, `DELETE /api/productos/:id`, búsqueda con `?q=`.
- Tests automáticos de la API y de las reglas de validación.
- Datos en memoria con ejemplos cargados: corre sin configurar nada.

## Modelo de datos

| Campo | Etiqueta | Tipo | Obligatorio |
|---|---|---|---|
| `nombre` | Nombre | texto | sí |
| `precio` | Precio | numero | sí |
| `stock` | Stock | numero | no |
| `categoria` | Categoría | opcion (electrodomesticos, ropa, alimentos, libros) | no |

## Stack

TypeScript · Node.js + Express (API REST) · React + Vite · Vitest + Supertest

## Cómo correrlo

```bash
npm install
npm test            # API tests
npm run dev:server  # API on http://localhost:3001
npm run dev:web     # UI on http://localhost:5173

# production: one server for API + UI
npm run build && npm start
```

## Estructura

- `server/`: API REST con validación (Express + TypeScript)
- `web/`: interfaz en React (Vite)
- `dominio.json`: definición del recurso (campos, tipos, datos de ejemplo)
