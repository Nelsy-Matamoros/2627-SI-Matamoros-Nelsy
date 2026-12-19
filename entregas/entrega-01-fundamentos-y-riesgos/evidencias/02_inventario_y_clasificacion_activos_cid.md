# Inventario y Clasificación CID de Activos — Repuestos del Pacífico

Documento de trabajo correspondiente a la **Entrega 01 (Sección 1: apartados 1.2, 1.3 y 1.4)** de la [Guía de Prácticas #01](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf).

> **Aviso metodológico:** **Repuestos del Pacífico** es una empresa **ficticia** creada como entorno organizacional controlado con fines académicos. Toda la trazabilidad sobre el origen de cada dato se detalla en [`05_registro_procedencia_datos.md`](05_registro_procedencia_datos.md) usando la convención: 🟢 Público verificado, 🟣 Generado, 🟢🟣 Mixto y ⚪ Juicio del analista.

---

## 1. Contexto general de la organización (Apartado 1.2)

| Elemento requerido por la guía (`🟢`) | Caracterización para Repuestos del Pacífico | Origen del dato |
| :--- | :--- | :---: |
| **Nombre ficticio de la organización** | Repuestos del Pacífico | 🟣 |
| **Actividad principal** | Comercialización al por menor y por pedido de repuestos y accesorios automotrices multimarca para talleres mecánicos y público general. | 🟣 |
| **Tamaño organizacional** | Pequeña empresa comercial con sede única (local de atención en mostrador, bodega de inventario y oficina administrativa). | 🟣 |
| **Número aproximado de trabajadores** | `16` colaboradores internos. | 🟣 |
| **Número aproximado de usuarios** | `16` usuarios internos con acceso a sistemas administrativos y de punto de venta (`🟣`); estimación de `150` a `300` clientes y talleres externos registrados o recurrentes en el portal web comercial (`⚪`). | 🟣 / ⚪ |
| **Áreas o departamentos** | 1. Gerencia / Administración (`2` personas)<br>2. Ventas y Atención al Cliente (`6` personas)<br>3. Bodega e Inventario (`5` personas)<br>4. Contabilidad y Compras (`2` personas)<br>5. Soporte Técnico / TI (`1` persona) | 🟣 |
| **Personal de TI** | `1` encargado interno de TI con funciones operativas generalistas (soporte a usuarios, red local, equipos y respaldos), con apoyo externo puntual para mantenimiento o alojamiento web. | 🟣 |
| **Servicios tecnológicos utilizados** | Conectividad de red local cableada (LAN) e inalámbrica (Wi-Fi), servicio de internet empresarial, correo electrónico corporativo, alojamiento web/aplicaciones, base de datos comercial y respaldos externos en la nube. | 🟣 |
| **Sistemas de información principales** | Sistema interno de gestión comercial, inventario y facturación (ERP ligero), portal web de catálogo y pedidos en línea (con panel administrativo) y sistema de correo corporativo. | 🟣 |
| **Conectividad interna y externa** | **Interna:** Red LAN cableada para mostrador, administración, contabilidad y servidor, más red inalámbrica (Wi-Fi) para áreas operativas y red separada para invitados. **Externa:** Enlace de acceso a internet protegido por router/firewall perimetral propuesto para comunicación con el portal web, correo, proveedores y respaldos remotos. | 🟣 |
| **Necesidades de protección de la información** | Resguardar la confidencialidad de datos de clientes, proveedores, registros financieros y credenciales; asegurar la integridad del inventario, precios y facturación; y garantizar la disponibilidad y continuidad operativa tanto en mostrador como en el canal web. | 🟢🟣 |

---

## 2. Escala de valoración y criticidad CID (`⚪`)

La Guía de Prácticas #01 establece en el apartado **1.4** (`🟢`) la clasificación de los activos según su importancia considerando **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)**. Para operativizar dicha clasificación en este estudio se adopta la siguiente escala numérica (`⚪`):

- **Valores por dimensión (1 a 3):**
  - `1` (**Bajo**): El compromiso de la dimensión genera un impacto operativo mínimo o acotado, recuperable sin afectación relevante al negocio.
  - `2` (**Medio**): El compromiso genera afectación operativa, administrativa o comercial moderada, con demoras o retrabajos parciales.
  - `3` (**Alto**): El compromiso provoca impacto severo en la operación, pérdidas económicas, afectación legal/contractual o deterioro serio de la confianza de clientes y talleres.
- **Total `C + I + D` (rango de `3` a `9`) y niveles de criticidad (`⚪`):**
  - **`3 – 4` → Bajo**
  - **`5 – 6` → Medio**
  - **`7 – 8` → Alto**
  - **`9` → Crítico**

---

## 3. Inventario y clasificación de activos de información (Apartados 1.3 y 1.4)

El siguiente inventario comprende **14 activos** (`ACT-01` a `ACT-14`) que cubren íntegramente las **9 categorías** establecidas en el apartado **1.3** de la guía (`🟢`):

1. Equipos informáticos (`ACT-01`, `ACT-02`)
2. Servidores (`ACT-03`)
3. Bases de datos (`ACT-04`, `ACT-05`)
4. Aplicaciones web (`ACT-06`, `ACT-07`)
5. Sistemas de autenticación (`ACT-08`)
6. Información sensible (`ACT-09`, `ACT-10`)
7. Redes LAN e inalámbricas (`ACT-11`, `ACT-12`)
8. Dispositivos móviles (`ACT-13`)
9. Servicios en la nube (`ACT-14`)

| ID | Activo de información | Categoría (Guía 1.3) | Descripción en Repuestos del Pacífico | C | I | D | Total (C+I+D) | Criticidad | Justificación breve de la clasificación | Origen del dato |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **ACT-01** | Estaciones de trabajo de mostrador, bodega y administración | Equipos informáticos | Computadoras de escritorio indispensables en ventas/POS, despacho de bodega y contabilidad para operar el sistema comercial, emitir comprobantes y sostener la operación diaria. | 2 | 3 | 3 | **8** | **Alto** | Son equipos indispensables para facturación y atención en mostrador (`D=3`). Aunque los datos maestros residen en el servidor (`C=2` por no alojar la BD completa localmente), estas estaciones son el punto de captura e ingreso operativo: cualquier alteración local en el cliente, sesión o comprobante compromete la exactitud de ventas, precios y movimientos de inventario enviados al servidor (`I=3`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-02** | Laptops de Gerencia y Soporte TI | Equipos informáticos | Equipos portátiles empleados por gerencia para reportes administrativos y por el responsable de TI para tareas de soporte y administración. | 3 | 2 | 2 | **7** | **Alto** | Contienen acceso a reportes financieros y herramientas de gestión técnica (`C=3`); su indisponibilidad o daño parcial es manejable temporalmente (`I=2`, `D=2`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-03** | Servidor principal de aplicaciones y gestión comercial | Servidores | Servidor central que aloja los servicios internos de inventario, facturación y el entorno de aplicaciones comerciales. | 3 | 3 | 3 | **9** | **Crítico** | Concentra la lógica operativa de ventas, bodega y administración; cualquier acceso indebido, alteración o caída paraliza la empresa (`C=3`, `I=3`, `D=3`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-04** | Base de datos comercial, inventario y facturación | Bases de datos | Repositorio relacional principal con catálogo de repuestos, existencias en bodega, precios, ventas, facturas y movimientos de compras. | 3 | 3 | 3 | **9** | **Crítico** | Es el núcleo de datos del negocio: su filtración compromete datos sensibles, su corrupción invalida stock/facturas y su caída detiene ventas (`C=3`, `I=3`, `D=3`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-05** | Base de datos de clientes y pedidos del portal web | Bases de datos | Base de datos vinculada al canal en línea con cuentas de clientes/talleres, historial de cotizaciones y solicitudes de pedido. | 3 | 3 | 2 | **8** | **Alto** | Almacena datos de clientes/talleres y estados de pedidos (`C=3`, `I=3`); si cae temporalmente, la venta presencial continúa en mostrador (`D=2`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-06** | Portal web de catálogo y pedidos en línea | Aplicaciones web | Aplicación web orientada a clientes y talleres para consultar disponibilidad de repuestos y registrar pedidos o cotizaciones. | 2 | 3 | 3 | **8** | **Alto** | La información del catálogo es mayormente comercial pública (`C=2`), pero requiere integridad en precios/pedidos (`I=3`) y disponibilidad continua del canal digital (`D=3`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-07** | Sistema web interno de gestión comercial, inventario y facturación | Aplicaciones web | Interfaz/panel web interno utilizado por ventas, bodega, compras y contabilidad para operar procesos diarios y administrar pedidos web. | 3 | 3 | 3 | **9** | **Crítico** | Integra operaciones internas sensibles, modificaciones de stock, precios y facturación; su compromiso o caída afecta toda la operación diaria (`C=3`, `I=3`, `D=3`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-08** | Sistema de autenticación y gestión de cuentas/roles | Sistemas de autenticación | Mecanismo de inicio de sesión, contraseñas y perfiles de acceso para equipos, sistema interno y panel administrativo web. | 3 | 3 | 3 | **9** | **Crítico** | Controla quién accede a todos los sistemas y datos críticos; su vulneración habilita suplantación o escalamiento y su caída bloquea la operación (`C=3`, `I=3`, `D=3`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-09** | Registros de clientes, proveedores y facturación financiera | Información sensible | Información de contacto y comercial de clientes y talleres, contratos con distribuidores, cuentas por cobrar/pagar e historial de facturas. | 3 | 3 | 2 | **8** | **Alto** | Contiene datos comerciales, financieros y de terceros que requieren alta confidencialidad y exactitud (`C=3`, `I=3`); su consulta es necesaria aunque tolera breves demoras (`D=2`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-10** | Listas de costos, márgenes comerciales y documentación técnica interna | Información sensible | Archivos administrativos con costos de importación/compra, márgenes de utilidad, configuraciones de red y procedimientos internos. | 3 | 2 | 2 | **7** | **Alto** | La exposición de costos, márgenes y configuraciones beneficia a competidores o atacantes (`C=3`); su alteración o indisponibilidad tiene impacto operativo moderado (`I=2`, `D=2`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-11** | Infraestructura de red LAN cableada (router, firewall y switch propuestos) | Redes LAN e inalámbricas | Dispositivos de enrutamiento perimetral, firewall, conmutación cableada y cableado estructurado propuestos dentro del escenario ficticio para interconectar mostrador, oficinas y servidor con internet (no corresponden a equipos reales verificados). | 2 | 3 | 3 | **8** | **Alto** | Un fallo o mala configuración en estos componentes propuestos interrumpiría las estaciones y la salida a internet (`D=3`) o permitiría tráfico no autorizado/manipulado (`I=3`); riesgo moderado de exposición directa (`C=2`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-12** | Red inalámbrica corporativa y de invitados (Punto de acceso Wi-Fi) | Redes LAN e inalámbricas | Punto de acceso inalámbrico para laptops/dispositivos autorizados internos y conectividad básica separada para visitas o clientes en espera. | 2 | 2 | 2 | **6** | **Medio** | Su caída afecta dispositivos móviles/portátiles sin detener puestos cableados (`D=2`); requiere aislamiento y cifrado para evitar accesos laterales (`C=2`, `I=2`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-13** | Dispositivos móviles de coordinación en bodega y ventas | Dispositivos móviles | Teléfonos corporativos o autorizados de uso complementario en bodega y ventas para confirmar despachos, recibir pedidos rápidos y coordinar entregas con talleres. | 2 | 1 | 1 | **4** | **Bajo** | Manejan mensajería y datos de contacto puntuales (`C=2`), pero no alojan bases maestras (`I=1`). A diferencia de `ACT-01` —cuyas estaciones de trabajo son indispensables para la facturación y operación diaria—, estos dispositivos móviles son complementarios y sus funciones pueden realizarse directamente desde las estaciones de trabajo si fallan (`D=1`). | 🟣 (activo) / ⚪ (CID) |
| **ACT-14** | Servicios en la nube (correo corporativo y respaldos externos) | Servicios en la nube | Plataforma de correo electrónico institucional para compras/ventas y repositorio externo para copias de seguridad de información crítica. | 3 | 3 | 2 | **8** | **Alto** | Resguarda comunicaciones comerciales y copias de recuperación esenciales (`C=3`, `I=3`); si falla momentáneamente, la operación local sigue funcionando (`D=2`). | 🟣 (activo) / ⚪ (CID) |

---

## 4. Resumen cuantitativo por nivel de criticidad (`⚪`)

| Nivel de criticidad | Rango C+I+D | Cantidad de activos | Identificadores |
| :--- | :---: | :---: | :--- |
| **Crítico** | `9` | `4` | `ACT-03`, `ACT-04`, `ACT-07`, `ACT-08` |
| **Alto** | `7 – 8` | `8` | `ACT-01`, `ACT-02`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-14` |
| **Medio** | `5 – 6` | `1` | `ACT-12` |
| **Bajo** | `3 – 4` | `1` | `ACT-13` |
| **Total** | — | **14** | `ACT-01` a `ACT-14` |
