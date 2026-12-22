# INFOTEC PIURA | Plataforma Digital, E-commerce & Ecosistema ERP

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-REAL_CLIENT-004AAD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ROLE-FULL_STACK_DEVELOPER-7C3AED?style=for-the-badge" />
</p>

## Sobre el proyecto

**INFOTEC PIURA** es un proyecto de desarrollo de software realizado para una empresa peruana con establecimientos comerciales físicos en Piura, dedicada a la comercialización de productos tecnológicos, componentes informáticos y servicios de soporte técnico.

El proyecto consiste en diseñar, desarrollar y evolucionar una plataforma digital propia que permita modernizar su presencia comercial, digitalizar procesos y establecer las bases de un futuro ecosistema de gestión empresarial.

Mi participación como desarrollador comprende el análisis de requerimientos, arquitectura de la solución, diseño de interfaces, programación, integración de servicios, administración de bases de datos, seguridad, despliegue y mantenimiento.

La solución se desarrolla de manera progresiva, comenzando por la plataforma web y el comercio electrónico, con una visión de expansión hacia funcionalidades ERP, gestión comercial y automatización empresarial.

## Responsabilidades de desarrollo

- Análisis y planificación de requerimientos funcionales.
- Diseño de arquitectura y estructura de la aplicación.
- Desarrollo de interfaces web y experiencia de usuario (UI/UX).
- Programación de funcionalidades frontend y lógica de aplicación.
- Integración y configuración de servicios backend.
- Diseño, administración y consulta de bases de datos relacionales.
- Implementación de autenticación, autorización y seguridad.
- Integración de servicios externos y comunicaciones.
- Configuración de infraestructura y despliegues.
- Diagnóstico, depuración y resolución de incidencias.
- Mantenimiento evolutivo y optimización continua.

## Funcionalidades y componentes desarrollados

### 01. Plataforma web y comercio electrónico

- Sitio web adaptable a dispositivos móviles, tablets y escritorio.
- Catálogo digital de productos tecnológicos.
- Sistema de búsqueda de productos.
- Gestión y publicación de productos.
- Visualización y administración de imágenes.
- Interfaz de productos y funcionalidades de carrito.
- Sección de servicios y soporte técnico.
- Componentes de navegación y experiencia de compra.
- Diseño de interfaces orientado a la identidad comercial de INFOTEC.

### 02. Panel de administración

- Administración del catálogo de productos.
- Gestión de contenido e imágenes.
- Administración de banners publicitarios.
- Configuración de enlaces y redes sociales.
- Personalización de elementos visuales de la plataforma.
- Gestión de contenido dinámico.
- Herramientas administrativas protegidas mediante roles y permisos.

### 03. Configurador «Arma tu PC»

Desarrollo de un configurador interactivo orientado a la selección personalizada de componentes informáticos.

- Selección de componentes desde el catálogo real de productos.
- Organización por categorías de hardware.
- Procesadores, placas madre, memoria RAM, tarjetas gráficas, almacenamiento, fuentes, gabinetes y refrigeración.
- Integración con la información de disponibilidad y publicación del catálogo.
- Interfaz visual especializada para la experiencia de configuración.

### 04. Autenticación y seguridad

- Registro de usuarios.
- Autenticación mediante Supabase Auth.
- Verificación de correo electrónico mediante códigos OTP.
- Integración de correo transaccional mediante Brevo SMTP.
- Gestión de roles y accesos administrativos.
- Protección de operaciones mediante políticas RLS.
- Control de permisos sobre recursos y almacenamiento.
- Protección de funcionalidades administrativas.

### 05. Base de datos e infraestructura

- Integración de Supabase como plataforma backend.
- PostgreSQL como sistema de gestión de bases de datos.
- Supabase Storage para almacenamiento de imágenes.
- Implementación y administración de políticas de seguridad.
- Integración de servicios de correo electrónico.
- Despliegue frontend mediante Cloudflare Pages.
- Mantenimiento y diagnóstico de infraestructura.
- Corrección de incidencias relacionadas con permisos, almacenamiento y operaciones de base de datos.

## Stack tecnológico

### Frontend

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Backend y base de datos

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

### Infraestructura y servicios

![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Brevo](https://img.shields.io/badge/Brevo-0B996E?style=for-the-badge&logo=brevo&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=for-the-badge&logo=fastapi&logoColor=white)

## Roadmap | Evolución del ecosistema

El proyecto contempla la expansión de la plataforma hacia un sistema integral de gestión empresarial.

| Área | Próximas funcionalidades |
|---|---|
| ERP | Centralización de operaciones comerciales y administrativas. |
| POS | Punto de venta para establecimientos físicos. |
| Facturación | Facturación electrónica conforme a la normativa peruana. |
| Inventario | Control de existencias, almacenes y movimientos. |
| Proveedores | Integración con APIs y catálogos de proveedores tecnológicos. |
| Clientes | Historial comercial y gestión de relaciones con clientes. |
| Servicio técnico | Órdenes de reparación, diagnósticos y seguimiento. |
| Garantías | Administración de garantías y procesos RMA. |
| Finanzas | Caja, cuentas por cobrar, créditos y reportes. |
| Logística | Seguimiento de pedidos y envíos. |
| Inteligencia artificial | Automatización y asistencia inteligente. |
| Pagos | Integración de pasarelas de pago. |

## Arquitectura y enfoque de desarrollo

El proyecto utiliza una arquitectura basada en servicios gestionados, con separación entre la interfaz web, los servicios backend, la persistencia de datos y la infraestructura de despliegue.

Se priorizan los siguientes principios:

- Modularidad y escalabilidad.
- Seguridad desde el diseño.
- Control de acceso basado en roles.
- Integridad y consistencia de datos.
- Interfaces adaptables y mantenibles.
- Desarrollo incremental y control de versiones.
- Optimización y mantenimiento continuo.

## Sitio web

**INFOTEC PIURA:** [Visitar sitio web oficial](https://infotecpiura.com.pe)

## Estado del proyecto

<kbd>ACTIVE DEVELOPMENT</kbd>

Proyecto comercial en desarrollo y evolución continua. La plataforma incorpora progresivamente nuevas funcionalidades, mejoras de infraestructura y componentes de gestión empresarial.

## Confidencialidad y propiedad del proyecto

Desarrollo realizado para un cliente real del sector tecnológico.

Este proyecto se presenta como parte de mi experiencia y portafolio profesional, documentando mi participación como desarrollador.

El código fuente privado, las credenciales, las bases de datos, la información comercial y los componentes internos de la infraestructura se mantienen bajo confidencialidad.
