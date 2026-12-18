# Esquema de la base de datos de MongoDB de MeVe

Modelo final implementado en MongoDB Atlas. Las entidades están en `backend/src/main/java/com/meve/backend/models/`. Los documentos se relacionan por identificador (`comercioId`, `productoId`) y no por referencias de Mongo; las franjas horarias y los ítems del pedido van embebidos.

```mermaid
erDiagram
    COMERCIO ||--o{ PRODUCTO : "ofrece (comercioId)"
    COMERCIO ||--o{ USUARIO : "administrado por (comercioId)"
    COMERCIO ||--o{ PEDIDO : "recibe (comercioId)"
    COMERCIO ||--|{ FRANJA_HORARIA : "embebe"
    PEDIDO ||--|{ ITEM_PEDIDO : "embebe"
    ITEM_PEDIDO }o--|| PRODUCTO : "copia de (productoId)"
    CATEGORIA ||--o{ PRODUCTO : "clasifica (por nombre)"

    COMERCIO {
        string id PK
        string nombre
        string slug
        string descripcion
        string whatsapp
        string horarios
        string imagenUrl
        GeoJsonPoint ubicacion "Indice 2dsphere"
        array franjas "FranjaHoraria embebida"
        bool activo
        string estado "PENDIENTE, ACTIVO, SUSPENDIDO"
    }
    FRANJA_HORARIA {
        string rango "Ej: 17:00 - 17:30"
        int capacidadMaxima
        int cuposDisponibles
    }
    PRODUCTO {
        string id PK
        string comercioId FK
        string nombre
        string descripcion
        string categoria "Nombre de la categoria"
        double precio
        int stock
        bool activo
        bool eliminado "Baja logica"
        string imagenUrl
    }
    CATEGORIA {
        string id PK
        string nombre
        string slug UK
        bool activa
    }
    USUARIO {
        string id PK
        string nombre
        string email
        string password "Hash BCrypt"
        string rol "SUPERADMIN, VENDEDOR"
        string comercioId FK "Null para SUPERADMIN"
        bool activo
    }
    PEDIDO {
        string id PK
        string codigoTicket "MEVE-..."
        string comercioId FK
        string comercioNombre "Desnormalizado"
        string compradorNombre
        string compradorTelefono
        string franjaHoraria
        array items "ItemPedido embebido"
        double total
        string estado "PENDIENTE_PAGO, PAGADO_CONFIRMADO, RETIRADO, EXPIRADO, CANCELADO"
        string whatsappUrl
        string preferenceId "Pago simulado"
        string sandboxInitPoint "Pago simulado"
        string paymentId
        datetime createdAt
        datetime updatedAt
        datetime pagadoEn
        datetime retiradoEn
        datetime expiradoEn
        datetime canceladoEn
    }
    ITEM_PEDIDO {
        string productoId FK
        string nombre "Copia al momento de la compra"
        double precioUnitario "Copia al momento de la compra"
        int cantidad
        double subtotal
    }
```

## Colecciones

| Colección | Documento | Notas |
|---|---|---|
| `comercios` | `Comercio` | Índice geoespacial `2dsphere` sobre `ubicacion` para ordenar por cercanía. Las franjas horarias van embebidas, con su capacidad y los cupos disponibles. Un comercio nuevo nace `PENDIENTE` e inactivo hasta que lo aprueba el SuperAdmin. |
| `productos` | `Producto` | Pertenece a un comercio por `comercioId`. La baja es lógica (`eliminado`). La categoría se guarda por nombre. |
| `categorias` | `Categoria` | Catálogo oficial de solo lectura. `slug` con índice único. |
| `usuarios` | `Usuario` | Contraseña con hash BCrypt. Los vendedores tienen `comercioId`; el SuperAdmin no. |
| `pedidos` | `Pedido` | Los ítems van embebidos con el nombre y el precio del momento de la compra. Guarda la marca de tiempo de cada transición de estado. |

## Estados del pedido

```
PENDIENTE_PAGO ──► PAGADO_CONFIRMADO ──► RETIRADO
      │
      ├──► EXPIRADO   (15 minutos sin pago)
      └──► CANCELADO  (cancelación del comprador)
```

Al crear el pedido se descuentan el stock y el cupo de la franja. Si el pedido expira o se cancela, se devuelven. La cancelación solo es posible mientras el pedido espera el pago.

## Cambios respecto de la Entrega 02

- Estados del pedido: `CONFIRMADO` pasó a `PAGADO_CONFIRMADO` y se sumaron `RETIRADO` y `CANCELADO`.
- Se agregó la colección `categorias`.
- El comercio sumó `descripcion`, `whatsapp`, `horarios`, `imagenUrl`, `activo` y `estado`. Las franjas pasaron de `inicio`, `fin` y `cupo` a `rango`, `capacidadMaxima` y `cuposDisponibles`.
- El producto sumó `descripcion`, `categoria`, `imagenUrl` y la baja lógica `eliminado`.
- El usuario sumó `nombre` y `activo`.
- El pedido pasó los datos del comprador a campos propios (`compradorNombre`, `compradorTelefono`) y sumó el código de ticket, el nombre del comercio, el total, los datos del pago simulado y las marcas de tiempo de cada estado.
