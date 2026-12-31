# INFORME DE AVANCE N° 01 — GUÍA DE PRÁCTICAS #01

## 1. Datos Informativos

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad de Organización Curricular** | Profesional |
| **Práctica** | Guía de Prácticas #01 — Entrega Parcial 01 (Secciones 1, 2 y 3) |
| **Título** | Caracterización organizacional, clasificación de activos de información, análisis de fundamentos/estándares y gestión inicial de riesgos en el GAD Municipal del Cantón Camilo Ponce Enríquez |
| **Estudiantes** | Jorge Ramírez y Denisis Portilla |
| **Modalidad** | Grupal — Prácticas Experimentales de Escritorio (documental, sin pruebas activas) |
| **Fecha** | 19 de diciembre de 2026 |

---

## 2. Introducción

La seguridad de la información en las instituciones públicas locales constituye un componente estratégico para garantizar la continuidad de los servicios ciudadanos, la exactitud de los registros tributarios y el cumplimiento de la normativa vigente. En el Ecuador, la entrada en vigencia de la Ley Orgánica de Protección de Datos Personales (Asamblea Nacional del Ecuador, 2021) y la actualización de la Ley Orgánica de Transparencia y Acceso a la Información Pública (Asamblea Nacional del Ecuador, 2023) exigen a los Gobiernos Autónomos Descentralizados (GAD) resguardar la confidencialidad, integridad y disponibilidad de la información que administran.

A nivel metodológico, el diseño de controles proporcionales a la realidad de un municipio cantonal requiere alinear estándares internacionales reconocidos, tales como ISO/IEC 27001 e ISO/IEC 27002:2022 para la gestión y selección de controles de seguridad (International Organization for Standardization [ISO], 2022a, 2022b), junto con el Marco de Ciberseguridad NIST CSF 2.0 para estructurar la gobernanza, identificación, protección, detección y recuperación ante incidentes (National Institute of Standards and Technology [NIST], 2024).

El presente informe corresponde a la **Entrega 01 (Secciones 1, 2 y 3)** de la Guía de Prácticas #01 y aborda de manera estrictamente documental el estudio del **GAD Municipal del Cantón Camilo Ponce Enríquez** (Provincia del Azuay), combinando información pública verificable de su portal institucional y reportes LOTAIP (noviembre de 2026) con un modelo académico conservador para su infraestructura interna.

---

## 3. Objetivos

### 3.1 Objetivo General
Analizar el entorno organizacional, clasificar los activos de información, relacionar los fundamentos y estándares de seguridad informática y elaborar la matriz inicial de riesgos del GAD Municipal del Cantón Camilo Ponce Enríquez mediante un enfoque documental ético y controlado.

### 3.2 Objetivos Específicos
1. Caracterizar la estructura orgánica, servicios municipales, sistemas de información y activos críticos del GAD bajo criterios de confidencialidad, integridad y disponibilidad (CID).
2. Elaborar un diagrama general inicial del entorno tecnológico como modelo académico que represente los flujos externos, la red interna y las brechas de control.
3. Aplicar los conceptos fundamentales de seguridad informática, estándares internacionales (ISO/IEC 27001/27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1) y controles físicos/lógicos acordes a la realidad presupuestaria municipal.
4. Construir y priorizar una matriz de riesgos 5×5 con su mapa de calor y hoja de ruta de tratamiento a corto y mediano plazo.

---

## 4. Desarrollo

### 4.1 Escenario de Trabajo y Convención de Datos
Las actividades se desarrollaron en modalidad experimental de escritorio, sin ejecutar escaneos, pruebas de intrusión ni accesos no autorizados sobre los sistemas reales del GAD. Se adoptó la **Opción C (Institución real con datos públicos)** con la siguiente convención de trazabilidad:

- 🟢 **Público verificado:** Información observable en `https://www.camiloponce.gob.ec/camiloponce2020/` y en el Portal Nacional de Transparencia (`https://transparencia.dpe.gob.ec/entidades/811#`, período **noviembre 2026**).
- 🟣 **Generado (modelo académico):** Topología interna de red, servidores locales, dimensionamiento de usuarios y controles internos supuestos de forma realista.
- 🟢🟣 **Mixto:** Activo cuya existencia es pública, pero cuya configuración interna es modelada académicamente.
- ⚪ **Juicio del analista:** Valoraciones CID, probabilidad, impacto y priorización de riesgos.

Para proteger la privacidad institucional, se excluyeron nombres de funcionarios, correos personales, remuneraciones individuales, credenciales y direcciones IP internas reales.

### 4.2 Procedimiento Metodológico
1. **Recopilación en fuentes abiertas:** Revisión del portal web municipal (menú de sistemas, servicios y organigrama) y del Portal Nacional de Transparencia DPE (Entidad 811, publicado al 15/12/2026 hasta noviembre 2026).
2. **Inventario y clasificación CID:** Identificación de 15 activos distribuidos en las 9 categorías de la guía y valoración en escala 1–3 por cada pilar.
3. **Modelado arquitectónico inicial:** Construcción del diagrama general en Mermaid y archivo editable `.drawio`, rotulado explícitamente como modelo académico.
4. **Mapeo de estándares y controles:** Relación de brechas observadas/modeladas con controles reales de ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1.
5. **Evaluación y priorización de riesgos:** Construcción de una matriz 5×5 con 14 riesgos (`R-01` a `R-14`), mapa de calor y hoja de ruta en tres horizontes temporales.

---

## 5. Resultados

### 5.1 Sección 1 — Caracterización Organizacional, Activos CID y Diagrama Inicial

#### Contexto General (🟢 / 🟣)
- **Organización:** GAD Municipal del Cantón Camilo Ponce Enríquez (Azuay, Ecuador) 🟢.
- **Áreas principales (Numeral 1.1, Nov 2026):** Procesos Gobernantes (Concejo Municipal, Alcaldía), Asesoría (Procuraduría Síndica, Planificación, Despacho, Comunicación), Apoyo (Talento Humano, Dirección Financiera, Dirección Administrativa con la **Unidad de Informática / Tecnologías y Sistemas de Información** —Jefe y Analista—), Agregadores de Valor (Obras Públicas, Control Municipal y Tránsito / Avalúos y Catastros, Gestión Ambiental y Servicios Públicos, Desarrollo Social, Registro de la Propiedad, Consejo de Protección de Derechos) y Desconcentrados (Empresa Pública, Bomberos) 🟢.
- **Usuarios estimados:** ~140–180 usuarios internos y ciudadanos del cantón 🟣.
- **Sistemas identificados:** Portal Web Joomla (`camiloponce.gob.ec`), Webmail (`webmail.camiloponce.gob.ec`), Portal Ciudadano (`portal.camiloponce.gob.ec`, donde se observó pasivamente error de certificado TLS `ERR_CERT_DATE_INVALID` 🟢), Sistema **e-GOB** (`egob.camiloponce.gob.ec`), Sistema **SIIM** (recaudación y títulos de crédito), sistema interno de control de asistencia y Portal DPE LOTAIP (`entidades/811`) 🟢.
- **Nota presupuestaria (Numeral 8, Nov 2026):** Se registraron 5 procesos de contratación pública en noviembre de 2026, ninguno orientado a TI o ciberseguridad 🟢, lo que fundamenta proponer controles de bajo costo inicial.

#### Resumen de Clasificación CID (15 Activos en 9 Categorías)

| Nivel de Criticidad | Rango (`C+I+D`) | Cantidad | Activos Representativos |
| :---: | :---: | :-: | :--- |
| 🔴 **Crítico** | `8–9` | **8** | `ACT-01` BD SIIM, `ACT-02` e-GOB, `ACT-03` Identidades, `ACT-04` Datos LOPDP, `ACT-05` Servidor Interno, `ACT-06` Red LAN/Wi-Fi, `ACT-07` Portal Ciudadano, `ACT-11` NAS/Respaldo |
| 🟠 **Alto** | `6–7` | **6** | `ACT-08` Portal Joomla, `ACT-09` Webmail, `ACT-10` Actas/Contratos, `ACT-12` PCs, `ACT-13` BD Asistencia, `ACT-14` Portal DPE LOTAIP |
| 🟡 **Medio** | `4–5` | **1** | `ACT-15` Dispositivos Móviles / BYOD |

El inventario completo con justificaciones individuales se encuentra en [`evidencias/02_inventario_y_clasificacion_activos_cid.md`](../evidencias/02_inventario_y_clasificacion_activos_cid.md) y el diagrama general del entorno (modelo académico, no representa la red real) en [`evidencias/03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md).

---

### 5.2 Sección 2 — Fundamentos, Estándares y Controles

Se aplicaron los **8 conceptos de seguridad informática** (confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios) a la operación real del GAD (protección de recaudación en SIIM, trámites en e-GOB, cumplimiento LOPDP/LOTAIP y disponibilidad del Portal Ciudadano).

Asimismo, se alineó el caso con:

- **ISO/IEC 27001:2022** (cláusulas 4, 6, 8 y 9) e **ISO/IEC 27002:2022** (controles `5.1`, `5.15`, `5.17`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`).
- **NIST CSF 2.0** (`GV.OC-01`, `ID.AM-01`, `ID.RA-01`, `PR.AA-01/03`, `PR.DS-01/11`, `PR.PS-02`, `DE.CM-01`, `RC.RP-01`).
- **CIS Controls v8 IG1** (`CIS 1`–`CIS 8`, `CIS 10`, `CIS 11`, `CIS 14`), priorizando medidas de alto impacto y bajo costo: respaldo 3-2-1 desconectado, MFA en cuentas críticas, renovación automática de certificados TLS y segmentación VLAN/Wi-Fi.

El detalle de las 10 medidas físicas/lógicas, la tabla relacional completa y la justificación costo–esfuerzo consta en [`evidencias/04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md).

---

### 5.3 Sección 3 — Matriz de Riesgos y Priorización

Se evaluaron **14 riesgos (`R-01` a `R-14`)** en matriz 5×5 (`NR = Probabilidad × Impacto`):

- 🔴 **5 Riesgos Críticos (`16–25`):**
  - `R-01` (NR=20): Ransomware sobre BD SIIM / Servidores / NAS sin copia 3-2-1 aislada.
  - `R-02` (NR=20): Robo de credenciales en Identidades / e-GOB / Webmail sin MFA.
  - `R-04` (NR=20): Interrupción de servicio en Portal Ciudadano por certificado TLS vencido (`ERR_CERT_DATE_INVALID` 🟢).
  - `R-03` (NR=16): Phishing e ingeniería social sobre Webmail institucional.
  - `R-05` (NR=16): Propagación lateral en red LAN plana sin VLANs ni aislamiento Wi-Fi.
- 🟠 **5 Riesgos Altos (`10–15`):** `R-07` (NR=15, fuga LOPDP), `R-08` (NR=15, fraude/alteración en SIIM), `R-06` (NR=12, defacement Joomla), `R-09` (NR=12, malware vía USB) y `R-10` (NR=12, acceso Wi-Fi no autorizado).
- 🟡 **4 Riesgos Moderados (`5–9`):** `R-11` (NR=9), `R-13` (NR=9), `R-14` (NR=8) y `R-12` (NR=6).

#### Hoja de Ruta Priorizada
- **0–30 días (Inmediato):** Renovación automática TLS en Portal Ciudadano (`R-04`), respaldo 3-2-1 offline para SIIM (`R-01`), activación de MFA en cuentas críticas/Webmail (`R-02`) y campaña anti-phishing + SPF/DKIM/DMARC (`R-03`).
- **1–3 meses (Corto plazo):** Segmentación VLAN y Wi-Fi invitados (`R-05`, `R-10`), mínimo privilegio y auditoría en SIIM (`R-07`, `R-08`), parcheo mensual y bloqueo USB (`R-06`, `R-09`).
- **3–6 meses (Mediano plazo):** Políticas formales de seguridad y BYOD (`R-11`, `R-13`) e integración de BD de asistencia y UPS (`R-12`, `R-14`).

---

## 6. Conclusiones Parciales

1. La combinación de fuentes abiertas oficiales (portal institucional y LOTAIP noviembre 2026) con un modelo académico conservador permitió caracterizar con realismo los 15 activos clave del GAD Municipal de Camilo Ponce Enríquez, destacando la criticidad de **SIIM** (`ACT-01`), **e-GOB** (`ACT-02`), el directorio de identidades (`ACT-03`) y el **Portal Ciudadano** (`ACT-07`).
2. La observación pasiva del certificado TLS vencido en el Portal Ciudadano (`ERR_CERT_DATE_INVALID`) y la ausencia de procesos de contratación de ciberseguridad en LOTAIP noviembre 2026 evidencian que las mejoras iniciales deben enfocarse en controles preventivos y correctivos de bajo costo y rápida implementación (CIS Controls v8 IG1).
3. La matriz 5×5 identificó 5 riesgos críticos (`NR ≥ 16`) cuya mitigación en los primeros 30 días reduce de forma sustancial la exposición a ransomware, robo de credenciales e indisponibilidad de servicios ciudadanos.

---

## 7. Bibliografía (Norma APA 7ma Edición)

- Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial Suplemento 459, 26 de mayo de 2021.
- Asamblea Nacional del Ecuador. (2023). *Ley Orgánica de Transparencia y Acceso a la Información Pública*. Registro Oficial Suplemento 245, 7 de febrero de 2023.
- Defensoría del Pueblo del Ecuador. (2026). *Portal Nacional de Transparencia — GAD Municipal del Cantón Camilo Ponce Enríquez (Entidad 811, noviembre de 2026)*. https://transparencia.dpe.gob.ec/entidades/811#
- GAD Municipal del Cantón Camilo Ponce Enríquez. (2026). *Portal web institucional, catálogo de servicios y organigrama*. https://www.camiloponce.gob.ec/camiloponce2020/
- International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.
- International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. ISO.
- National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29

---

## 8. Anexos (Evidencias en el Repositorio)

- **Anexo A:** [`01_fuentes_y_contexto_organizacional.md`](../evidencias/01_fuentes_y_contexto_organizacional.md)
- **Anexo B:** [`02_inventario_y_clasificacion_activos_cid.md`](../evidencias/02_inventario_y_clasificacion_activos_cid.md)
- **Anexo C:** [`03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md) y [`diagrama_entorno_inicial.drawio`](../evidencias/diagrama_entorno_inicial.drawio)
- **Anexo D:** [`04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md)
- **Anexo E:** [`05_registro_procedencia_datos.md`](../evidencias/05_registro_procedencia_datos.md)
