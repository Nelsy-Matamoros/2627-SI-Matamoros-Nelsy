# Entrega 02: Seguridad para Sistemas Web

Carpeta correspondiente a la **Entrega 02** del proyecto de la asignatura **Seguridad Informática (UEA-L-UFPTI-015)**, basada en la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf).

> **Estado:** Pendiente de ejecución. Requiere haber definido previamente la organización y sus activos en la [Entrega 01](../entrega-01-fundamentos-y-riesgos/README.md).

---

## Alcance según las nueve secciones de la guía original

Esta entrega cubre la **Sección 4** de la guía:

### Sección 4: Seguridad para sistemas web
- **4.1.** Definición de un escenario de aplicación web relacionado con la organización seleccionada (portal institucional, sistema de matrículas, tienda en línea, sistema de citas, intranet, panel administrativo, API de servicios o sistema de consulta de información).
- **4.2.** Descripción de la arquitectura web propuesta considerando: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación de usuarios, control de sesiones, API (si aplica), conexión segura mediante HTTPS y roles de usuarios.
- **4.3.** Identificación de la superficie de ataque de la aplicación web: formularios de inicio de sesión, formularios de registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos.
- **4.4.** Análisis de vulnerabilidades críticas en aplicaciones web tomando como referencia buenas prácticas de OWASP: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting, componentes vulnerables y fallas de registro y monitoreo.
- **4.5.** Uso, si está disponible, de un entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente), limitado estrictamente a fines educativos y dentro de entornos propios o autorizados.
- **4.6.** Aplicación de una revisión básica de seguridad utilizando OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales, presentando capturas de pantalla y explicación general de hallazgos, **sin aplicar acciones sobre sistemas reales no autorizados**.
- **4.7.** Propuesta de controles de desarrollo seguro: validación de entradas, uso de consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, uso de HTTPS, manejo seguro de errores, registro y monitoreo de eventos y protección de API.

---

## Restricción ética y legal aplicable
- Queda estrictamente prohibido realizar pruebas, escaneos, accesos o intervenciones sobre sistemas web reales que no cuenten con autorización expresa. Todo laboratorio y revisión debe ejecutarse únicamente en entornos propios, simulados, académicos y autorizados.

---

## Organización de carpetas de esta entrega

- [`documento/`](documento/): Documentación técnica de la arquitectura web, superficie de ataque, análisis OWASP y controles de desarrollo seguro.
- [`presentacion/`](presentacion/): Diapositivas de apoyo para exponer el análisis de seguridad web.
- [`guion-video/`](guion-video/): Guion para explicar la arquitectura web, las pruebas en entorno controlado y las medidas de mitigación.
- [`evidencias/`](evidencias/): Capturas de pantalla del laboratorio controlado y de la revisión básica (OWASP ZAP, Burp Suite Community, navegador o listas de verificación), junto con su explicación general.
