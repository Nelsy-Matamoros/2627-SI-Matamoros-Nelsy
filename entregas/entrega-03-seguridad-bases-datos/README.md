# Entrega 03: Seguridad en Bases de Datos

Carpeta correspondiente a la **Entrega 03** del proyecto de la asignatura **Seguridad Informática (UEA-L-UFPTI-015)**, basada en la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf).

> **Estado:** Pendiente de ejecución. Requiere haber definido previamente la organización en la [Entrega 01](../entrega-01-fundamentos-y-riesgos/README.md) y su articulación con la aplicación web de la [Entrega 02](../entrega-02-seguridad-web/README.md).

---

## Alcance según las nueve secciones de la guía original

Esta entrega cubre la **Sección 5** de la guía:

### Sección 5: Seguridad en bases de datos
- **5.1.** Definición de una base de datos relacionada con el escenario organizacional seleccionado (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2.** Identificación de los activos, amenazas y riesgos asociados a la base de datos: información sensible, credenciales, datos personales, registros financieros, información académica, historiales o transacciones y configuraciones críticas.
- **5.3.** Diseño de un esquema básico de control de acceso: usuarios administradores, usuarios operativos, usuarios de consulta, roles y privilegios, principio de mínimo privilegio y restricción de permisos innecesarios.
- **5.4.** Implementación o descripción, según disponibilidad de herramientas, de controles básicos en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin u otra herramienta equivalente: creación de usuarios, asignación de privilegios, revocación de permisos, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos o auditoría.
- **5.5.** Análisis del riesgo de inyección SQL desde un enfoque preventivo (explicación conceptual de cómo se produce la vulnerabilidad y medidas de mitigación): validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas.
- **5.6.** Propuesta de controles avanzados de protección: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, *hardening* del motor de base de datos y separación de ambientes de desarrollo y producción.

---

## Restricción ética y legal aplicable
- Toda práctica, prueba o configuración sobre motores de bases de datos debe realizarse exclusivamente en entornos propios, locales, simulados o autorizados con fines académicos.

---

## Organización de carpetas de esta entrega

- [`documento/`](documento/): Documentación del modelo de base de datos, análisis de riesgos, esquema de control de acceso, enfoque preventivo frente a inyección SQL y controles avanzados.
- [`presentacion/`](presentacion/): Material visual de exposición sobre el análisis y controles de seguridad en bases de datos.
- [`guion-video/`](guion-video/): Guion para presentar los controles básicos y avanzados propuestos e implementados en la base de datos.
- [`evidencias/`](evidencias/): Capturas de pantalla, registros de configuración en el SGBD (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente), respaldos de prueba y auditoría en entorno controlado.
