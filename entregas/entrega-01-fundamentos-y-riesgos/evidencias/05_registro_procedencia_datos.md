# Registro de Procedencia de Datos — Entrega 01

Este documento registra de forma transparente la procedencia de toda la información utilizada en la **Entrega 01** para el escenario **Repuestos del Pacífico**, garantizando la separación entre información verificable de la guía académica, datos generados para la empresa ficticia y valoraciones técnicas del analista.

> **Declaración de integridad:** **Repuestos del Pacífico** es una empresa **100 % ficticia**. No se han utilizado ni inventado fuentes públicas reales atribuidas a la empresa (como RUC, razón social registrada, direcciones físicas reales, dominios web activos o estados financieros públicos).

---

## 1. Convención de etiquetas

| Etiqueta | Significado | Criterio de aplicación |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Información verificada directamente en el documento oficial de la guía de prácticas o en la documentación base del repositorio. |
| 🟣 | **Generado** | Atributos, procesos, roles, cantidades y activos creados específicamente para modelar el escenario ficticio controlado de Repuestos del Pacífico. |
| 🟢🟣 | **Mixto** | Requisitos o categorías tomadas de la guía oficial (`🟢`) adaptadas al contexto específico de la organización ficticia (`🟣`). |
| ⚪ | **Juicio del analista** | Estimaciones operativas, escalas numéricas, calificaciones C/I/D, niveles de criticidad y justificaciones técnicas elaboradas por el equipo/analista. |

---

## 2. Registro de datos públicos verificables (`🟢`)

| ID | Elemento / Dato verificado | Contenido utilizado | Fuente verificable en el PDF | Ubicación en el proyecto |
| :---: | :--- | :--- | :--- | :--- |
| **PUB-01** | Institución, carrera y asignatura | Universidad Estatal Amazónica (UEA), carrera de Ingeniería en Telecomunicaciones e Informática, asignatura Seguridad Informática (`UEA-L-UFPTI-015`), Guía de Prácticas #01 (N° Práctica 1, 32 horas, Prácticas Experimentales de Escritorio). | [`Guia_Practicas_01_Seguridad_Informatica.pdf`](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Pág. 1 (Ficha de la práctica e Introducción) | `README.md` principal y Entrega 01 |
| **PUB-02** | Selección de entorno ficticio o realista | Autorización expresa para seleccionar un entorno organizacional ficticio o realista (incluyendo *empresa comercial* como ejemplo). | [`Guia_Practicas_01_Seguridad_Informatica.pdf`](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Pág. 2 (Actividades a desarrollar, Sección 1, Apartado 1.1) | `02_inventario_y_clasificacion_activos_cid.md` |
| **PUB-03** | Campos obligatorios del contexto general | Nombre ficticio de la organización, actividad principal, número aproximado de usuarios, áreas o departamentos, servicios tecnológicos utilizados, sistemas de información principales, conectividad interna y externa y necesidades de protección de la información. | [`Guia_Practicas_01_Seguridad_Informatica.pdf`](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Pág. 2 (Actividades a desarrollar, Sección 1, Apartado 1.2) | `02_inventario_y_clasificacion_activos_cid.md` (Sección 1) |
| **PUB-04** | Categorías de activos de información | Equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica). | [`Guia_Practicas_01_Seguridad_Informatica.pdf`](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Pág. 2 (Actividades a desarrollar, Sección 1, Apartado 1.3) | `02_inventario_y_clasificacion_activos_cid.md` (Sección 3) |
| **PUB-05** | Criterios de clasificación de activos | Clasificar los activos según su importancia para la organización considerando criterios de confidencialidad, integridad y disponibilidad. | [`Guia_Practicas_01_Seguridad_Informatica.pdf`](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Pág. 2 (Actividades a desarrollar, Sección 1, Apartado 1.4) | `02_inventario_y_clasificacion_activos_cid.md` (Secciones 2 y 3) |
| **PUB-06** | Restricciones éticas y legales | Desarrollo bajo principios éticos, académicos y legales, evitando cualquier prueba, escaneo, acceso o intervención sobre sistemas reales sin autorización expresa; uso de herramientas estrictamente en entornos propios, simulados, controlados o autorizados. | [`Guia_Practicas_01_Seguridad_Informatica.pdf`](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Pág. 1 (Introducción), Pág. 4 (Apartados 4.5 y 4.6), Pág. 6 (Apartado 7.1) y Pág. 8 (Conclusiones) | `README.md` principal y guías de entregas |

---

## 3. Registro de datos generados del escenario ficticio (`🟣`)

| ID | Elemento generado | Valor definido para Repuestos del Pacífico | Propósito en el proyecto | Ubicación en el proyecto |
| :---: | :--- | :--- | :--- | :--- |
| **GEN-01** | Identidad y giro comercial | Nombre ficticio *Repuestos del Pacífico*; comercialización de repuestos y accesorios automotrices multimarca para talleres y público general. | Establecer el escenario organizacional controlado (Apartado 1.1). | `02_inventario_y_clasificacion_activos_cid.md` (Sección 1) |
| **GEN-02** | Estructura física y tamaño | Pequeña empresa comercial de una sola sede operativa (mostrador, bodega y área administrativa). | Delimitar el alcance de activos físicos, red y procesos. | `02_inventario_y_clasificacion_activos_cid.md` (Sección 1) |
| **GEN-03** | Trabajadores, áreas y personal TI | `16` trabajadores distribuidos en `5` áreas (Gerencia/Administración `2`, Ventas `6`, Bodega `5`, Contabilidad/Compras `2`, Soporte Técnico/TI `1`). | Cuantificar usuarios internos, roles operativos y capacidad técnica de TI. | `02_inventario_y_clasificacion_activos_cid.md` (Sección 1) |
| **GEN-04** | Procesos y servicios comerciales | Venta presencial en mostrador, catálogo y pedidos web, gestión de inventario, compras a proveedores y facturación/cobranza. | Relacionar los activos tecnológicos con los procesos críticos del negocio. | Propuesta organizacional y `02_inventario_y_clasificacion_activos_cid.md` |
| **GEN-05** | Servicios, sistemas y conectividad | ERP ligero interno, portal web de catálogo/pedidos, motor de base de datos relacional, red LAN cableada (router, firewall y switch propuestos), Wi-Fi corporativo/invitados, internet empresarial y servicios en la nube (correo y respaldos). | Base descriptiva para el inventario de activos y futuros diagramas/análisis. | `02_inventario_y_clasificacion_activos_cid.md` (Secciones 1 y 3) |
| **GEN-06** | Catálogo de 14 activos (`ACT-01` a `ACT-14`) | Definición específica de cada activo tecnológico e informativo dentro de la operación ficticia de Repuestos del Pacífico. | Cubrir todas las categorías del apartado 1.3 para su evaluación CID. | `02_inventario_y_clasificacion_activos_cid.md` (Sección 3) |

---

## 4. Registro de elementos mixtos (`🟢🟣`) y valoraciones del analista (`⚪`)

| ID | Elemento | Tipo | Descripción del criterio aplicado | Ubicación en el proyecto |
| :---: | :--- | :---: | :--- | :--- |
| **MIX-01** | Necesidades de protección de la información | 🟢🟣 | Integra los principios exigidos por la guía (confidencialidad, integridad, disponibilidad, trazabilidad y continuidad `🟢`) aplicados a ventas, inventario, facturación y portal web de Repuestos del Pacífico (`🟣`). | `02_inventario_y_clasificacion_activos_cid.md` (Sección 1) |
| **MIX-02** | Mapeo de activos `ACT-01`..`ACT-14` en 9 categorías | 🟢🟣 | Asocia las 9 categorías obligatorias del apartado 1.3 de la guía (`🟢`) con los activos concretos definidos para la empresa ficticia (`🟣`). | `02_inventario_y_clasificacion_activos_cid.md` (Sección 3) |
| **ANA-01** | Estimación de usuarios externos del portal | ⚪ | Rango estimado de `150` a `300` clientes y talleres mecánicos recurrentes para dimensionar la exposición del canal web en una pequeña empresa comercial. | `02_inventario_y_clasificacion_activos_cid.md` (Sección 1) |
| **ANA-02** | Escala numérica CID (`1–3`) y umbrales (`3–9`) | ⚪ | Definición de la escala `1` (Bajo), `2` (Medio), `3` (Alto) y rangos de criticidad (`3–4` Bajo, `5–6` Medio, `7–8` Alto, `9` Crítico) para aplicar el apartado 1.4 de la guía de forma cuantitativa y trazable. | `02_inventario_y_clasificacion_activos_cid.md` (Sección 2) |
| **ANA-03** | Calificaciones C, I, D y justificaciones de `ACT-01` a `ACT-14` | ⚪ | Asignación individual de puntajes C/I/D, cálculo total `C+I+D`, nivel de criticidad y justificación operativa de impacto para cada uno de los 14 activos. | `02_inventario_y_clasificacion_activos_cid.md` (Sección 3) |
