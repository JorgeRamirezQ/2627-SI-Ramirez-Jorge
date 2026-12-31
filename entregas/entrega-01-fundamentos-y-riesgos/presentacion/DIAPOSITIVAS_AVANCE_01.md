---
marp: true
size: 16:9
theme: default
html: true
title: La continuidad de la recaudación municipal
author: Jorge Ramírez y Denisis Portilla
style: |
  section {width:1280px;height:720px;display:block!important;justify-content:flex-start!important;box-sizing:border-box;padding:50px 78px;background:#f8f7f1;color:#102e36;font:28px/1.32 'Segoe UI',sans-serif;letter-spacing:0}
  section.dark{background:#092f38;color:white}
  .k,.foot,.tag{font:bold 18px/1.3 'Segoe UI';letter-spacing:2px;text-transform:uppercase;color:#006c60}
  section.dark .k,section.dark .tag{color:#77e3c6}
  .foot{position:absolute;bottom:33px;left:78px;right:78px;border-top:1px solid #9eb3ad;padding-top:13px;display:flex;justify-content:space-between;font-size:16px;letter-spacing:1px;color:#426166}
  section.dark .foot{color:#c1dcd8;border-color:#467079}
  h1{font:700 52px/1.1 'Segoe UI';letter-spacing:-1.8px;margin:20px 0 38px!important;color:inherit}
  .dark h1{color:white}
  .grid,.flow{display:grid;grid-template-columns:1fr 1fr;gap:55px;align-items:start}
  .flow{grid-template-columns:repeat(3,1fr);gap:28px}
  .item{border-top:5px solid #00836f;padding-top:23px}
  section.dark .item{border-color:#77e3c6}
  b{color:inherit}
  .head{font-size:33px;font-weight:700;margin:10px 0 13px}
  .big{font:700 105px/1.05 'Segoe UI';letter-spacing:-5px;color:#006c60}
  section.dark .big{color:#77e3c6}
  .note{position:absolute;bottom:99px;left:78px;right:78px;font-size:25px;border-left:6px solid #e89e48;padding:8px 21px;background:#e8eee6}
  section.dark .note{background:#16424b}
  .row{display:grid;grid-template-columns:340px 1fr;gap:20px;align-items:center;padding:19px 0;border-top:1px solid #a7bcb7}
  .line{display:flex;align-items:center;gap:15px;margin:17px 0;font-size:26px}
  .bar{height:32px;background:#107965}
  .heat{display:grid;grid-template-columns:48px repeat(5,92px);gap:4px;text-align:center;font:700 19px/43px 'Segoe UI';margin-top:8px}
  .heat div{height:43px}
  .hi{background:#a93033;color:white}.med{background:#fac077}.lo{background:#f9e7ac}.min{background:#d7e9df}
  .badge{display:inline-block;padding:6px 14px;font-size:22px;color:#102e36;background:#ffcb83;font-weight:bold}
  .node{background:#e0eee8;text-align:center;padding:24px 8px;font-size:25px;color:#092f38;font-weight:700}
  .net{display:grid;grid-template-columns:1fr 50px 1fr 50px 1fr 50px 1fr;align-items:center;text-align:center;font-size:36px;margin:35px 0}
  section.cover h1{font-size:75px;max-width:800px;margin:65px 0 31px!important}
  .rings{position:absolute;right:-195px;top:128px;width:470px;height:470px;box-sizing:border-box;border:53px solid #77e3c6;border-radius:50%;box-shadow:0 0 0 48px #185563,0 0 0 96px #10404b}
  section:not(.cover) > :not(.note):not(.foot){position:relative;top:-47px}
  .rings:after{content:'';position:absolute;inset:58px;border:36px solid #ffcb83;border-radius:50%}
---

<!-- _class: dark cover -->

<div class="k">Universidad Estatal Amazónica  /  Seguridad Informática</div>

# La continuidad de la recaudación municipal

<div class="rings"></div><div style="font-size:32px;color:#77e3c6">GAD Municipal del Cantón Camilo Ponce Enríquez</div><div style="margin-top:72px">Jorge Ramírez &nbsp; / &nbsp; Denisis Portilla</div>

<div class="foot"><span>Entrega 01   •   Fundamentos y riesgos</span><span>01 / 10</span></div>

---

<div class="k">Contexto y fuentes</div>

# ¿Qué sabemos del municipio?

<div class="grid"><div class="item"><div class="tag">Fuentes públicas</div><div class="head">Servicios y organización</div>El portal municipal identifica el Portal Ciudadano y e-GOB. La documentación de transparencia de noviembre de 2026 describe las áreas del GAD.</div><div class="item"><div class="tag">Modelo académico</div><div class="head">Red y respaldos</div>Para analizar riesgos, planteamos cómo podrían conectarse los servidores, los equipos de Rentas y el almacenamiento local.</div></div><div class="note">Alcance documental en Azuay, Ecuador. No realizamos pruebas sobre los sistemas municipales.</div>

<div class="foot"><span>Evidencias 01 y 05   /   Fuentes y procedencia</span><span>02 / 10</span></div>

---

<div class="k">Hallazgos  /  Recaudación</div>

# Un pago depende de varios sistemas

<div class="flow"><div class="item"><div class="tag">01  /  Registro</div><div class="head">Base de datos SIIM</div>Conserva la información de recaudación y los títulos de crédito.</div><div class="item"><div class="tag">02  /  Consulta</div><div class="head">Servidor interno</div>Permite al personal de Rentas consultar el pago de un contribuyente.</div><div class="item"><div class="tag">03  /  Recuperación</div><div class="head">Respaldo local</div>Permite recuperar los registros si la base principal deja de estar disponible.</div></div><div class="note">Pregunta de análisis • ¿Qué ocurre si el mismo incidente afecta al servidor y al respaldo?</div>

<div class="foot"><span>Evidencia 02   /   ACT-01, ACT-05 y ACT-11</span><span>03 / 10</span></div>

---

<div class="k">Inventario  /  Clasificación CID</div>

# Ocho de los quince activos son críticos

<div class="grid"><div><div class="tag">15 activos en 9 categorías</div><div class="line"><div style="width:115px">Críticos</div><div class="bar" style="width:304px;background:#a93033"></div><b>8</b></div><div class="line"><div style="width:115px">Altos</div><div class="bar" style="width:228px;background:#d78e2b"></div><b>6</b></div><div class="line"><div style="width:115px">Medios</div><div class="bar" style="width:38px;background:#107965"></div><b>1</b></div></div><div><div class="tag">ACT-01  /  Base de datos SIIM</div><div class="line">Confidencialidad <b style="margin-left:auto">3</b></div><div class="line">Integridad <b style="margin-left:auto">3</b></div><div class="line">Disponibilidad <b style="margin-left:auto">3</b></div><div class="head" style="border-top:2px solid #006c60">Total CID &nbsp; 9 de 9</div></div></div><div class="note">Cada criterio recibe de 1 a 3 puntos. Un activo es crítico cuando la suma alcanza 8 o 9.</div>

<div class="foot"><span>Evidencia 02   /   Inventario de activos</span><span>04 / 10</span></div>

---

<!-- _class: dark -->

<div class="k">Arquitectura inicial</div>

# ¿Dónde queda la copia de respaldo?

<div class="tag" style="margin-top:52px">Red interna municipal  /  Esquema académico simplificado</div><div class="net"><div class="node">Equipo de<br>Rentas</div>→<div class="node">Red local<br>compartida</div>→<div class="node">Servidor y<br>base SIIM</div>→<div class="node" style="background:#ffcb83">Respaldo<br>local (NAS)</div></div><div style="font-size:25px">En este escenario, el almacenamiento de respaldo sigue conectado a la red interna.</div><div class="note">Si se pierde el acceso a ambos sistemas, ¿desde dónde se restauran los pagos?</div>

<div class="foot"><span>Evidencia 03   /   Diagrama del entorno inicial</span><span>05 / 10</span></div>

---

<div class="k">Estándares y controles</div>

# Tres referencias para decidir qué proteger

<div class="row"><b>ISO/IEC 27001 y 27002</b><div>Definir qué datos requieren respaldo y quién se encarga de protegerlos.</div></div><div class="row"><b>NIST CSF 2.0</b><div>Proteger las copias y planificar cómo restablecer el servicio.</div></div><div class="row"><b>CIS Controls v8</b><div>Aplicar el control 11 para aislar las copias y probar la recuperación.</div></div><div class="note">Prueba del SIIM • Consultar un pago después de restaurar la base.</div>

<div class="foot"><span>Evidencia 04   /   Controles y matriz de riesgos</span><span>06 / 10</span></div>

---

<div class="k">Matriz de riesgos  /  5 × 5</div>

# Cinco de los catorce riesgos son críticos

<div class="grid"><div><div class="tag">Probabilidad ↑ &nbsp; / &nbsp; Impacto →</div><div class="heat"><div>5</div><div class="lo"> </div><div class="med"> </div><div class="med"> </div><div class="hi">04</div><div class="hi"> </div><div>4</div><div class="min"> </div><div class="lo"> </div><div class="med">06</div><div class="hi">03 · 05</div><div class="hi">01 · 02</div><div>3</div><div class="min"> </div><div class="lo"> </div><div class="lo">11 · 13</div><div class="med">09 · 10</div><div class="med">07 · 08</div><div>2</div><div class="min"> </div><div class="min"> </div><div class="lo">12</div><div class="lo">14</div><div class="med"> </div><div>1</div><div class="min"> </div><div class="min"> </div><div class="min"> </div><div class="min"> </div><div class="lo"> </div><div></div><div>1</div><div>2</div><div>3</div><div>4</div><div>5</div></div></div><div><div class="tag">Nivel = probabilidad × impacto</div><div class="line"><b class="hi" style="padding:4px 12px">5</b> Críticos · 16 a 25</div><div class="line"><b class="med" style="padding:4px 12px">5</b> Altos · 10 a 15</div><div class="line"><b class="lo" style="padding:4px 12px">4</b> Moderados · 5 a 9</div><div style="font-size:25px">R-01, R-02 y R-04 comparten el mayor puntaje observado, con 20 de 25.</div></div></div><div class="note">Los números de las celdas identifican riesgos. Por ejemplo, 01 corresponde a R-01.</div>

<div class="foot"><span>Evidencia 04   /   Controles y matriz de riesgos</span><span>07 / 10</span></div>

---

<!-- _class: dark -->

<div class="k">Riesgo prioritario</div>

# R-01 podría afectar los datos y su copia

<div class="grid" style="grid-template-columns:0.82fr 1.18fr"><div><span class="badge">R-01 &nbsp; / &nbsp; CRÍTICO</span><div class="big" style="margin:20px 0">20 / 25</div>Probabilidad 4 × Impacto 5</div><div class="item"><div class="tag">Escenario de ransomware</div><div class="head">El servidor queda cifrado.</div>Si el programa alcanza también el respaldo conectado, Rentas podría perder el acceso a los registros necesarios para cobrar y verificar pagos.</div></div><div class="note">Escenario hipotético del modelo académico. No se atribuye un incidente al municipio.</div>

<div class="foot"><span>Evidencia 04   /   Controles y matriz de riesgos</span><span>08 / 10</span></div>

---

<div class="k">Tratamiento  /  Regla 3-2-1</div>

# Una copia debe sobrevivir al incidente

<div class="flow"><div class="item"><div class="big">3</div><div class="head">Copias en total</div>El original del SIIM y dos copias de respaldo.</div><div class="item"><div class="big">2</div><div class="head">Tipos de soporte</div>Por ejemplo, discos de servidor y cinta de respaldo.</div><div class="item"><div class="big">1</div><div class="head">Copia fuera del sitio</div>Mantenerla desconectada de la red municipal.</div></div><div class="note">Primeros 30 días • Restaurar una muestra en un entorno separado y verificar los pagos.</div>

<div class="foot"><span>Evidencia 04   /   Controles y matriz de riesgos</span><span>09 / 10</span></div>

---

<!-- _class: dark -->

<div class="k">Conclusiones</div>

# ¿Podemos recuperar un pago?

<div style="font-size:35px;max-width:980px;margin-bottom:32px">La prueba de recuperación debe responder tres preguntas.</div><div class="flow"><div class="item"><div class="tag">01  /  Disponibilidad</div><div class="head">¿Se puede consultar?</div>Rentas localiza el pago tras restaurar la base.</div><div class="item"><div class="tag">02  /  Integridad</div><div class="head">¿Coincide el monto?</div>El equipo compara los datos con la muestra original.</div><div class="item"><div class="tag">03  /  Continuidad</div><div class="head">¿Cuánto tardó?</div>Informática registra el tiempo de recuperación.</div></div><div class="note">Recomendación • Documentar juntos la prueba y corregir los fallos antes de una emergencia.</div>

<div class="foot"><span>Entrega 01   /   Jorge Ramírez y Denisis Portilla</span><span>10 / 10</span></div>
