# Entrega 01 — Fundamentos y riesgos

**GAD Municipal del Cantón Camilo Ponce Enríquez · Azuay, Ecuador**

Universidad Estatal Amazónica · Seguridad Informática · Secciones 1 a 3

[**Ver la exposición en Microsoft Teams**](https://teams.microsoft.com/l/meetingrecap?driveId=b%21ADoxQ6XywUi3izzXGJU7LQd7oh-OCHdFtaLVawkz4DzErKApFu6SRr9G7oZglYoT&driveItemId=01KO2AHS4D3AZ6RRD6WVD3TBN2QWPPXEW5&sitePath=https%3A%2F%2Fueaeduec-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fjj_ramirezq_uea_edu_ec%2FIQCD2DPoxH61R7mFuoWe-5LdAc2nMsNiZUusIwin2JFp0SA&fileUrl=https%3A%2F%2Fueaeduec-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fjj_ramirezq_uea_edu_ec%2FIQCD2DPoxH61R7mFuoWe-5LdAc2nMsNiZUusIwin2JFp0SA&threadId=19%3A5c4e4e22-d7f7-464b-89cc-777d26c12c98_f35b6d81-d61d-46ff-9f3a-71619c0e6d89%40unq.gbl.spaces&callId=4f171cb5-c5f3-4308-bcd1-f84f8abbac24&threadType=OneOnOneChat&meetingType=Unknown&subType=RecapSharingLink_RecapChiclet&recapType=Recording)

Si Microsoft solicita autenticación, inicia sesión con la cuenta institucional autorizada para ver la grabación.

[Informe en PDF](documento/INFORME_AVANCE_01.pdf) · [Diapositivas en PDF](presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [Guion cronometrado](guion-video/GUION_EXPOSICION_AVANCE_01.md)

## ¿Cómo se recuperaría la recaudación municipal tras una interrupción?

El inventario reúne **15 activos**, de los cuales **8 son críticos**. La matriz evalúa **14 riesgos** y clasifica **5 como críticos**. La exposición desarrolla el riesgo R-01, un escenario hipotético de ransomware que podría afectar tanto al sistema de recaudación SIIM como a su respaldo local.

R-01 alcanza **20 de 25 puntos** (probabilidad 4 × impacto 5), al igual que R-02 y R-04. Para los primeros 30 días proponemos mantener una copia aislada y ensayar la recuperación. Rentas comprobaría que los pagos restaurados coincidan con los registros de referencia e Informática mediría el tiempo necesario para volver a consultarlos.

## Materiales de la entrega

| Material | Contenido |
| --- | --- |
| Informe de avance · [PDF](documento/INFORME_AVANCE_01.pdf) · [Markdown](documento/INFORME_AVANCE_01.md) | Objetivos, procedimiento, resultados, conclusiones, bibliografía y anexos. |
| Presentación · [PDF](presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [PowerPoint](presentacion/DIAPOSITIVAS_AVANCE_01.pptx) · [Marp](presentacion/DIAPOSITIVAS_AVANCE_01.md) | Diez diapositivas con el caso, la matriz y el tratamiento de R-01. |
| [Guion de exposición](guion-video/GUION_EXPOSICION_AVANCE_01.md) | Intervenciones por diapositiva y tiempos previstos para seis minutos. |
| [01 · Contexto y fuentes](evidencias/01_fuentes_y_contexto_organizacional.md) | Estructura municipal, servicios y fuentes públicas consultadas. |
| [02 · Inventario CID](evidencias/02_inventario_y_clasificacion_activos_cid.md) | Valoración de la confidencialidad, integridad y disponibilidad de los activos. |
| [03 · Arquitectura inicial](evidencias/03_diagrama_general_entorno_inicial.md) · [Imagen](evidencias/diagrama_entorno_inicial.png) · [Draw.io](evidencias/diagrama_entorno_inicial.drawio) | Servicios públicos, perímetro y red interna simulada. |
| [04 · Controles y riesgos](evidencias/04_tablas_controles_y_matriz_riesgos.md) | Estándares, controles, matriz 5 × 5, mapa de calor y prioridades de tratamiento. |
| [05 · Procedencia de los datos](evidencias/05_registro_procedencia_datos.md) | Fuentes, supuestos y criterios empleados para construir el modelo. |
| [Propuesta inicial](PROPUESTA_ENTREGA_01.md) | Antecedentes y planificación del trabajo. |

## Alcance y procedencia

El estudio es documental. No se realizaron escaneos ni pruebas activas. El diagrama representa un modelo académico y los escenarios de riesgo no acreditan incidentes reales en el municipio.

- 🟢 **Público** — información del portal institucional y de transparencia.
- 🟣 **Generado** — supuestos para representar la infraestructura interna.
- 🟢🟣 **Mixto** — activo conocido cuya configuración interna se modeló.
- ⚪ **Juicio del analista** — valoraciones de criticidad, probabilidad e impacto.

## Correspondencia con la rúbrica

| Criterio | Puntos posibles | Dónde revisarlo |
| --- | ---: | --- |
| Organización, activos y diagrama | 2 | Informe 5.1 y evidencias 01 a 03 |
| Fundamentos, estándares y controles | 1 | Informe 5.2 y parte I de la evidencia 04 |
| Matriz y priorización de riesgos | 3 | Informe 5.3 y parte II de la evidencia 04, apartados 8 a 10 |
| Informe y evidencias | 1 | Informe PDF, anexos y registro de procedencia |
| Diapositivas y guion | 1 | Presentación y guion cronometrado |
| Video grabado | 1 | Enlace de Microsoft Teams al inicio de esta página |
| Repositorio y organización | 1 | Índice de materiales y carpetas de la entrega |
| **Total** | **10** | **Puntaje máximo de la rúbrica** |

## Verificación antes del envío

- [x] Las cuatro carpetas contienen los archivos de la entrega.
- [x] El índice enlaza el informe, la presentación, el guion, las evidencias y la grabación.
- [x] El inventario y la matriz coinciden con los totales del informe.
- [ ] Confirmar que el docente puede reproducir la grabación y que dura entre 5 y 7 minutos.
- [ ] Cada integrante debe pegar [el mismo enlace de GitHub](https://github.com/JorgeRamirezQ/2627-SI-Ramirez-Jorge/tree/main/entregas/entrega-01-fundamentos-y-riesgos) en **Texto en línea** del EVA, identificar al equipo y comprobar el estado **Enviado**.
