# Mueblería Hermanos Jota — E-Commerce Full Stack

Proyecto web integral para la mueblería artesanal contemporánea **Hermanos Jota**. La solución conecta una aplicación cliente construida en **React + Vite** con una API REST desarrollada en **Node.js + Express** bajo el patrón arquitectónico **Modelo-Vista-Controlador (MVC)**, persistencia en **MongoDB** (con fallback en memoria para modo demo), autenticación con **JWT** y panel de administración.

---

## 👥 Integrantes

- **Manrique Castro, Ulises Gabriel**
- **Peralta Cassutti, Noah Nicanor**
- **Ponce, Uriel Joaquín**
- **Rolón, Clara Sofía**
- **Colque, Jimena**

---

## 🏛️ Arquitectura del Proyecto

El repositorio está organizado en dos aplicaciones desacopladas más una carpeta de resguardo histórico:

```text
muebleria-jota-v2/
├── package.json            # Scripts raíz (install:all, dev:backend, dev:clients)
├── backend/                # Servidor y API REST (Node.js, Express, MVC, ES Modules)
│   ├── .env.example        # Plantilla de variables de entorno
│   ├── server.js           # Conexión a MongoDB, usuarios semilla e inicio del servidor
│   └── src/
│       ├── app.js          # Configuración de Express, CORS, Swagger y rutas
│       ├── config/         # Variables de entorno (env.js)
│       ├── controllers/    # authController, productController, orderController, userController
│       ├── data/           # Dataset oficial de productos (productsData.js)
│       ├── middleware/     # JWT/roles (authMiddleware), logger y manejo de 404/errores
│       ├── models/         # Esquemas Mongoose y fallback en memoria (Product, User, Order)
│       └── routes/         # Endpoints con express.Router() (auth, productos, pedidos, usuarios)
│
├── clients/                # Cliente Frontend (React 18 + Vite + React Router)
│   ├── public/assets/      # Imágenes del catálogo de muebles y logotipo
│   ├── vercel.json         # Reescritura de rutas SPA para despliegue en Vercel
│   ├── vite.config.js      # Configuración de Vite (puerto 5174)
│   └── src/
│       ├── components/     # CartDrawer, OrderHistory, ProductCard, ProtectedRoute, AuthLayout, Sostenibilidad, layout/, admin/, ui/
│       ├── config/         # site.js (marca, taller, negocio) y routes.js (rutas y navegación)
│       ├── context/        # AuthContext, CatalogContext, CartContext, ToastContext
│       ├── hooks/          # Hooks reutilizables (título de documento, cierre al click fuera, etc.)
│       ├── pages/          # Tienda (Home, Catalog, Detail, Contact, Login, Register, Profile, Orders, NotFound) y admin/
│       ├── services/       # apiClient (fetch + JWT) y servicios por recurso (auth, product, order, user, session)
│       ├── styles/         # tokens.css → base.css → components.css → layout.css → pages/*
│       └── utils/          # Formato de moneda/fechas, inventario, CSV y horarios del taller
│
└── legacy-sprint-1-2/      # Resguardo histórico de archivos estáticos previos
```

---

## 🚀 Instalación y Puesta en Marcha

### Prerrequisitos
- **Node.js** (versión 18 o superior recomendada)
- **npm**
- **MongoDB** (opcional: si no se define `MONGODB_URI`, el backend inicia en modo demo con almacenamiento en memoria)

### Instalación rápida desde la raíz

```bash
npm run install:all
```

También podés levantar cada servicio desde la raíz con `npm run dev:backend` y `npm run dev:clients`, o hacerlo por separado como se indica a continuación.

---

### 1. Servidor Backend

```bash
# Ingresar a la carpeta del backend
cd backend

# Instalar dependencias
npm install

# Crear el archivo de entorno a partir de la plantilla
cp .env.example .env

# Iniciar en modo desarrollo (con --watch)
npm run dev

# O en modo producción
npm start
```

El servidor quedará disponible en: `http://localhost:5000`

#### Variables de entorno (`backend/.env`)

| Variable | Descripción | Valor por defecto / ejemplo |
| :--- | :--- | :--- |
| `PORT` | Puerto del servidor Express | `5000` |
| `MONGODB_URI` | URI de conexión a MongoDB (si se omite, usa memoria) | `mongodb+srv://...` |
| `DNS_SERVERS` | Servidores DNS opcionales para resolver SRV de Atlas | `1.1.1.1,8.8.8.8` |
| `CLIENT_URL` | Origen permitido por CORS en producción (`FRONTEND_URL` también se acepta) | `http://localhost:5174` |
| `JWT_SECRET` | Clave secreta para firmar y verificar tokens JWT | `hermanos_jota_secreto_...` |
| `NODE_ENV` | Entorno de ejecución (`development` habilita cualquier `localhost:*` en CORS) | `development` |

#### Cuentas semilla (modo demo / desarrollo)

Al conectar a MongoDB (o en el fallback en memoria), el servidor garantiza dos cuentas de prueba con contraseña **`123456`**:
- **Administrador:** `admin@hermanosjota.com` (rol `admin`)
- **Cliente:** `cliente@hermanosjota.com` (rol `usuario`)

#### Endpoints de la API y Documentación (Swagger)

- **Documentación interactiva (Swagger UI):** `http://localhost:5000/api-docs`
- **Estado del servidor:**
  - `GET /` — Estado del servidor y mapa general de endpoints.
- **Productos (`/api/productos`):**
  - `GET /api/productos` — Listado completo de muebles en JSON (admite `?search=`).
  - `GET /api/productos/:id` — Detalle de un mueble por ID (`ObjectId` en MongoDB o ID numérico en modo memoria; retorna `400` si el ID es inválido y `404` si no existe).
  - `POST /api/productos` — Crear un producto nuevo *(requiere JWT y rol `admin`)*.
  - `PUT /api/productos/:id` — Actualizar producto *(requiere JWT y rol `admin`)*.
  - `DELETE /api/productos/:id` — Eliminar producto *(requiere JWT y rol `admin`)*.
- **Autenticación (`/api/auth`):**
  - `GET /api/auth` — Mapa de endpoints de autenticación disponibles.
  - `POST /api/auth/register` — Registrar una nueva cuenta de cliente y obtener JWT.
  - `POST /api/auth/login` — Iniciar sesión y obtener JWT.
  - `GET /api/auth/me` — Obtener perfil del usuario autenticado *(requiere JWT)*.
  - `PUT /api/auth/me` — Actualizar nombre, teléfono y dirección de despacho *(requiere JWT)*.
- **Pedidos (`/api/pedidos`):**
  - `POST /api/pedidos` — Crear un pedido asociado al usuario del JWT; recalcula precios en el servidor, valida/descuenta stock (`409` si no alcanza) y admite cabecera opcional `Idempotency-Key` *(requiere JWT)*.
  - `GET /api/pedidos/mis-pedidos` — Historial de pedidos del usuario autenticado *(requiere JWT)*.
  - `GET /api/pedidos` — Listar todos los pedidos *(requiere JWT y rol `admin`)*.
  - `GET /api/pedidos/:id` — Detalle de un pedido específico *(requiere JWT; accesible por el dueño o `admin`)*.
  - `PATCH /api/pedidos/:id/estado` — Actualizar estado a `pendiente | confirmado | enviado | entregado` *(requiere JWT y rol `admin`)*.
- **Usuarios (`/api/usuarios`):**
  - `GET /api/usuarios` — Listar cuentas registradas sin contraseñas *(requiere JWT y rol `admin`)*.

---

### 2. Cliente Frontend (React + Vite)

En una segunda terminal:

```bash
# Ingresar a la carpeta del frontend
cd clients

# Instalar dependencias
npm install

# Iniciar servidor de desarrollo de Vite
npm run dev
```

La aplicación web se abrirá en: `http://localhost:5174`

La URL base de la API se configura mediante `VITE_API_BASE_URL` (por defecto `http://localhost:5000/api`). También se mantiene compatibilidad con la variable anterior `VITE_API_URL` apuntando a `/api/productos`.

#### Estructura del frontend

```text
clients/src/
├── config/        site.js (marca, taller, cuotas, umbral de bajo stock, estados) y routes.js (rutas y menús)
├── styles/        tokens.css (paleta, tipografía, espaciado) → base.css → components.css → layout.css → pages/*
├── components/ui  Componentes compartidos: Button, IconButton, Badge, StatCard, Modal, Field, FilterTabs, Pagination…
├── components/    SiteHeader, SiteFooter, Layouts, CartDrawer, ProductCard, OrderHistory, ProtectedRoute, AuthLayout, admin/*
├── context/       AuthContext, CatalogContext, CartContext y ToastContext
├── hooks/         useDocumentTitle, useDismiss y utilidades de UI
├── services/      apiClient (fetch centralizado con JWT y expiración de sesión) + auth, product, order, user, session
├── utils/         Formato de moneda/fechas, inventario, exportación CSV y horario en vivo del taller
└── pages/         Tienda (inicio, catálogo, ficha, contacto, login/registro, perfil, pedidos) y admin/
```

Para cambiar datos del negocio (dirección, horarios, umbral de "bajo stock", filas por página, cuotas) se edita `clients/src/config/site.js`; para colores o tipografía, `clients/src/styles/tokens.css`.

#### Panel de administración (`/admin`)

- **Gestión de productos (`/admin` y `/admin/productos/nuevo`):** indicadores del catálogo, búsqueda, filtros por categoría y estado de stock, columnas configurables, exportación CSV, alta/edición y baja con confirmación.
- **Inventario (`/admin/inventario`):** ajuste de unidades por pieza (individual o en lote) y filtro de piezas a reponer.
- **Pedidos (`/admin/pedidos`):** resumen de facturación, pedidos por despachar, detalle de entrega y cambio de estado.
- **Clientes (`/admin/clientes`):** cuentas registradas cruzadas con sus pedidos y total comprado.

---

## 🎨 Identidad Visual y Manual de Marca

La interfaz implementa las especificaciones del **Manual de Marca Hermanos Jota 2026**:
- **Colores oficiales:**
  - Siena Tostado: `#A0522D` (principal y botones de acción)
  - Verde Salvia: `#87A96B` (acentos y sustentabilidad)
  - Alabastro Cálido: `#F5E6D3` (superficies y fondos suaves)
  - Vara de Oro: `#D4A437` (detalles premium)
  - Rosa Polvoriento: `#C47A6D` (calidez y estados secundarios)
- **Tipografías:**
  - Títulos y acentos: *Playfair Display*
  - Textos y componentes de UI: *Inter*

---

## 🛠️ Tecnologías Utilizadas

- **Frontend:** React 18, Vite 5, React Router DOM 7, Hooks (`useState`, `useEffect`, `useContext`, etc.), CSS modular con Custom Properties, Grid/Flexbox y `localStorage`.
- **Backend:** Node.js, Express 4, ES Modules (`import/export`), MongoDB + Mongoose, JWT (`jsonwebtoken`), `bcryptjs`, `cors`, `dotenv`, `swagger-jsdoc` y `swagger-ui-express`.
- **Patrón de diseño:** MVC (Model-View-Controller) desacoplado mediante API REST.

---

## 🧪 Pruebas y Endpoints (Postman y Swagger)

Evidencias de pruebas sobre el catálogo de productos realizadas durante el desarrollo inicial de la API:

### 1. Obtener todos los productos
Consulta general para listar el inventario completo (`200 OK`).
![GET Productos](./assets/postman-get-productos.png)

### 2. Obtener producto por ID válido
Consulta exitosa de un producto específico (`200 OK`).
![GET Producto por ID](./assets/postman-get-producto-por-id.png)

### 3. Manejo de error: ID no encontrado
Validación cuando se busca un ID con formato válido que no existe en la base de datos (`404 Not Found`).
![Producto no encontrado](./assets/postman-get-producto-no-encontrado.png)

### 4. Filtrado de productos mediante parámetros (`search`)
Prueba de búsqueda por término utilizando query params (`?search=`).
![Filtrar productos](./assets/postman-get-productos-search.png)

### 5. Manejo de error: ID con formato inválido
Validación de entrada cuando el ID no tiene un formato numérico ni de `ObjectId` válido (en la versión actual retorna `400 Bad Request`).
![ID inválido](./assets/postman-get-producto-id-invalido.png)

### 6. Búsqueda sin coincidencias o caracteres especiales
Comprobación de la respuesta ante consultas sin resultados (`200 OK` con lista vacía).
![Búsqueda sin resultados](./assets/postman-get-productos-search-vacio.png)

### 📖 Pruebas en Swagger UI (Documentación Interactiva)
Documentación interactiva disponible en `http://localhost:5000/api-docs`.

#### 1. Obtener producto por ID desde Swagger
![GET Producto por ID Swagger](./assets/swagger-get-producto-por-id.png)

#### 2. Obtener todos los productos desde Swagger
![GET Productos Swagger](./assets/swagger-get-productos.png)
