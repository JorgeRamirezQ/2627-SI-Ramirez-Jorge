# 2627-SI-Ramirez-Jorge — Guía de Prácticas #01 (Seguridad Informática UEA)

Repositorio base para el desarrollo incremental de la **Guía de Prácticas #01** de la asignatura **Seguridad Informática** en la **Universidad Estatal Amazónica (UEA)**.

> **Estado del Proyecto:** [Entrega 01 · Informe, exposición en Teams y evidencias](entregas/entrega-01-fundamentos-y-riesgos/README.md)<br>
> **Caso de estudio definido:** **GAD Municipal del Cantón Camilo Ponce Enríquez** (Azuay, Ecuador) bajo modalidad mixta (datos públicos oficiales del portal web y LOTAIP noviembre 2026 + modelo académico generado para infraestructura interna).

---

## 1. Ficha de la Asignatura y Práctica

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera / Perfil** | Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad de Org. Curricular** | Profesional |
| **Unidad de Referencia** | Unidad N° 4 — Seguridad en Redes LAN e Inalámbricas |
| **N° y Tipo de Práctica** | Práctica N° 1 — Prácticas Experimentales de Escritorio |
| **Título de la Práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Duración / Cronograma** | 32 horas — Desarrollo progresivo durante las Semanas 1 a 15; entrega final en Semana 16 |
| **Modalidad** | Individual o grupal (máximo 3 personas) |

---

## 2. Restricciones Éticas, Académicas y Legales

Todo el desarrollo de esta guía debe ejecutarse estrictamente bajo principios éticos, académicos y legales:

- **Prohibido** realizar pruebas, escaneos, accesos o intervenciones sobre sistemas, redes o aplicaciones reales que no cuenten con autorización expresa.
- Todas las demostraciones técnicas deben realizarse únicamente en **entornos propios, controlados, simulados o laboratorios académicos autorizados** (por ejemplo, OWASP Juice Shop, DVWA, WebGoat, Cisco Packet Tracer, GNS3, EVE-NG, máquinas virtuales locales).
- Los datos organizacionales utilizados deben ser ficticios o anonimizados/autorizados según corresponda al escenario elegido.

---

## 3. Formato UEA Requerido para los Informes

Cada informe de avance e informe final debe seguir el formato institucional de la UEA para el Componente de Aplicación y Experimentación:

1. **Introducción:** Fundamentación teórica, antecedentes y justificación del tema, incluyendo citas bibliográficas con antigüedad máxima de 5 años.
2. **Desarrollo:** Escenarios (escritorio, espacios, instalaciones), ubicación, características relevantes y explicación detallada de los procedimientos desarrollados.
3. **Resultados:** Hallazgos y productos obtenidos directamente de las actividades de investigación, indagación o aplicación.
4. **Conclusiones:** Hallazgos más relevantes redactados de forma precisa, concisa y clara en función del objetivo de la práctica.
5. **Bibliografía:** Referencias recabadas bajo la norma **APA 7ma. Edición** (preferentemente <= 5 años de antigüedad).
6. **Anexos:** Fotografías, capturas de pantalla, diagramas, matrices, scripts o enlaces que evidencien el trabajo realizado.

---

## 4. Checklist de las 9 Secciones de la Guía

- [x] **1. Caracterización del entorno organizacional y activos de información** (1.1–1.5)
- [x] **2. Análisis de fundamentos, modelos y estándares de seguridad informática** (2.1–2.4)
- [x] **3. Gestión del riesgo, amenazas y vulnerabilidades** (3.1–3.4)
- [ ] **4. Seguridad para sistemas web** (4.1–4.7)
- [ ] **5. Seguridad en bases de datos** (5.1–5.6)
- [ ] **6. Seguridad en redes LAN e inalámbricas** (6.1–6.6)
- [ ] **7. Análisis de tráfico, monitoreo y evidencias técnicas** (7.1–7.5)
- [ ] **8. Propuesta integral de seguridad informática** (8.1–8.4)
- [ ] **9. Presentación final del proyecto** (9.1–9.3: informe final, video de 10–15 min y anexos)

---

## 5. Herramientas Recomendadas en la Guía

| Categoría | Herramientas Sugeridas |
| :--- | :--- |
| **Diagramación y Presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación de Redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Seguridad Web (Entornos Controlados)** | OWASP ZAP, Burp Suite Community, OWASP Juice Shop, DVWA, WebGoat |
| **Bases de Datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Análisis de Tráfico y Auditoría** | Wireshark, Wazuh, Kali Linux, registros de sistema/servidor |

---

## 6. Hoja de Ruta Incremental (4 Entregas Parciales)

La organización del repositorio divide la práctica en **4 entregas acumulativas** dentro de [`entregas/`](./entregas/README.md), cada una con `documento/`, `presentacion/`, `guion-video/` y `evidencias/`:

1. **Entrega 01:** [`entregas/entrega-01-fundamentos-y-riesgos/`](./entregas/entrega-01-fundamentos-y-riesgos/README.md) — Secciones 1, 2 y 3.
2. **Entrega 02:** [`entregas/entrega-02-seguridad-web/`](./entregas/entrega-02-seguridad-web/README.md) — Acumulado + Sección 4.
3. **Entrega 03:** [`entregas/entrega-03-seguridad-bases-datos/`](./entregas/entrega-03-seguridad-bases-datos/README.md) — Acumulado + Sección 5.
4. **Entrega 04:** [`entregas/entrega-04-redes-y-propuesta-final/`](./entregas/entrega-04-redes-y-propuesta-final/README.md) — Acumulado + Secciones 6, 7, 8 y 9 (Cierre en Semana 16).

---

## 7. Estructura del Repositorio

```text
2627-SI-Ramirez-Jorge/
├── .agents/                    # Reglas y workflows de memoria persistente (Graphify)
├── guia/                       # Guía oficial PDF e instructivos de trabajo
├── entregas/                   # 4 entregas parciales e incrementales
│   ├── entrega-01-fundamentos-y-riesgos/
│   ├── entrega-02-seguridad-web/
│   ├── entrega-03-seguridad-bases-datos/
│   └── entrega-04-redes-y-propuesta-final/
├── graphify-out/               # Grafo de conocimiento y wiki local del proyecto
└── README.md                   # Este archivo (análisis de la guía y hoja de ruta)
```
