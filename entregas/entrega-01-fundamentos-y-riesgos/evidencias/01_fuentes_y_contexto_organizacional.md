# 01 — Fuentes Públicas y Contexto Organizacional (Sección 1.1 y 1.2)

> **Convención de etiquetas de procedencia:**  
> 🟢 **Público verificado** · 🟣 **Generado (modelo académico)** · 🟢🟣 **Mixto (existencia pública, configuración interna generada)** · ⚪ **Juicio del analista**

---

## 1. Selección del Entorno Organizacional (1.1)

- **Organización:** Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Camilo Ponce Enríquez 🟢
- **Ubicación:** Cantón Camilo Ponce Enríquez, Provincia del Azuay, Ecuador 🟢
- **Modalidad del caso:** Opción C — Institución pública real analizada únicamente a partir de fuentes abiertas oficiales (portal institucional y LOTAIP noviembre 2026), complementada con un modelo académico generado y conservador para su infraestructura tecnológica interna 🟢🟣.
- **Restricción ética:** No se incluyen nombres de funcionarios, correos personales, remuneraciones individuales, credenciales, IPs privadas reales ni diagramas internos reales. Tampoco se ejecutaron escaneos ni pruebas activas sobre los sistemas del GAD.

---

## 2. Contexto General de la Organización (1.2)

| Atributo | Descripción | Origen |
| :--- | :--- | :---: |
| **Nombre de la organización** | Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Camilo Ponce Enríquez | 🟢 |
| **Actividad principal** | Administración pública cantonal, prestación de servicios públicos básicos (agua potable, saneamiento, gestión ambiental), planificación territorial, avalúos y catastros, obras públicas, control de tránsito y recaudación tributaria municipal. | 🟢 |
| **Número aproximado de usuarios** | ~140–180 usuarios internos (funcionarios administrativos, técnicos, concejales y personal operativo en sedes municipales) y miles de ciudadanos del cantón que acceden a trámites y consultas en línea. *(Estimación académica acorde a un GAD cantonal mediano basada en su estructura orgánica).* | 🟣 |
| **Áreas o departamentos principales** | **Gobernantes:** Concejo Municipal, Alcaldía.<br>**Asesoría:** Procuraduría Síndica, Planificación Institucional y Proyectos, Coordinación General de Despacho, Comunicación y RR. PP.<br>**Apoyo:** Talento Humano, Dirección Financiera (Contabilidad, Presupuesto, Tesorería, Rentas y Coactivas), Dirección Administrativa (**Unidad de Informática / Tecnologías y Sistemas de Información** con Jefe y Analista).<br>**Agregadores de Valor:** Obras Públicas, Control Municipal y Tránsito (incluye Avalúos y Catastros, Gestión de Riesgos), Gestión Ambiental y Servicios Públicos, Desarrollo Social/Cultura/Fomento Productivo, Registro de la Propiedad y Mercantil, Consejo Cantonal de Protección Integral de Derechos.<br>**Desconcentrados:** Empresa Pública, Cuerpo de Bomberos. | 🟢 |
| **Servicios tecnológicos utilizados** | Portal web institucional (Joomla), correo electrónico institucional (Webmail), Portal Ciudadano de servicios en línea, plataforma de Gobierno Electrónico (**e-GOB**), sistema de recaudación (**SIIM**), control de asistencia interno, publicación mensual LOTAIP en el Portal Nacional de Transparencia (DPE) y ofimática/almacenamiento compartido. | 🟢🟣 |
| **Sistemas de información principales** | 1. **Portal Institucional** (`camiloponce.gob.ec/camiloponce2020/`, CMS Joomla).<br>2. **Webmail Institucional** (`webmail.camiloponce.gob.ec`).<br>3. **Portal Ciudadano** (`portal.camiloponce.gob.ec`).<br>4. **Sistema e-GOB** (`egob.camiloponce.gob.ec`, Gobierno Electrónico).<br>5. **Sistema SIIM** (emisión y gestión de títulos de crédito en Rentas y Recaudación).<br>6. **Sistema interno de control de asistencia** (gestión biométrica/horaria interna).<br>7. **Portal Nacional de Transparencia DPE** (`transparencia.dpe.gob.ec/entidades/811`, actualizado a noviembre 2026). | 🟢 |
| **Conectividad interna y externa** | **Externa:** Enlace dedicado/fibra óptica empresarial hacia Internet para publicación de servicios web, correo institucional, carga de LOTAIP y enlace con entidades estatales (SERCOP, DPE, SRI, etc.).<br>**Interna:** Red LAN cableada Ethernet en el edificio municipal conectando estaciones de trabajo de las direcciones con servidores locales (SIIM, control de asistencia, archivos) y red Wi-Fi corporativa/invitados para movilidad interna. *(Arquitectura interna modelada académicamente).* | 🟢🟣 |
| **Necesidades de protección de la información** | 1. **Confidencialidad:** Proteger datos personales ciudadanos (catastro, tránsito, contribuyentes), expedientes legales, credenciales administrativas y registros de talento humano.<br>2. **Integridad:** Garantizar la exactitud de títulos de crédito en SIIM, avalúos catastrales, resoluciones/actas del Concejo y reportes LOTAIP.<br>3. **Disponibilidad:** Mantener operativos la recaudación municipal, atención en ventanilla, correo institucional y portales ciudadanos (evitando interrupciones como certificados TLS vencidos o caída de servidores).<br>4. **Trazabilidad y Cumplimiento:** Respaldar auditoría de transacciones financieras, cumplimiento de la **LOTAIP** y **LOPDP** (Ley Orgánica de Protección de Datos Personales del Ecuador). | 🟢🟣 |

---

## 3. Servicios Municipales y Procesos Críticos Identificados (🟢)

Según la sección de servicios del portal oficial (`.../index.php/municipio/servicios`), el GAD gestiona trámites ciudadanos que dependen directamente de la disponibilidad e integridad de sus sistemas de información:

1. **Avalúos y Catastros:** Certificados de avalúos, traspaso de dominio, ubicación predial, ingreso a catastro urbano/rural.
2. **Planificación Territorial y Uso de Suelo:** Certificados de uso de suelo (comercial, minero, arrendatarios), aprobación de planos, fraccionamientos, gestión de riesgos.
3. **Tránsito y Transporte:** Factibilidad, habilitación/deshabilitación de vehículos, renovación de permisos de operación y revisión anual.
4. **Fomento Productivo y Gestión Ambiental:** Asesoría técnica, control minero, inspecciones ambientales.
5. **Recaudación Financiera:** Recepción de oficios en Dirección Financiera, ingreso de títulos de crédito en **SIIM** (Rentas) y cobro en Tesorería/Recaudación.

---

## 4. Fuentes Públicas Consultadas

- **Portal Institucional GAD Camilo Ponce Enríquez:** `https://www.camiloponce.gob.ec/camiloponce2020/`
- **Servicios Municipales:** `https://www.camiloponce.gob.ec/camiloponce2020/index.php/municipio/servicios`
- **Organigrama Institucional:** `https://www.camiloponce.gob.ec/camiloponce2020/index.php/municipio/organigrama-institucional`
- **Portal Nacional de Transparencia (DPE — Entidad 811, Noviembre 2026):** `https://transparencia.dpe.gob.ec/entidades/811#` (Numerales `1.1`, `1.2`, `2`, `3`, `4`, `8`, `9`, `23` y `Art. 24 GADs`, fecha de publicación `15/12/2026`).
