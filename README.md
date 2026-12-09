<div align="center">
 <img width="2752" height="1536" alt="PuntoTomate - Logo" src="https://github.com/user-attachments/assets/fcd066cf-7e4d-4826-a14a-7970a1a5e9c9" width="420" />

  <h3>Tu hogar protegido, tu negocio en control</h3>
  <p>
    Plataforma de comercio electrónico híbrida (B2C / B2B) especializada en kits 100% compatibles de videovigilancia (CCTV), redes Wi-Fi de alto alcance y sistemas de Punto de Venta (POS) con servicio de instalación local en Culiacán, Sinaloa.
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  </p>
</div>

---

## Sobre el Proyecto

**Punto Tomate** nace para resolver dos problemáticas reales en el mercado de tecnología de Culiacán, Sinaloa:
1. **Incompatibilidad de hardware en marketplaces genéricos:** Comprar piezas sueltas suele derivar en cámaras IP sin switch PoE, discos duros no aptos para grabación continua 24/7 o periféricos POS incompatibles.
2. **Falta de transparencia en cotizaciones locales:** Catálogos sin precios públicos ni tiempos claros de entrega o instalación.

La solución integra un catálogo de **15 kits preconfigurados y verificados**, un **asistente guiado sin tecnicismos** y la posibilidad de agendar **instalación profesional a domicilio** dentro del mismo flujo de compra.

> *Proyecto desarrollado como Evidencia Final para la asignatura de Negocios Electrónicos II (Ingeniería en Tecnologías de la Información y Comunicaciones — Instituto Tecnológico de Culiacán).*

---

## Funcionalidades Principales

* **Catálogo Inteligente y Megamenú:** 15 kits divididos en **CCTV (6)**, **Redes Wi-Fi (5)** y **Punto de Venta POS (4)** con filtros combinables por categoría, uso (*Hogar / PyME*) y disponibilidad de instalación.
* **Vista Detallada "Paquete Completo 4 en 1":** Galería interactiva por componente y vista de estudio que desglosa todo lo incluido en caja.
* **Asistente Recomendador de 6 Preguntas:** Traduce necesidades cotidianas (tamaño del inmueble, interior/exterior, flujo de uso) al kit exacto recomendado.
* **Carrito Persistente y Modalidades Logísticas:** Soporte para *Entrega con Instalación Programada*, *Envío Exprés 24h Culiacán* y *Recolección en Tienda*, además de cupones promocionales (`CULIACAN10`).
* **Checkout Completo y Facturación:** Captura de datos del cliente, libreta de direcciones guardadas, agenda de cita técnica, métodos de pago (*Tarjeta, SPEI, OXXO*) y solicitud de factura (RFC / CFDI).
* **Portal de Trazabilidad y Comprobante PDF:** Seguimiento interactivo en 4 etapas (*Pedido Confirmado → Validación Pre-check → Cita de Instalación → Entregado*), mapa de cobertura con OpenStreetMap y generación vectorial de recibos tamaño carta con **jsPDF**.

---

## Arquitectura y Stack Tecnológico

| Capa | Tecnología | Propósito en el proyecto |
| :--- | :--- | :--- |
| **Front-end** | HTML5 + Tailwind CSS + JavaScript (ES6+) | Interfaz SPA responsiva, dinámica y minimalista en tonos azules (`#0B2545`, `#1E40AF`, `#60A5FA`). |
| **Back-end / API** | Supabase Data API (PostgREST) + `@supabase/supabase-js v2` | Operaciones CRUD en tiempo real vía REST/HTTPS sin servidores intermedios. |
| **Base de Datos** | PostgreSQL 16 (Supabase) | Modelo relacional normalizado en **3FN** con 9 tablas, llaves foráneas, tipos `ENUM` y control de stock transaccional. |
| **Documentos y Mapas** | jsPDF + OpenStreetMap | Exportación de comprobantes PDF en el navegador y visualización geográfica local. |

### Modelo de Base de Datos (3FN)
El esquema relacional está compuesto por 9 entidades interconectadas:
* `USUARIOS` y `DIRECCIONES` (clientes, técnicos instaladores, administradores y múltiples domicilios).
* `CATEGORIAS`, `PRODUCTOS` y `DETALLE_KITS` (gestión de inventario compuesto para validar compatibilidad).
* `PEDIDOS`, `DETALLE_PEDIDOS`, `PAGOS` y `CITAS_INSTALACION` (flujo transaccional, referencias de pasarela y agenda técnica).

---

## Seguridad Implementada

* **Cifrado de Credenciales en Cliente:** Hashing de contraseñas mediante **SHA-256** utilizando la *Web Crypto API* antes de persistir en `password_hash`.
* **Cumplimiento PCI-DSS:** No se almacenan números de tarjeta ni CVV en la base de datos; únicamente se registra el método y la referencia de pasarela.
* **Arquitectura Preparada para Producción:** Separación de llave pública (*Publishable Key*) y políticas *Row Level Security (RLS)* en PostgreSQL, HTTPS/TLS 1.3 y protección perimetral WAF.

---

## Estructura del Repositorio

```text
punto-tomate-ecommerce/
├── index.html                  # Aplicación web completa (Front-end + integración Supabase)
├── assets/
│   └── PuntoTomate-Logo.jpeg   # Identidad visual y logotipo oficial de la marca
├── docs/
│   └── Documentacion-PuntoTomate.pdf   # Memoria técnica, modelo de negocio, ER y arquitectura
└── README.md                   # Presentación del proyecto
