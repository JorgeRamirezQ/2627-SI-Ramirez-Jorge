# 05 — Registro de Procedencia de Datos (Trazabilidad)

Este documento registra la trazabilidad de todos los datos utilizados en la **Entrega 01** para el caso de estudio del **GAD Municipal del Cantón Camilo Ponce Enríquez**, diferenciando estrictamente la información pública verificada (🟢) de los elementos generados como modelo académico (🟣).

---

## 1. Datos Públicos Verificados (🟢)

| Dato utilizado | Ubicación en la Entrega 01 | Fuente oficial exacta | Fecha de verificación |
| :--- | :--- | :--- | :---: |
| Nombre oficial, ubicación (Azuay) y actividad principal del GAD | `01_fuentes_y_contexto_organizacional.md` | `https://www.camiloponce.gob.ec/camiloponce2020/` | 17/12/2026 |
| Estructura orgánica por procesos (Gobernantes, Asesoría, Apoyo, Agregadores de Valor, Desconcentrados) y existencia de la Unidad de Informática / TIC (Jefe y Analista) | `01_fuentes_y_contexto_organizacional.md` | Portal DPE LOTAIP Noviembre 2026 (`https://transparencia.dpe.gob.ec/entidades/811#` — Numeral 1.1) y Organigrama (`https://www.camiloponce.gob.ec/camiloponce2020/index.php/municipio/organigrama-institucional`) | 17/12/2026 |
| Estado de publicación LOTAIP 2026 (hasta noviembre 2026, publicado el 15/12/2026, numerales 1.1, 1.2, 2, 3, 4, 8, 9, 23 y Art. 24) | `01_fuentes_y_contexto_organizacional.md`, `02_inventario...md` (`ACT-14`) | `https://transparencia.dpe.gob.ec/entidades/811#` | 17/12/2026 |
| Ausencia de procesos de contratación de TI en noviembre 2026 (5 procesos registrados en otros rubros) | `PROPUESTA_ENTREGA_01.md` y justificación de presupuesto | Numeral 8 Noviembre 2026 (`.../Numeral%208/2026/11/Conjunto%20de%20datos.csv` en `transparencia.dpe.gob.ec`) | 17/12/2026 |
| Existencia de Portal Web (Joomla), Webmail, Portal Ciudadano, e-GOB, SIIM y sistema de control de asistencia | `01_fuentes_y_contexto_organizacional.md`, `02_inventario...md` | Menú institucional y sección de servicios/sistemas en `https://www.camiloponce.gob.ec/camiloponce2020/` | 17/12/2026 |
| Alerta de certificado TLS vencido en Portal Ciudadano (`ERR_CERT_DATE_INVALID`) | `02_inventario_y_clasificacion_activos_cid.md` (`ACT-07`) | Navegación pasiva hacia `https://portal.camiloponce.gob.ec/portal-ciudadano/#/login` | 17/12/2026 |
| Catálogo de servicios municipales (Catastro, Uso de suelo, Tránsito, Fomento Productivo, Gestión Ambiental, Recaudación) | `01_fuentes_y_contexto_organizacional.md` | `https://www.camiloponce.gob.ec/camiloponce2020/index.php/municipio/servicios` | 17/12/2026 |

---

## 2. Datos Generados — Modelo Académico (🟣)

| Dato generado | Ubicación en la Entrega 01 | Razón de plausibilidad / criterio académico |
| :--- | :--- | :--- |
| Estimación de ~140–180 usuarios internos | `01_fuentes_y_contexto_organizacional.md` | Coherente con la cantidad de direcciones y unidades municipales observadas en el organigrama de un GAD cantonal mediano. |
| Detalle interno de servidores (`ACT-05`, `ACT-11`), red LAN/Wi-Fi (`ACT-06`), directorio de identidades (`ACT-03`), PCs (`ACT-12`) y móviles (`ACT-15`) | `02_inventario_y_clasificacion_activos_cid.md` | No existe documentación pública de la topología interna; se modela una infraestructura estándar y conservadora de municipio cantonal. |
| Ubicación genérica del sistema interno de control de asistencia (sin IP ni puerto real) | `01_fuentes_y_contexto_organizacional.md`, `02_inventario...md` (`ACT-13`) | Aunque el portal público enlaza una dirección interna, por seguridad y ética se omite la IP/puerto real y se modela académicamente. |
| Valoración CID (1–3), nivel de criticidad, probabilidad (1–5) e impacto (1–5) | `02_inventario...md` y futura matriz de riesgos | Corresponde a **juicio del analista (⚪)** aplicando criterios de impacto operativo, financiero y cumplimiento de la LOPDP/LOTAIP. |

---

## 3. Reglas de Generación Aplicadas

1. **Solo se genera lo que no es público:** Todo nombre de sistema, área o servicio verificable en fuentes oficiales se cita tal cual.
2. **Coherencia presupuestaria:** Al no registrarse contrataciones de ciberseguridad en LOTAIP (noviembre 2026), no se asumen soluciones costosas (como SIEM empresarial comercial o SOC 24/7 propio), sino una postura realista de municipio cantonal.
3. **Cero exposición de datos sensibles:** Se excluyen nombres de funcionarios, sueldos, correos personales, contraseñas y direcciones IP internas reales.
4. **Modelo académico explícito:** La arquitectura y diagramas internos representan un modelo académico y **no** la red real del GAD.
