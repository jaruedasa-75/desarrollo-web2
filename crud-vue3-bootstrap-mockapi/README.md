# CRUD Vue 3 + Bootstrap CSS + MockAPI

Proyecto de ejemplo para listar, crear, editar y eliminar productos usando Vue 3, Vue Router, Axios y Bootstrap.

## Campos del producto
- title
- price
- category
- description

## Configuración
1. Instala dependencias:
   ```bash
   npm install
   ```
2. Crea tu archivo `.env` basado en `.env.example` y reemplaza la URL de MockAPI.
3. Ejecuta el proyecto:
   ```bash
   npm run dev
   ```

## Rutas
- `/dashboard`
- `/products`
- `/products/new`
- `/products/edit/:id`

## Funcionalidades
- Listado de productos
- Búsqueda por título
- Crear producto
- Editar producto
- Eliminar producto
- Estados de carga, éxito y error

## Notas
La app espera que en MockAPI exista una colección llamada `products`.
