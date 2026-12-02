# 🔧 Sistema Web Dr. Tech CR

> Ecosistema web integrado para centralizar las operaciones comerciales, administrativas, financieras y de atención al cliente de **Dr. Tech CR** (Heredia, Costa Rica).

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow)
![Universidad](https://img.shields.io/badge/U%20Fid%C3%A9litas-Ing.%20en%20Sistemas-blue)
![Java](https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/DB-MySQL-4479A1?logo=mysql&logoColor=white)

---


## 📖 Sobre el proyecto

**Dr. Tech CR** es una empresa ubicada en Heredia, Costa Rica, dedicada a:

- 🛒 La venta de productos electrónicos y accesorios.
- 📱 La reparación profesional de celulares y equipos electrónicos.
- 📹 La instalación de sistemas de seguridad electrónica.

Actualmente, gran parte de su operación depende de controles manuales y hojas de Excel, lo que fragmenta la información y consume tiempo. Este proyecto busca reemplazar esos procesos con una **plataforma web única, segura y modular**.

---

## 🎯 Objetivo

Desarrollar una aplicación web integral para Dr. Tech CR que automatice su gestión operativa, transaccional, financiera y de atención al cliente, mediante módulos de clientes, productos, servicios, compras, ventas, reservaciones, reparaciones, cierre de caja y control de accesos por roles, incorporando una pasarela de pagos real y un chatbot con inteligencia artificial.

**Periodo:** 19/09/2026 – 21/08/2027

---

## 🧩 Módulos del sistema

| # | Módulo | Descripción |
|---|---|---|
| 1 | **Autenticación y roles** | Inicio de sesión seguro, registro de clientes, recuperación de contraseña y permisos por rol (ver, crear, editar, eliminar). |
| 2 | **Gestión de clientes** | Registro, consulta, actualización y eliminación de cuentas, con validación de correo para evitar duplicados. Historial de compras, reservas y reparaciones. |
| 3 | **Productos, categorías y servicios** | Catálogo con precio, stock, imágenes, descripción y estado (activo / agotado / descontinuado). Catálogo de servicios con tiempo estimado y precio base. |
| 4 | **Inventario** | Control de existencias en tiempo real, vinculado a compras y ventas, con historial de movimientos (entradas, salidas y ajustes). |
| 5 | **Compras y ventas** | Compras a proveedores y ventas a clientes con comprobantes digitales, control de concurrencia y prevención de duplicados. |
| 6 | **Pasarela de pagos** 💳 | Pagos con tarjeta y SINPE Móvil vía TiloPay. El inventario y la venta solo se actualizan cuando el pago se confirma. Manejo de pagos fallidos o rechazados. |
| 7 | **Reparaciones** | Ciclo de vida completo: solicitud, aceptación/rechazo, diagnóstico y estados (recibido, en diagnóstico, en reparación, listo para entrega). El cliente consulta el estado desde su cuenta. |
| 8 | **Cierre de caja y finanzas** | Cierre diario automatizado que contrasta ventas registradas contra pagos recibidos, con historial consultable por fecha. Control del adelanto del 50% y saldo pendiente por trabajo. |
| 9 | **Chatbot con IA** 🤖 | Asistente en lenguaje natural con contexto del negocio, disponible para visitantes y clientes registrados. |
| 10 | **Sitio público** | Páginas informativas, blog y "Sobre nosotros". |

---

## 👥 Roles de usuario

| Rol | Acceso |
|---|---|
| **Administrador** | Acceso total, incluidas finanzas, cierres de caja, descuentos y anulaciones (todas registradas con fecha y usuario). |
| **Empleado / Técnico** | Ventas, inventario, reservaciones y reparaciones. Sin acceso a configuraciones financieras. |
| **Cliente** | Su perfil, compras en línea, reservas, seguimiento de reparaciones e historial. |

---

## 🛠 Stack tecnológico

> El escenario recomendado en el estudio de factibilidad es **Java + Spring Boot + MySQL**. Esta sección se actualizará si el equipo confirma otra decisión durante SC-702.

| Capa | Tecnología |
|---|---|
| Backend | Java · Spring Boot |
| Base de datos | MySQL (relacional, normalizada) |
| Frontend | *Por definir* |
| Pagos | TiloPay (tarjeta y SINPE Móvil) |
| Inteligencia artificial | Google Gemini API (Flash) |
| Hosting | Railway (plan Pro) |
| Dominio | drtechcr.com (gestionado mediante Cloudflare) |
| Control de versiones | Git · GitHub |

---

## 🛡 Estándares y seguridad

- **ISO/IEC 25010** como referencia de calidad del software (seguridad, mantenibilidad, fiabilidad y eficiencia).
- **OWASP Top 10** para prevenir vulnerabilidades comunes en aplicaciones web.
- **Ley N.º 8968** de Costa Rica (protección de datos personales).
- Comunicación cifrada mediante **HTTPS**.
- Respaldos periódicos de la base de datos con pruebas de restauración.

---

## 👩‍💻 Equipo

| Integrante | Rol |
|---|---|
| **Lucas Ramírez Delgado** | Líder de proyecto · Scrum Master |
| **Karen Acuña Robles** | Analista de requerimientos · QA |
| **Lucía Soto Serrano** | Líder de frontend, UX y APIs (TiloPay y chatbot) |
| **Brayton Granados** | Líder de backend y base de datos |

**Product Owner:** Andrés Gómez Morales — Gerente de Dr. Tech CR

