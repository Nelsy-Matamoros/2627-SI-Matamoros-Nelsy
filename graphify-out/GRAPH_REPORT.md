# Graph Report - 2627-SI-Matamoros-Nelsy  (2026-12-16)

## Corpus Check
- Corpus is ~6,350 words - fits in a single context window. You may not need a graph.

## Summary
- 100 nodes · 120 edges · 8 communities (7 shown, 1 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 15 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Estructura del Proyecto y Entregas
- Bases de Datos y Redes
- Seguridad Web y Propuesta Integral
- Marco Académico y Estándares UEA
- Controles Web, BD y Ética
- Activos, Principios CID y Riesgos
- Análisis de Tráfico y Monitoreo

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (32 horas, Semanas 1-15)` - 16 edges
2. `Seguridad para Sistemas Web` - 13 edges
3. `Guía de Prácticas #01: Seguridad Informática` - 9 edges
4. `Seguridad en Bases de Datos` - 9 edges
5. `Análisis de Tráfico, Monitoreo y Evidencias Técnicas` - 9 edges
6. `Seguridad en Redes LAN e Inalámbricas` - 8 edges
7. `Entrega 01: Fundamentos y Gestión de Riesgos` - 7 edges
8. `Activos de Información` - 7 edges
9. `Entrega 02: Seguridad para Sistemas Web` - 5 edges
10. `Entrega 03: Seguridad en Bases de Datos` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Sección 8: Propuesta Integral de Seguridad Informática` --references--> `Principios Transversales de Seguridad (CID, Trazabilidad y Continuidad)`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → README.md
- `Laboratorio Web Controlado y Revisión Básica de Seguridad` --conceptually_related_to--> `Restricciones Éticas y Legales en Entornos Controlados`  [INFERRED]
  entregas/entrega-02-seguridad-web/README.md → README.md
- `Sección 5: Seguridad en Bases de Datos` --references--> `Motores de Base de Datos (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin)`  [EXTRACTED]
  entregas/entrega-03-seguridad-bases-datos/README.md → README.md
- `Entrega 01: Fundamentos y Gestión de Riesgos` --cites--> `Guía de Prácticas #01 (32 horas, Semanas 1-15)`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → README.md
- `Entrega 02: Seguridad para Sistemas Web` --cites--> `Guía de Prácticas #01 (32 horas, Semanas 1-15)`  [EXTRACTED]
  entregas/entrega-02-seguridad-web/README.md → README.md

## Hyperedges (group relationships)
- **Dominios Técnicos de la Propuesta Integral de Seguridad** — entregas_entrega_01_fundamentos_y_riesgos_readme_seccion_1_entorno_activos, entregas_entrega_02_seguridad_web_readme_seccion_4_seguridad_web, entregas_entrega_03_seguridad_bases_datos_readme_seccion_5_seguridad_bd, entregas_entrega_04_redes_y_propuesta_final_readme_seccion_6_redes_lan_wlan, entregas_entrega_04_redes_y_propuesta_final_readme_seccion_7_analisis_trafico [EXTRACTED 1.00]
- **Secuencia Progresiva e Integrada de Entregas (01 a 04)** — entregas_entrega_01_fundamentos_y_riesgos_readme_entrega_01, entregas_entrega_02_seguridad_web_readme_entrega_02, entregas_entrega_03_seguridad_bases_datos_readme_entrega_03, entregas_entrega_04_redes_y_propuesta_final_readme_entrega_04 [EXTRACTED 1.00]
- **Principios Fundamentales de Seguridad de la Información** — guia_guia_practicas_01_seguridad_informatica_confidencialidad, guia_guia_practicas_01_seguridad_informatica_integridad, guia_guia_practicas_01_seguridad_informatica_disponibilidad, guia_guia_practicas_01_seguridad_informatica_trazabilidad, guia_guia_practicas_01_seguridad_informatica_continuidad_de_servicios [EXTRACTED 1.00]
- **Estrategia Transversal de Prevención de Inyección SQL** — guia_guia_practicas_01_seguridad_informatica_inyeccion_sql, guia_guia_practicas_01_seguridad_informatica_consultas_preparadas, guia_guia_practicas_01_seguridad_informatica_principio_minimo_privilegio, guia_guia_practicas_01_seguridad_informatica_seguridad_sistemas_web, guia_guia_practicas_01_seguridad_informatica_seguridad_bases_de_datos [INFERRED 0.85]
- **Integración de Fases en la Propuesta Integral de Seguridad Informática** — guia_guia_practicas_01_seguridad_informatica_activos_de_informacion, guia_guia_practicas_01_seguridad_informatica_matriz_de_riesgos, guia_guia_practicas_01_seguridad_informatica_seguridad_sistemas_web, guia_guia_practicas_01_seguridad_informatica_seguridad_bases_de_datos, guia_guia_practicas_01_seguridad_informatica_seguridad_redes_lan_inalambricas, guia_guia_practicas_01_seguridad_informatica_propuesta_integral_seguridad [EXTRACTED 1.00]

## Communities (8 total, 1 thin omitted)

### Community 0 - "Estructura del Proyecto y Entregas"
Cohesion: 0.13
Nodes (20): Entrega 01: Fundamentos y Gestión de Riesgos, Sección 1: Caracterización del Entorno Organizacional y Activos, Sección 2: Fundamentos, Modelos y Estándares de Seguridad, Sección 3: Gestión del Riesgo, Amenazas y Vulnerabilidades, Entrega 02: Seguridad para Sistemas Web, Entrega 03: Seguridad en Bases de Datos, Entrega 04: Redes LAN/Inalámbricas, Monitoreo y Propuesta Final, Sección 6: Seguridad en Redes LAN e Inalámbricas (+12 more)

### Community 1 - "Bases de Datos y Redes"
Cohesion: 0.13
Nodes (12): Cifrado WPA2 / WPA3, Cisco Packet Tracer, EVE-NG, GNS3, Inyección SQL, MariaDB, MySQL, phpMyAdmin (+4 more)

### Community 2 - "Seguridad Web y Propuesta Integral"
Cohesion: 0.16
Nodes (11): Burp Suite Community, Control de Acceso Roto, Cross-Site Scripting (XSS), DVWA, OWASP, OWASP Juice Shop, OWASP ZAP, Plan Básico de Respuesta ante Incidentes (+3 more)

### Community 3 - "Marco Académico y Estándares UEA"
Cohesion: 0.20
Nodes (11): Asignatura Seguridad Informática (UEA-L-UFPTI-015), Aula Virtual (Moodle) UEA, Carrera de Ingeniería en Telecomunicaciones e Informática, Guía de Prácticas #01: Seguridad Informática, ISO/IEC 27001, ISO/IEC 27002, Kali Linux, Marco de Ciberseguridad NIST (+3 more)

### Community 4 - "Controles Web, BD y Ética"
Cohesion: 0.18
Nodes (7): Laboratorio Web Controlado y Revisión Básica de Seguridad, Sección 4: Seguridad para Sistemas Web, Superficie de Ataque Web y Vulnerabilidades Críticas OWASP, Controles Avanzados, Respaldo y Hardening de BD, Sección 5: Seguridad en Bases de Datos, Ecosistema OWASP (Buenas Prácticas, ZAP, Juice Shop, DVWA, WebGoat), Motores de Base de Datos (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin)

### Community 5 - "Activos, Principios CID y Riesgos"
Cohesion: 0.18
Nodes (8): Activos de Información, Draw.io, Gestión del Riesgo, Amenazas y Vulnerabilidades, Lucidchart, Malware, Matriz de Riesgos, Phishing e Ingeniería Social, Microsoft Visio

### Community 6 - "Análisis de Tráfico y Monitoreo"
Cohesion: 0.20
Nodes (9): Análisis de Tráfico, Monitoreo y Evidencias Técnicas, ARP, DHCP, DNS, HTTP, HTTPS / TLS, ICMP, Wazuh (+1 more)

## Knowledge Gaps
- **34 isolated node(s):** `Universidad Estatal Amazónica (UEA)`, `Sección 1: Caracterización del Entorno Organizacional y Activos`, `Superficie de Ataque Web y Vulnerabilidades Críticas OWASP`, `Controles Avanzados, Respaldo y Hardening de BD`, `Segmentación VLAN, ACLs y Seguridad Inalámbrica WPA2/WPA3` (+29 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 46 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Seguridad para Sistemas Web` connect `Seguridad Web y Propuesta Integral` to `Bases de Datos y Redes`, `Análisis de Tráfico y Monitoreo`?**
  _High betweenness centrality (0.182) - this node is a cross-community bridge._
- **What connects `Universidad Estatal Amazónica (UEA)`, `Sección 1: Caracterización del Entorno Organizacional y Activos`, `Superficie de Ataque Web y Vulnerabilidades Críticas OWASP` to the rest of the system?**
  _34 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Estructura del Proyecto y Entregas` be split into smaller, more focused modules?**
  _Cohesion score 0.13043478260869565 - nodes in this community are weakly interconnected._
- **Why does `Seguridad en Bases de Datos` connect `Bases de Datos y Redes` to `Seguridad Web y Propuesta Integral`?**
  _High betweenness centrality (0.166) - this node is a cross-community bridge._
- **Should `Bases de Datos y Redes` be split into smaller, more focused modules?**
  _Cohesion score 0.1323529411764706 - nodes in this community are weakly interconnected._
- **Why does `Seguridad en Redes LAN e Inalámbricas` connect `Bases de Datos y Redes` to `Marco Académico y Estándares UEA`?**
  _High betweenness centrality (0.137) - this node is a cross-community bridge._