# 02 — Inventario y Clasificación CID de Activos de Información (Sección 1.3 y 1.4)

> **Convención de etiquetas de origen:**  
> 🟢 **Público verificado** · 🟣 **Generado (modelo académico)** · 🟢🟣 **Mixto (existencia pública, detalle interno generado)**  
> **Nota:** La valoración de **C**onfidencialidad, **I**ntegridad, **D**isponibilidad y **Criticidad** corresponde a ⚪ **Juicio del analista**.

---

## 1. Escala de Clasificación CID

Cada activo se evalúa en una escala de **1 (Bajo)** a **3 (Alto)** para cada pilar:

- **Confidencialidad (C):** Impacto si la información es divulgada a personas no autorizadas (`1 = Pública/baja`, `2 = Uso interno`, `3 = Confidencial/sensible/LOPDP`).
- **Integridad (I):** Impacto si los datos o configuraciones son alterados o destruidos (`1 = Recuperable fácilmente`, `2 = Afecta procesos parciales`, `3 = Afecta finanzas, legalidad o continuidad`).
- **Disponibilidad (D):** Impacto si el activo queda fuera de servicio (`1 = Tolerable >24 h`, `2 = Afecta atención en horas`, `3 = Paraliza operación crítica`).
- **Criticidad (`Suma = C + I + D`):**
  - 🔴 **Crítico:** `8–9`
  - 🟠 **Alto:** `6–7`
  - 🟡 **Medio:** `4–5`
  - 🟢 **Bajo:** `3`

---

## 2. Inventario de Activos de Información (15 Activos en las 9 Categorías)

| ID | Categoría | Activo de Información | Propietario (Área/Rol) | C | I | D | Total | Criticidad | Justificación | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: |
| **ACT-01** | Bases de datos | Base de datos del sistema **SIIM** (títulos de crédito, recaudación y catastro) | Dirección Financiera / Rentas | 3 | 3 | 3 | 9 | 🔴 Crítico | Sostiene la recaudación tributaria, títulos de crédito y datos de contribuyentes del cantón. | 🟢🟣 |
| **ACT-02** | Aplicaciones web | Sistema **e-GOB** (`egob.camiloponce.gob.ec`) de Gobierno Electrónico | Unidad de Informática / Despacho | 3 | 3 | 3 | 9 | 🔴 Crítico | Centraliza gestión documental y trámites internos institucionales con autenticación de usuarios. | 🟢🟣 |
| **ACT-03** | Sistemas de autenticación | Directorio de identidades y credenciales institucionales (e-GOB, SIIM, Webmail y equipos) | Unidad de Informática | 3 | 3 | 3 | 9 | 🔴 Crítico | Compromiso de cuentas privilegiadas o de usuarios permite acceso transversal a sistemas municipales. | 🟣 |
| **ACT-04** | Información sensible | Datos personales de contribuyentes, expedientes de Talento Humano y Procuraduría Síndica | Dirección Financiera / Talento Humano / Sindicatura | 3 | 3 | 2 | 8 | 🔴 Crítico | Sujeto a la LOPDP; su filtración o alteración genera responsabilidad legal y daño reputacional. | 🟢🟣 |
| **ACT-05** | Servidores | Servidor de aplicaciones y bases de datos internas (alojamiento de SIIM, archivos y control de asistencia) | Unidad de Informática | 3 | 3 | 3 | 9 | 🔴 Crítico | Concentra los servicios internos esenciales; una caída o ransomware paraliza la atención municipal. | 🟣 |
| **ACT-06** | Redes LAN e inalámbricas | Infraestructura de red LAN cableada, switches de acceso, router/firewall perimetral y Wi-Fi institucional | Unidad de Informática | 2 | 3 | 3 | 8 | 🔴 Crítico | Canal de comunicación de todas las direcciones; su interceptación o caída detiene el trabajo diario. | 🟣 |
| **ACT-07** | Aplicaciones web | **Portal Ciudadano** (`portal.camiloponce.gob.ec`) | Unidad de Informática / Gestión Ciudadana | 2 | 3 | 3 | 8 | 🔴 Crítico | Punto de acceso ciudadano a trámites; actualmente presenta alerta pública de certificado TLS vencido (`ERR_CERT_DATE_INVALID`). | 🟢🟣 |
| **ACT-08** | Aplicaciones web | **Portal Web Institucional** (`camiloponce.gob.ec/camiloponce2020/`, CMS Joomla) | Unidad de Informática / Comunicación | 1 | 3 | 3 | 7 | 🟠 Alto | Canal oficial de comunicación y acceso a LOTAIP; susceptible a desfiguración (defacement) si no se parchea. | 🟢🟣 |
| **ACT-09** | Servicios en la nube | Servicio de **Webmail Institucional** (`webmail.camiloponce.gob.ec`) y mensajería oficial | Unidad de Informática / Todas las áreas | 3 | 2 | 2 | 7 | 🟠 Alto | Medio principal de comunicación oficial y vector frecuente de phishing o compromiso de cuentas. | 🟢🟣 |
| **ACT-10** | Información sensible | Repositorio de resoluciones, actas del Concejo, contratos y reportes LOTAIP | Secretaría General / Unidad de Informática | 1 | 3 | 2 | 6 | 🟠 Alto | Información pública oficial cuyo valor radica en la integridad y trazabilidad normativa. | 🟢🟣 |
| **ACT-11** | Servidores | Servidor de respaldo local / almacenamiento NAS institucional | Unidad de Informática | 3 | 3 | 2 | 8 | 🔴 Crítico | Garantiza la recuperación ante fallos o ransomware; si no está aislado puede cifrarse junto con producción. | 🟣 |
| **ACT-12** | Equipos informáticos | Estaciones de trabajo (PCs de escritorio y portátiles) de áreas financieras, catastro y ventanilla | Dirección Administrativa / Todas las áreas | 2 | 2 | 2 | 6 | 🟠 Alto | Puntos finales desde donde se operan SIIM, e-GOB y trámites ciudadanos; expuestos a malware y errores humanos. | 🟣 |
| **ACT-13** | Bases de datos | Base de datos del sistema interno de control de asistencia | Talento Humano / Unidad de Informática | 2 | 2 | 2 | 6 | 🟠 Alto | Registra marcaciones y asistencia del personal municipal; requiere integridad para nómina y control. | 🟢🟣 |
| **ACT-14** | Servicios en la nube | Publicación en el **Portal Nacional de Transparencia (DPE)** (`transparencia.dpe.gob.ec/entidades/811`) | Despacho / Unidad de Informática | 1 | 3 | 2 | 6 | 🟠 Alto | Plataforma externa estatal obligatoria por LOTAIP; requiere control de credenciales de carga mensual. | 🟢 |
| **ACT-15** | Dispositivos móviles | Teléfonos institucionales/personales (BYOD) con acceso a correo o mensajería de trabajo | Alcaldía / Direcciones / Personal de campo | 2 | 1 | 2 | 5 | 🟡 Medio | Usados en campo (Obras Públicas, Tránsito, Gestión Ambiental); riesgo de pérdida o acceso no cifrado. | 🟣 |

---

## 3. Resumen Estadístico de Criticidad (⚪)

| Nivel de Criticidad | Rango CID | Cantidad | Activos |
| :---: | :---: | :---: | :--- |
| 🔴 **Crítico** | `8–9` | **8** | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-11` |
| 🟠 **Alto** | `6–7` | **6** | `ACT-08`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14` |
| 🟡 **Medio** | `4–5` | **1** | `ACT-15` |
| 🟢 **Bajo** | `3` | **0** | — |
| **Total** | — | **15** | **Cubre las 9 categorías de la guía** |
