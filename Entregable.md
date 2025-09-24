# Entregable

## Modelo verbal
Aplicación web donde se crean eventos, se definen tipos de ticket con precio y cupos, se procesan pedidos (sandbox), se generan tickets QR/PDF, se realiza check-in, se manejan listas de espera y se emiten reportes.

## Alcance
- CRUD de eventos y tipos de ticket.
- Carrito y checkout (sin cobro real).
- Emisión de tickets con QR y PDF.
- Lista de espera con notificación.
- Dashboard con KPIs básicos.

---

## Diagrama de Clases (detallado)

```mermaid
%% DIAGRAMA UML COMPLETO
classDiagram
direction TB

class User {
  +id: bigint
  +name: string
  +email: string
  +password: string
  +timestamps
  +orders() : HasMany
  +tickets() : HasMany
  +waitlistEntries() : HasMany
}

class Event {
  +id: bigint
  +venue_id: bigint?
  +name: string
  +description: text
  +start_time: datetime
  +end_time: datetime
  +capacity: int
  +status: EventStatus
  +timestamps
  +availableCapacity() : int
  +isSoldOut() : bool
}

class Venue {
  +id: bigint
  +name: string
  +address: string
  +timezone: string
}

class TicketType {
  +id: bigint
  +event_id: bigint
  +name: string
  +quantity: int
  +price: decimal
}

class WaitlistEntry {
  +id: bigint
  +user_id: bigint
  +event_id: bigint
  +status: WaitlistStatus
  +timestamps
  +notifyUser() : void
}

class Order {
  +id: bigint
  +user_id: bigint
  +order_date: datetime
  +status: OrderStatus
  +timestamps
  +calculateTotals() : decimal
  +generateTickets() : Ticket[]
}

class OrderItem {
  +id: bigint
  +order_id: bigint
  +ticket_type_id: bigint
  +quantity: int
  +unit_price: decimal
}

class Payment {
  +id: bigint
  +order_id: bigint
  +provider: string
  +amount: decimal
  +status: PaymentStatus
}

class Refund {
  +id: bigint
  +payment_id: bigint
  +amount: decimal
  +status: RefundStatus
}

class Ticket {
  +id: bigint
  +order_item_id: bigint
  +user_id: bigint
  +status: TicketStatus
  +timestamps
  +generateQRCode() : void
  +generatePdf() : void
  +checkIn() : void
}

class TicketCheckin {
  +id: bigint
  +ticket_id: bigint
  +scanned_at: datetime
  +device: string
}

User --> Order
User --> Ticket
User --> WaitlistEntry
Order --> OrderItem
Order --> Payment
OrderItem --> Ticket
Event --> TicketType
Event --> WaitlistEntry
Event --> Venue
Payment --> Refund
Ticket --> TicketCheckin

```
---
## Diagrama de Arquitectura (detallado)
```mermaid
flowchart TB
  BROWSER[Navegador Web] --> WEB[Middleware Laravel]
  WEB --> AUTH[Auth Laravel Breeze]

  subgraph Controllers
    C_HOME[HomeController]
    C_EVENT[EventController]
    C_ORDER[OrderController]
    C_TICKET[TicketController]
    C_WAIT[WaitlistController]
    C_DASH[DashboardController]
  end

  AUTH --> C_EVENT & C_ORDER & C_TICKET & C_WAIT & C_DASH
  WEB --> C_HOME & C_EVENT & C_ORDER & C_TICKET

  subgraph Views
    V_PUBLIC[Views publicas]
    V_ADMIN[Views admin]
    LAYOUTS[Layouts Blade]
  end

  C_HOME --> V_PUBLIC
  C_EVENT --> V_PUBLIC & V_ADMIN
  C_ORDER --> V_PUBLIC
  C_TICKET --> V_ADMIN
  C_WAIT --> V_PUBLIC
  C_DASH --> V_ADMIN
  V_PUBLIC & V_ADMIN --> LAYOUTS

  subgraph Models
    M_USER[User]
    M_EVENT[Event]
    M_VENUE[Venue]
    M_TTYPE[TicketType]
    M_ORDER[Order]
    M_ITEM[OrderItem]
    M_TICKET[Ticket]
    M_CHECKIN[TicketCheckin]
    M_WAIT[WaitlistEntry]
    M_PAYMENT[Payment]
    M_REFUND[Refund]
  end

  C_EVENT --> M_EVENT & M_TTYPE & M_VENUE
  C_ORDER --> M_ORDER & M_ITEM & M_PAYMENT
  C_TICKET --> M_TICKET & M_CHECKIN & M_EVENT
  C_WAIT --> M_WAIT & M_EVENT
  C_DASH --> M_EVENT & M_ORDER & M_TICKET

  subgraph Jobs
    J_PDF[GenerateTicketPDF]
    J_QR[GenerateQRCode]
    J_WAIT[NotifyWaitlist]
  end

  C_ORDER --> J_PDF & J_QR
  C_EVENT --> J_WAIT
  J_PDF --> FS[(Storage PDFs)]
  J_QR  --> FS
  J_WAIT --> NOTIF[Notifications]

  subgraph Persistence
    DB[(MySQL)]
    FS2[(Storage local)]
    LOG[(Logs Mail log)]
  end

  Models --> DB
  FS --> FS2
  Controllers --> LOG

  subgraph Integrations
    STRIPE[(Stripe Test Mode)]
    MAILER[(Mail log dev)]
  end

  C_ORDER <--> STRIPE
  J_WAIT --> MAILER
```
---
## Diagrama de Arquitectura 

```mermaid
flowchart TB
  BROWSER[Navegador Web] --> WEB[Middleware Laravel]
  WEB --> AUTH[Auth Laravel Breeze]

  subgraph Controllers
    C_EVENT[EventController]
    C_ORDER[OrderController]
    C_TICKET[TicketController]
    C_WAIT[WaitlistController]
    C_DASH[DashboardController]
  end

  AUTH --> C_EVENT & C_ORDER & C_TICKET & C_WAIT & C_DASH

  subgraph Models
    M_USER[User]
    M_EVENT[Event]
    M_ORDER[Order]
    M_TICKET[Ticket]
    M_WAIT[WaitlistEntry]
    M_PAYMENT[Payment]
  end

  C_EVENT --> M_EVENT
  C_ORDER --> M_ORDER & M_PAYMENT
  C_TICKET --> M_TICKET
  C_WAIT --> M_WAIT
  C_DASH --> M_EVENT & M_ORDER & M_TICKET

  subgraph Persistence
    DB[(MySQL)]
    FS[(Storage local PDFs/QR)]
  end

  Models --> DB
  C_ORDER --> FS
```
# ⚙️ Implementación en Laravel

## 📌 Arquitecto del proyecto
Un integrante del equipo asume el rol de **arquitecto**, responsable de:
- Crear y configurar el repositorio en GitHub.
- Montar el proyecto en **Laravel 12.x**.
- Definir reglas de estilo y programación (documentadas en la wiki).
- Revisar los commits y PRs de los compañeros.
- Revertir versiones en caso de que no se cumplan las reglas.

Repositorio oficial: [EventPass – GitHub](https://github.com/Camiloesoto/EventPass)

---

## 🚀 Pasos realizados por el arquitecto

1. **Creación del repositorio**
   - Se creó un repositorio público en GitHub.
   - Se clonó localmente y se instaló un proyecto en Laravel 12.

2. **Configuración del proyecto**
   - Base de datos configurada en **MySQL**.
   - Uso de **migrations** para registrar cambios de esquema.
   - Se añadieron datos ficticios y un archivo `.sql` exportado al repo para facilidad de la entrega.

3. **Distribución de clases**
   - El arquitecto asignó las clases del UML entre los miembros del equipo.
   - Cada integrante se encargó de implementar sus modelos, controladores y vistas correspondientes.

4. **Control de calidad**
   - El arquitecto revisó cada commit y push.
   - Si un cambio incumplía las reglas de estilo o programación, se pedía corrección y se documentaba en la wiki.

---

## 🖥️ Secciones de la aplicación

- **Sección Usuario final (`/`)**
  - Vista pública donde se pueden explorar eventos, ver detalles, “comprar” tickets (sandbox).
  - Funcionalidades implementadas: búsqueda, lista de espera, compra simulada, descarga de tickets en PDF.

- **Sección Administrador (`/admin/*`)**
  - Solo accesible para usuarios con rol de administrador.
  - Incluye CRUD completos de **2 clases** (Eventos y Tipos de Ticket).
  - Panel de administración independiente con vistas y controladores propios.

---

## 🔑 Login y autenticación
- Se implementó el sistema de **login de Laravel Breeze**.
- Control de acceso:
  - Usuarios → sección pública.
  - Administradores → sección `/admin`.

---

## 🌟 Funcionalidades interesantes
Además de los CRUD, se implementaron 4 funcionalidades extra:
1. Búsqueda de eventos por nombre.  
2. Top 3 eventos más vendidos.  
3. Generación de PDF de tickets.  
4. Lista de espera y notificación.  

(Explicadas en detalle en la página **Funcionalidades interesantes** de la wiki).

---

## 📂 Buenas prácticas aplicadas
- Principios **DRY** y **ETC** (Pragmatic Programmer).
- Código estandarizado con **Laravel Pint**.
- Traducción en `resources/lang/` para permitir internacionalización.
- Información del autor documentada en cada archivo.
- Código estructurado en **controladores delgados, modelos con lógica y vistas Blade**.
- Uso de **Jobs** para tareas pesadas (generación de PDF, QR y notificaciones).

---

## 📜 Entrega final
- **Repositorio GitHub**: [https://github.com/Camiloesoto/EventPass](https://github.com/Camiloesoto/EventPass)  
- **Instancia de despliegue**: se actualizará cuando se configure en **AWS**.  
- Se recomienda acceder a `/` para la vista de usuario y `/admin` para el panel administrativo.
