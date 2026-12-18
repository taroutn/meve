# MeVe - Marketplace Hiperlocal de Cercanía

**Universidad Tecnológica Nacional (UTN) - Tecnicatura Universitaria en Programación a Distancia**

**Materia:** Trabajo Integrador Final

**Grupo:** 152

**Tutor:** Sergio Andrés Antonini

---

## 📄 Entrega Final

| Recurso | Enlace |
|---|---|
| Informe Final (PDF) | [docs/03 - Informe Final - Grupo 152 - Trabajo Final - TUP.pdf](docs/03%20-%20Informe%20Final%20-%20Grupo%20152%20-%20Trabajo%20Final%20-%20TUP.pdf) |
| Video de presentación final | https://drive.google.com/file/d/1ZIY6fCzqW1s8N7bBZZyz8Ry0KjlKs3pB/view |
| Frontend desplegado | https://meve-iota.vercel.app |
| API desplegada | https://meve.onrender.com |
| Esquema de la base de datos | [database/schema.md](database/schema.md) |
| Entregas 01 y 02 | [docs/](docs/) |
| Colecciones de Postman | [docs/api/](docs/api/) |

---

## 📝 Descripción del Proyecto
**MeVe** introduce un ecosistema O2O Commerce (Online-to-Offline) que inyecta ingeniería de software para resolver las ineficiencias críticas del comercio informal y de proximidad. El sistema erradica la fricción transaccional y la desorganización operativa de las consultas manuales repetitivas ("¿sigue disponible?", "¿qué precio tiene?") mediante un catálogo unificado y un control de inventario en tiempo real. Conecta a los vecinos con los micro-comerciantes de su zona, ofreciendo una experiencia de compra fluida que culmina en la coordinación automatizada de un retiro físico.

## 🚀 Alcance y Funcionalidades Principales (MVP)

- **Arquitectura Multitenant:** Cada micro-comercio opera como una unidad independiente (tenant) con gestión aislada de su catálogo e inventario, mientras que la vitrina pública consolida la oferta de todos los comercios activos.
- **Motor de Proximidad:** Los resultados de búsqueda se ordenan en función de la distancia entre la ubicación del comprador y la del comercio, resuelta mediante consulta geoespacial sobre un índice dedicado.
- **Gestor Inteligente de Retiros (Click & Collect):** El sistema presenta al comprador únicamente las franjas horarias que conservan cupo, bloqueando automáticamente los turnos excedentes.
- **Checkout Protegido y Bloqueo Preventivo:** La reserva de una franja compromete temporalmente el stock (estado `PENDIENTE_PAGO`). Al confirmarse el cobro, la orden pasa a `PAGADO_CONFIRMADO` y queda habilitado el ticket de retiro. **El pago con MercadoPago está simulado** (ver la sección *Funcionalidades simuladas y limitaciones*).
- **Rollback Automatizado:** Una tarea programada libera automáticamente el cupo y el stock si el pago no se confirma en una ventana de quince minutos.
- **Accesibilidad Extrema:** Interfaz inclusiva con controles nativos para modo oscuro, ajuste de tamaño tipográfico (hasta 200%) y paletas de alto contraste adaptadas para daltonismo.
- **Gestión de Roles Asimétrica:** Perfiles definidos para SuperAdmin, Vendedor (con autenticación y token de sesión) y Guest (operación sin registro para el comprador).
- **Cierre de Operación vía WhatsApp:** Envío del comprobante de retiro mediante enlace estructurado, conectando al comprador con el vendedor exclusivamente para la coordinación final.

### ❌ Fuera del Alcance (Out of Scope)
Para garantizar la viabilidad temporal del Trabajo Final, quedan excluidos los siguientes módulos:
- Operación con fondos reales, devoluciones y resolución de disputas.
- Logística, distribución a domicilio y seguimiento de envíos.
- Plataforma de mensajería interna e integración con la API oficial de WhatsApp Business.
- Facturación electrónica e integración con organismos fiscales.
- Aplicación móvil nativa.

## 🛠️ Stack Tecnológico

- **Frontend:** React y TypeScript para la construcción de interfaces dinámicas (SPA) con tipado estático.
- **Backend:** Spring Boot (Java), Spring Security, JWT (Arquitectura MVC, autenticación stateless).
- **Base de Datos:** MongoDB Atlas (Modelo NoSQL para catálogos heterogéneos y documentos flexibles).

## 👥 Equipo de Desarrollo

- **Tiziano Caamaño** - Frontend & UI/UX
- **Fabián Cardozo** - Integración, QA & Fullstack Support
- **Lautaro Cejas** - Tech Lead, Backend & Arquitectura

---

## ⚙️ Configuración del Entorno de Desarrollo Local

### Prerrequisitos
- Java 17 o superior.
- Node.js v18+.
- Cuenta en MongoDB Atlas (URI de conexión).
- Git.

### Instalación y Ejecución

1. **Clonar el repositorio:** 
   ```bash
   git clone https://github.com/taroutn/meve.git
   cd meve
   ```

2. **Levantar el Backend (Spring Boot) y BD:**
   ```bash
   cd backend
   ```
- Configurar la variable de entorno `MONGO_URI` localmente o mediante el archivo `.env` en la raíz del backend.
- Levantar la aplicación con el wrapper de Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
- **Nota sobre variables de entorno:** El comando de Maven no lee el archivo `.env` de forma nativa. Si ejecutás por consola, pasá la variable directamente:
     ```bash
     MONGO_URI="tu_uri_aqui" ./mvnw spring-boot:run
     ```
- **Alternativa para IDEs:** Si usás VS Code, levantá el proyecto desde la pestaña "Run and Debug" (esto lee el `launch.json` que inyecta el `.env`). Si usás IntelliJ IDEA, agregá la URI en el campo "Environment Variables" de tu Run Configuration.
- **Variables de entorno de seguridad:** además de `MONGO_URI`, el backend necesita `MEVE_JWT_SECRET` (clave para firmar los tokens, mínimo 32 caracteres; cada uno usa la suya). Opcional: con `MEVE_SEED_PASSWORD`, el `DataSeeder` crea al arrancar el usuario `admin@meve.test` (SuperAdmin) y, si la base no tiene comercios, carga los datos de demostración: 5 comercios con un vendedor cada uno (`espiga@`, `donpepe@`, `elsol@`, `dulces@` y `quebrada@meve.test`), 16 productos y 5 pedidos, uno en cada estado. La contraseña de todos es la de `MEVE_SEED_PASSWORD`. Las categorías se cargan siempre que la colección esté vacía. Opcional: `MEVE_CORS_ORIGINS` con las URLs del frontend que pueden usar la API, separadas por coma (si no se define, solo se permite `http://localhost:5173`).
- **Prueba de Aislamiento de Datos (Multitenant):**
  1. `POST /api/auth/login` con un usuario vendedor. La colección de Postman guarda el token en `{{token}}`.
  2. `POST /api/productos` con `Authorization: Bearer <token>`: el producto se crea en el comercio del token, aunque el body indique otro.
  3. `GET /api/comercios/{id}/pedidos` con el token de un vendedor de otro comercio responde `403`.

3. **Levantar el Frontend (React + TypeScript):**
   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```
- Ingresar a `http://localhost:5173/`.
- **Pruebas de UI Shell y Enrutamiento:** Verificar que el Navbar superior se mantenga fijo al navegar entre "Inicio" y "Comercios", y que los colores correspondan a la paleta oficial (verde salvia, celeste, beige).
- **Prueba de Accesibilidad:** Aplicar zoom en el navegador para verificar la adaptabilidad del texto (uso de unidades relativas `rem`).
- Revisar la consola para constatar la ausencia de advertencias de tipado. Opcionalmente, correr `npm run lint`.

### 📮 Pruebas de API (Postman)
En `docs/api/` están las colecciones y los environments para importar en Postman (*Import* y arrastrar los archivos):

| Archivo | Qué es |
|---|---|
| `meve.postman_collection.json` | **MeVe MVP**: todos los endpoints de la API, agrupados por quién los usa (Auth, Vitrina pública, Compra Click & Collect, Vendedor y SuperAdmin). |
| `meve-e2e.postman_collection.json` | **MeVe E2E**: 60 pruebas de punta a punta (login y roles, pedido con descuento de stock y cupo, pago, retiro, cancelación con devolución de stock y cupo, moderación de comercios, catálogo y acceso cruzado entre comercios). |
| `meve.postman_environment.json` | Environment **MeVe - Local** (`http://localhost:8080`). |
| `meve-produccion.postman_environment.json` | Environment **MeVe - Producción** (`https://meve.onrender.com`). |
| `resultados-tarea-35.postman_test_run.json` | Resultado de la corrida de la E2E de la tarea 35. |

Para correr la E2E:
1. Elegir el environment (Local o Producción) y cargar `password_prueba` en *Current value*: es la clave de los usuarios `@meve.test` (la de `MEVE_SEED_PASSWORD`). No se sube al repositorio.
2. En Producción, mandar antes cualquier GET (por ejemplo "Listar comercios") para despertar Render: la primera respuesta puede tardar alrededor de un minuto y medio.
3. *Run* sobre la colección, en orden.

También se puede correr desde la terminal con Newman:
```bash
npx newman run docs/api/meve-e2e.postman_collection.json -e docs/api/meve-produccion.postman_environment.json --env-var "password_prueba=<clave>"
```

> **Ojo:** local y producción usan la misma base de MongoDB Atlas. Cada corrida de la E2E deja datos: un pedido RETIRADO (consume 1 unidad de stock y 1 cupo de Burger Palpalá), un "Comercio de prueba moderacion" que termina SUSPENDIDO y un "Producto de prueba E2E" dado de baja. La parte de cancelación no deja cambios, porque devuelve lo que reserva.

> **Datos que usa la E2E:** la colección se escribió sobre la base compartida, donde existen los usuarios `burger@meve.test` y `otro@meve.test` y el comercio Burger Palpalá. El `DataSeeder` actual no los crea, así que sobre una base nueva hay que darlos de alta antes de correr la E2E o ajustar las variables de la colección.

---

## 🌐 Despliegue

### URLs públicas
- **Frontend:** https://meve-iota.vercel.app
- **Backend (API):** https://meve.onrender.com

### Backend (Render, con Docker)
El backend se despliega con el archivo `backend/Dockerfile`, que compila el proyecto con Maven y lo ejecuta en una imagen liviana de Java 21. En Railway la configuración es equivalente.

- **Tipo de servicio:** Web Service, entorno **Docker**.
- **Root Directory:** `backend`
- **Variables de entorno:**

| Variable | Obligatoria | Para qué sirve |
|---|---|---|
| `MONGO_URI` | Sí | Cadena de conexión a MongoDB Atlas. |
| `MEVE_JWT_SECRET` | Sí | Clave para firmar los tokens (mínimo 32 caracteres). |
| `MEVE_CORS_ORIGINS` | Sí | URL del frontend desplegado (y `http://localhost:5173` si se quiere probar desde local), separadas por coma y sin barra final. Ejemplo: `https://meve.vercel.app,http://localhost:5173`. |
| `MEVE_SEED_PASSWORD` | No | Crea los usuarios de prueba al arrancar. |

- **Puerto:** lo define la plataforma con la variable `PORT`, y el backend la toma automáticamente (en local se usa `8080` o el valor de `SERVER_PORT`).
- **Zona horaria:** la imagen fija `America/Argentina/Buenos_Aires`, para que el panel de "pedidos del día" use la fecha local y no la del servidor (UTC).
- **MongoDB Atlas:** en *Network Access* hay que permitir las IPs del servicio. El plan gratuito de Render no tiene IP fija, por eso se habilita `0.0.0.0/0`.

### Frontend (Vercel)
El cliente web se despliega importando el repositorio directamente en Vercel, utilizando el preset automático de Vite.

- **Root Directory:** `frontend`
- **Build Command:** `npm run build`
- **Rama de producción:** `main`. La URL pública muestra lo último que se mergea a `main`; las otras ramas generan solo *previews*.
- **Variables de entorno:**
  - `VITE_API_URL`: Configurada con la URL pública del backend en Render (ej. `https://meve.onrender.com`). Garantiza que todas las peticiones apunten al entorno productivo.
- **Enrutamiento y SPA:** Se incorporó el archivo `vercel.json` en la raíz del directorio frontend configurando los *rewrites* `("source": "/(.*)", "destination": "/index.html")`. Esto previene el error 404 de Vercel al recargar páginas en rutas manejadas por React Router.

### Orden de despliegue
1. Desplegar el backend y obtener su URL pública.
2. Desplegar el frontend apuntando a esa URL.
3. Cargar la URL del frontend en `MEVE_CORS_ORIGINS` del backend y reiniciarlo.

## ⚠️ Funcionalidades simuladas y limitaciones

- **Pago con MercadoPago (simulado):** al crear el pedido, el backend genera una preferencia ficticia (`PREF-SBX-<ticket>`) y un enlace `sandboxInitPoint` que no abre un checkout real: no hay integración con la API de MercadoPago. El pago se confirma de dos maneras:
  - El vendedor lo marca como pagado: `PATCH /api/pedidos/{id}/confirmar-pago` (requiere el token de un vendedor de ese comercio).
  - Se simula la notificación de MercadoPago: `POST /api/pedidos/webhook?pedidoId=<id o código de ticket>&data.id=<id del pago>`. Es idempotente: si el pedido ya estaba pagado o retirado lo devuelve sin cambios, y si expiró responde `409`.
- **Webhook sin validación de firma:** el endpoint del webhook es público y no verifica la firma `x-signature` de MercadoPago, así que cualquiera que conozca el id del pedido o el código del ticket podría marcarlo como pagado. En una integración real, el backend debe validar esa firma antes de confirmar el pago.
- **Plan gratuito de hosting:** si el backend corre en el plan gratuito de Render, el servicio se suspende tras un período sin uso y la primera petición puede demorar en responder.
- **Reserva inicial no atómica:** las transiciones de estado del pedido (pago, retiro, cancelación y expiración) son atómicas, pero la reserva inicial de stock y cupo no: ante dos pedidos simultáneos sobre la última unidad o el último cupo podría producirse una sobreventa.
- **Franjas sin fecha:** el cupo de una franja solo se repone si el pedido se cancela o expira; no se renueva al comenzar cada jornada.
- **Categoría guardada por nombre:** renombrar una categoría no se propaga a los productos existentes.
- **Accesibilidad sin auditoría formal:** los modos claro, oscuro y de alto contraste y el escalado tipográfico están implementados, pero no se verificó formalmente el nivel AA de WCAG 2.1.

El detalle completo está en la sección *Limitaciones conocidas* del Informe Final.