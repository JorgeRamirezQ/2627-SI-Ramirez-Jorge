# Propuesta de Trabajo — Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos

> **Estado:** Propuesta inicial. Los resultados y la exposición se encuentran en el [índice de la entrega](README.md).<br>
> **Fecha límite EVA:** Domingo **20 de diciembre de 2026, 23:59** (Ecuador continental).  
> **Valor:** 10 puntos (PII–APE) · **Alcance:** Secciones **1, 2 y 3** de la Guía de Prácticas #01 (solo documental, **sin pruebas ni escaneos**).

---

## 1. Caso de Estudio Seleccionado

- **Organización:** **Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Camilo Ponce Enríquez** (Provincia del Azuay, Ecuador).
- **Modalidad según Guía 2:** **Opción C — Institución real con datos públicos** (complementada con modelo académico generado para infraestructura interna).
- **Fuentes oficiales de referencia:**
  - Portal web institucional: `https://www.camiloponce.gob.ec/camiloponce2020/` (plataforma basada en Joomla).
  - Portal de Transparencia (LOTAIP): `https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025` (que embebe el Portal Nacional de Transparencia de la DPE `https://transparencia.dpe.gob.ec/entidades/811#`), enfocando la consulta en el período **noviembre 2026**.

### Resumen del Enfoque

Se analizará la seguridad informática del GAD Municipal de Camilo Ponce Enríquez a nivel documental, tomando como base la información pública verificable de su portal institucional y sus publicaciones LOTAIP (estructura orgánica, departamentos, servicios ciudadanos en línea y trámites), y modelando de forma académica y conservadora los activos internos, flujos de red, controles y riesgos de seguridad para proteger la confidencialidad, integridad y disponibilidad de los servicios municipales.

---

## 2. Convención de Etiquetado de Datos y Reglas Éticas

Para garantizar transparencia académica y cumplimiento ético/legal, **todo dato** llevará su etiqueta de origen:

| Etiqueta | Significado | Uso en este proyecto |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Datos observables en el portal oficial o en los reportes LOTAIP (noviembre 2026). |
| 🟣 | **Generado (modelo académico)** | Arquitectura interna, topología de red, configuraciones y controles supuestos de forma realista. |
| 🟢🟣 | **Mixto** | Activo cuya existencia es pública (ej. portal web / LOTAIP), pero cuya configuración interna es generada. |
| ⚪ | **Juicio del analista** | Valoración CID (1–3), probabilidad (1–5), impacto (1–5) y priorización de riesgos. |

### Restricciones Obligatorias (Qué NO se incluirá)

1. **Cero datos personales:** Aunque LOTAIP publique nóminas, directorios o distributivos, **no** se incluirán nombres de funcionarios, correos personales, cédulas ni sueldos individuales; se trabajará únicamente con **roles, cargos genéricos y áreas/direcciones**.
2. **Cero credenciales o secretos:** Prohibido incluir contraseñas, tokens, claves API o IPs privadas reales.
3. **Sin diagramas internos reales:** El diagrama de arquitectura y red será rotulado explícitamente como **"modelo académico, no representa la red real"**.
4. **Sin escaneos ni pruebas activas:** No se ejecutará ninguna herramienta de escaneo o auditoría sobre `camiloponce.gob.ec` ni `transparencia.dpe.gob.ec`.

---

## 3. Hallazgos Públicos Verificados (Portal Web + LOTAIP Noviembre 2026)

A partir de la revisión documental pública realizada en el portal institucional y en el Portal Nacional de Transparencia (`transparencia.dpe.gob.ec/entidades/811#`), se verificaron los siguientes elementos (🟢):

- **Estado de LOTAIP 2026:** Transparencia Activa publicada hasta **noviembre de 2026** (fecha de publicación: `15/12/2026`, numerales `1.1`, `1.2`, `2`, `3`, `4`, `8`, `9`, `23` y `Art. 24 GADs`).
- **Estructura orgánica (Numeral 1.1 Nov 2026 y Organigrama):**
  - *Procesos Gobernantes:* Concejo Municipal, Alcaldía.
  - *Procesos Habilitantes de Asesoría:* Procuraduría Síndica, Planificación Institucional, Coordinación General de Despacho, Comunicación.
  - *Procesos Habilitantes de Apoyo:* Talento Humano, Dirección Financiera (Contabilidad, Presupuesto, Tesorería, Rentas y Coactivas) y Dirección Administrativa (**Unidad de Informática / Tecnologías y Sistemas de Información**, con roles de Jefe y Analista).
  - *Procesos Agregadores de Valor:* Obras Públicas, Control Municipal y Tránsito (incluye Avalúos y Catastros, Gestión de Riesgos), Gestión Ambiental y Servicios Públicos, Desarrollo Social/Cultura/Fomento Productivo, Registro de la Propiedad y Mercantil, Consejo Cantonal de Protección Integral de Derechos.
  - *Procesos Desconcentrados:* Empresa Pública y Cuerpo de Bomberos.
- **Sistemas y servicios digitales identificados:**
  - Portal web institucional (`camiloponce.gob.ec/camiloponce2020/`, CMS Joomla).
  - Correo institucional Webmail (`webmail.camiloponce.gob.ec`).
  - Portal Ciudadano (`portal.camiloponce.gob.ec`). *(Nota pública observada en navegación: certificado TLS con error de fecha, lo que servirá como referencia documental de riesgo sin realizar pruebas).*
  - Sistema **e-GOB** (`egob.camiloponce.gob.ec`, Gobierno Electrónico).
  - Sistema **SIIM** (gestión de títulos de crédito y recaudación en Rentas / Dirección Financiera).
  - Sistema interno de control de asistencia (referenciado en el portal; su arquitectura e IP interna se tratarán de forma genérica como modelo académico 🟣, sin exponer direcciones reales).
- **Contratación pública (Numeral 8 Nov 2026):** 5 procesos publicados en el mes (ninguno de TI/ciberseguridad), lo que justifica proponer controles realistas y de bajo costo inicial (CIS Controls v8 IG1 e ISO/IEC 27002 esenciales).

---

## 4. Entregables en Markdown (`.md`) a Generar

Todos los artefactos se construirán primero en **Markdown (`.md`)** dentro de [`entregas/entrega-01-fundamentos-y-riesgos/`](./README.md) para facilitar su revisión continua en GitHub y luego exportar el informe y las diapositivas a PDF:

| Paso | Archivo a crear / actualizar | Contenido principal | Criterio de Rúbrica |
| :-: | :--- | :--- | :--- |
| **1** | `evidencias/01_fuentes_y_contexto_organizacional.md` | Contexto general (1.2): actividad, usuarios, áreas, servicios, sistemas, conectividad y necesidades de protección del GAD. | Organización, activos y diagrama (2 pts) |
| **1** | `evidencias/02_inventario_y_clasificacion_activos_cid.md` | Inventario (1.3) con ≥12 activos (`ACT-01`…) en las 9 categorías + clasificación CID 1–3 (1.4) + columna `Origen`. | Organización, activos y diagrama (2 pts) |
| **1** | `evidencias/05_registro_procedencia_datos.md` | Trazabilidad completa de datos públicos 🟢 (con URL/fuente) vs. generados 🟣 (con justificación de plausibilidad). | Organización / Trazabilidad |
| **2** | `evidencias/03_diagrama_general_entorno_inicial.md` (+ `.drawio`) | Diagrama general inicial (1.5) en Mermaid y `.drawio` editable, rotulado como modelo académico. | Organización, activos y diagrama (2 pts) |
| **3** | `evidencias/04_tablas_controles_y_matriz_riesgos.md` *(Parte 1)* | Sección 2: 8 conceptos aplicados al GAD, relación con ISO/IEC 27001/27002:2022, NIST CSF 2.0 y CIS v8 IG1, 10 medidas físicas/lógicas, tabla relacional y justificación de controles. | Fundamentos, estándares y controles (1 pt) |
| **4** | `evidencias/04_tablas_controles_y_matriz_riesgos.md` *(Parte 2)* | Sección 3: amenazas internas/externas, perfiles de atacantes, matriz 5×5 (≥12 riesgos `R-01`…), mapa de calor 5×5 y priorización (0–30 d, 1–3 m, 3–6 m). | Matriz y priorización de riesgos (3 pts) |
| **5** | `documento/INFORME_AVANCE_01.md` → `INFORME_AVANCE_01.pdf` | Informe formal en formato UEA (Introducción con citas APA 7 ≤ 5 años, Desarrollo, Resultados, Conclusiones parciales, Bibliografía y Anexos). | Informe y evidencias (1 pt) |
| **6** | `presentacion/DIAPOSITIVAS_AVANCE_01.md` → `.pdf` | 10 diapositivas en formato Marp (16:9) resumiendo contexto, CID, arquitectura, estándares, matriz de riesgos y plan. | Diapositivas y guion (1 pt) |
| **7** | `guion-video/GUION_EXPOSICION_AVANCE_01.md` | Guion cronometrado (5–7 min, 650–900 palabras) explicando el caso, un riesgo prioritario y su tratamiento. | Diapositivas y guion (1 pt) |
| **8** | *(Externo: Teams / OneDrive)* | Grabación del video de 5 a 7 min con enlace público/docente (no se sube el `.mp4` al repo). | Video grabado (1 pt) |
| **9** | `entregas/entrega-01-fundamentos-y-riesgos/README.md` | Índice completo, enlace al video, tabla de cumplimiento de la rúbrica (10 pts) y checklist final. | Repositorio y organización (1 pt) |

---

## 5. Siguientes Pasos para Aprobación

1. **Confirmar si apruebas esta propuesta** (estructura, enfoque Opción C y reglas de anonimización/etiquetado).
2. **Definir cómo recopilaremos los datos de LOTAIP (noviembre 2026):**
   - Puedo abrir `https://transparencia.dpe.gob.ec/entidades/811#` en el navegador para consultar la estructura orgánica y los literales de **noviembre 2026**, o puedes indicarme/adjuntar los datos clave que ya hayas descargado.
3. Una vez aprobado, avanzaremos **paso a paso** revisando cada archivo `.md` antes de pasar al siguiente.
