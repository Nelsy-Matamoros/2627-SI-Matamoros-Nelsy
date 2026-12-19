# Diagrama inicial del entorno tecnológico — Repuestos del Pacífico

**Entrega:** 01 — Fundamentos y riesgos  
**Sección:** 1 — Contexto organizacional, activos y entorno tecnológico  
**Estado:** Modelo académico propuesto.

> **Advertencia:** Modelo académico ficticio; no representa una red real. Repuestos del Pacífico es una organización ficticia. Los equipos, segmentos, aplicaciones, conexiones y controles descritos son supuestos de diseño para este ejercicio; no representan una infraestructura auditada o verificada.

## 1. Propósito y alcance

El diagrama organiza el escenario en cuatro zonas para facilitar su lectura: usuarios y áreas, red y conectividad, servidor/aplicaciones/datos, e Internet/nube/controles.

- 16 trabajadores distribuidos en cinco áreas.
- Entre 150 y 300 clientes y talleres externos estimados.
- Un responsable interno de TI.
- Una sede única y componentes tecnológicos propuestos.

## 2. Diagrama en Mermaid

```mermaid
flowchart LR
  %% Modelo académico ficticio; no representa una red real.

  subgraph U["1. USUARIOS Y ÁREAS"]
    V["Ventas y atención (6)<br/>PC/POS ACT-01"]
    B["Bodega e inventario (5)<br/>PC ACT-01 + móviles ACT-13"]
    C["Contabilidad y compras (2)<br/>PC ACT-01"]
    G["Gerencia/Administración (2)<br/>laptops ACT-02"]
    T["Soporte TI (1)<br/>laptop ACT-02"]
  end

  subgraph N["2. RED Y CONECTIVIDAD PROPUESTAS"]
    NET(("Internet<br/>simulado"))
    FW["Router + firewall<br/>propuestos ACT-11"]
    SW["Switch LAN<br/>propuesto ACT-11"]
    AP["Punto de acceso Wi-Fi<br/>ACT-12"]
    GUEST["Separación básica<br/>de invitados (asumida)"]
  end

  subgraph S["3. SERVIDOR, APLICACIONES Y DATOS"]
    SRV["Servidor principal<br/>ACT-03"]
    AUTH["Autenticación y roles<br/>ACT-08"]
    APP["Sistema interno: inventario<br/>y facturación ACT-07"]
    DB1[("BD comercial, inventario<br/>y facturación ACT-04")]
    PORTAL["Portal web de catálogo<br/>y pedidos ACT-06"]
    DB2[("BD de clientes<br/>y pedidos ACT-05")]
    INFO["Registros de clientes,<br/>proveedores y facturación ACT-09"]
    DOCS["Costos, márgenes y<br/>documentación técnica ACT-10"]
  end

  subgraph E["4. INTERNET, NUBE Y CONTROLES"]
    CLIENTES["Clientes y talleres<br/>150–300 estimados"]
    MAIL["Correo corporativo<br/>ACT-14"]
    BACKUP["Respaldos externos<br/>ACT-14"]
    EXIST["ASUMIDOS EN EL ESCENARIO<br/>Filtrado perimetral · WPA2<br/>Usuario/contraseña · HTTPS<br/>Respaldos periódicos"]
    PEND["PENDIENTES<br/>VLAN/ACL · MFA · Monitoreo/EDR<br/>Cifrado en reposo/hardening<br/>Control físico y pruebas de restauración"]
  end

  CLIENTES --> NET --> FW
  FW --> SW
  SW --> V
  SW --> B
  SW --> C
  SW --> SRV
  SW --> AP
  AP --> G
  AP --> T
  AP --> B
  AP --> GUEST
  SRV --> AUTH --> APP
  APP --> DB1
  DB1 --> INFO
  DB1 --> DOCS
  FW --> PORTAL
  PORTAL --> DB2
  PORTAL -.->|"sincronización propuesta"| APP
  FW --> MAIL
  FW --> BACKUP

  classDef users fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:1.5px;
  classDef network fill:#e2e8f0,stroke:#475569,color:#0f172a,stroke-width:1.5px;
  classDef systems fill:#fef3c7,stroke:#b45309,color:#451a03,stroke-width:1.5px;
  classDef cloud fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:1.5px;
  classDef assumed fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:1.5px;
  classDef pending fill:#ffedd5,stroke:#c2410c,color:#7c2d12,stroke-dasharray:5 4,stroke-width:1.5px;

  class V,B,C,G,T,CLIENTES users;
  class NET,FW,SW,AP,GUEST,SRV,AUTH,APP,PORTAL network;
  class DB1,DB2,INFO,DOCS systems;
  class MAIL,BACKUP cloud;
  class EXIST assumed;
  class PEND pending;

```

## 3. Leyenda

| Color/estilo | Significado |
|---|---|
| Azul | Usuarios y áreas organizacionales. |
| Gris | Red, equipos y componentes tecnológicos propuestos. |
| Amarillo | Bases de datos e información. |
| Violeta | Internet y servicios externos/nube. |
| Verde | Controles asumidos únicamente para el escenario académico. |
| Naranja discontinuo | Controles pendientes de implementar. |
| Flecha continua | Flujo operativo propuesto. |
| Flecha discontinua | Sincronización propuesta entre portal y sistema interno. |

## 4. Correspondencia con los activos

| Activo | Representación |
|---|---|
| `ACT-01` | Estaciones de trabajo de ventas, bodega, contabilidad y administración. |
| `ACT-02` | Laptops de Gerencia/Administración y Soporte TI. |
| `ACT-03` | Servidor principal propuesto. |
| `ACT-04` | Base de datos comercial, inventario y facturación. |
| `ACT-05` | Base de datos de clientes y pedidos del portal. |
| `ACT-06` | Portal web de catálogo y pedidos. |
| `ACT-07` | Sistema interno de gestión comercial, inventario y facturación. |
| `ACT-08` | Sistema de autenticación y gestión de cuentas/roles. |
| `ACT-09` | Registros de clientes, proveedores y facturación financiera. |
| `ACT-10` | Listas de costos, márgenes y documentación técnica interna. |
| `ACT-11` | Router, firewall y switch LAN propuestos; no son equipos reales verificados. |
| `ACT-12` | Punto de acceso y red Wi-Fi corporativa/de invitados. |
| `ACT-13` | Dispositivos móviles complementarios de bodega y ventas. |
| `ACT-14` | Correo corporativo y repositorio externo de respaldos en la nube. |

## 5. Flujos principales

1. **Acceso externo:** clientes y talleres acceden a Internet y, mediante el perímetro propuesto, al portal web (`ACT-06`), que consulta su base de datos (`ACT-05`).
2. **Operación interna:** las estaciones (`ACT-01`) utilizan la LAN propuesta (`ACT-11`) para acceder al sistema interno (`ACT-07`) y a la base de datos comercial (`ACT-04`).
3. **Autenticación:** el acceso al sistema interno se valida mediante cuentas y roles (`ACT-08`).
4. **Sincronización portal–sistema interno:** el intercambio de pedidos y disponibilidad entre el portal (`ACT-06`/`ACT-05`) y el sistema interno (`ACT-07`) es una conexión lógica propuesta, no una integración real verificada.
5. **Wi-Fi:** las laptops (`ACT-02`) y los móviles complementarios (`ACT-13`) utilizan el punto de acceso (`ACT-12`). La separación básica de invitados se asume en el escenario y no equivale a segmentación avanzada.
6. **Servicios externos:** el perímetro permite, según el modelo, el uso de correo y el envío de respaldos al servicio en la nube (`ACT-14`).

## 6. Controles asumidos y controles pendientes

**Importante:** los controles indicados como existentes son supuestos didácticos del estado inicial ficticio. No han sido comprobados en una organización real.

| Controles asumidos en el escenario | Controles pendientes |
|---|---|
| Filtrado perimetral básico en router/firewall propuesto (`ACT-11`). | Segmentación avanzada mediante VLAN y ACL entre áreas, servidores y Wi-Fi. |
| WPA2 y separación básica de invitados (`ACT-12`). | MFA para administración, TI y servicios en la nube. |
| Autenticación mediante usuario/contraseña y perfiles (`ACT-08`). | Monitoreo centralizado de registros/eventos y protección EDR. |
| HTTPS para el portal (`ACT-06`). | Cifrado en reposo de bases de datos/documentos y hardening. |
| Copias periódicas hacia almacenamiento externo (`ACT-14`). | Control formal de acceso físico al servidor y pruebas periódicas de restauración. |

La separación básica de invitados se considera una medida inicial asumida. La segmentación mediante VLAN y ACL es una mejora más completa y permanece pendiente.

## 7. Consideraciones y límites

- No se incluyen direcciones IP, dominios, credenciales ni datos reales.
- El router, firewall, switch, servidor, aplicaciones y demás componentes son propuestos para el caso ficticio.
- Los controles iniciales son supuestos académicos para identificar brechas y desarrollar posteriormente el análisis de riesgos.
- Este diagrama no autoriza ni requiere realizar pruebas sobre redes o sistemas reales.

## 8. Relación con las siguientes secciones

El modelo sirve como referencia para identificar activos, dependencias, superficies de exposición y controles que se analizarán en los fundamentos, las medidas de seguridad y la matriz de riesgos.
