# 04 — Fundamentos, Estándares, Controles y Matriz de Riesgos (Secciones 2 y 3)

> **Convención de etiquetas de origen:**  
> 🟢 **Público verificado** · 🟣 **Generado (modelo académico)** · 🟢🟣 **Mixto** · ⚪ **Juicio del analista**

---

# PARTE I — FUNDAMENTOS, MODELOS Y ESTÁNDARES (SECCIÓN 2)

## 1. Aplicación de los 8 Conceptos de Seguridad al GAD Municipal (2.1)

| Concepto | Definición breve | Aplicación concreta al GAD Municipal Camilo Ponce Enríquez |
| :--- | :--- | :--- |
| **Confidencialidad** | Garantizar que la información sea accesible solo para quienes tienen autorización. | Restringir el acceso a datos personales de contribuyentes en **SIIM** (`ACT-01`), expedientes de Talento Humano y Procuraduría Síndica (`ACT-04`) conforme a la LOPDP. |
| **Integridad** | Proteger la exactitud y completitud de los datos y sistemas frente a alteraciones no autorizadas. | Evitar modificaciones indebidas en títulos de crédito en **SIIM** (`ACT-01`), avalúos catastrales y publicaciones oficiales en el **Portal Web Joomla** (`ACT-08`) o **LOTAIP** (`ACT-14`). |
| **Disponibilidad** | Asegurar que los usuarios autorizados accedan a la información y servicios cuando los necesiten. | Mantener operativos el cobro municipal en **SIIM**, el sistema **e-GOB** (`ACT-02`) y renovar a tiempo el certificado TLS del **Portal Ciudadano** (`ACT-07`, actualmente con `ERR_CERT_DATE_INVALID` 🟢). |
| **Autenticación** | Verificar la identidad de un usuario o dispositivo antes de otorgar acceso. | Exigir credenciales robustas y autenticación multifactor (MFA) para acceder a **e-GOB**, **Webmail** (`ACT-09`), administración de **SIIM** y carga en el portal **DPE LOTAIP**. |
| **Autorización** | Determinar qué acciones o recursos puede utilizar un usuario ya autenticado. | Aplicar principio de mínimo privilegio por roles: un recaudador registra cobros en **SIIM**, pero solo el administrador de TI o Tesorería autorizada gestiona parámetros críticos. |
| **Trazabilidad** | Registrar y asociar cada acción relevante con el usuario, fecha y hora que la ejecutó. | Mantener bitácoras de auditoría en **SIIM**, **e-GOB** y servidores (`ACT-05`) para identificar quién emitió, anuló o modificó un título de crédito o documento oficial. |
| **No repudio** | Impedir que una persona o entidad niegue haber realizado una acción o transacción. | Uso de cuentas nominales únicas (prohibiendo cuentas compartidas) y firmas electrónicas/registros auditables en resoluciones, oficios en **e-GOB** y comprobantes de recaudación. |
| **Continuidad de servicios** | Capacidad de mantener o recuperar operaciones críticas ante incidentes o desastres. | Implementar respaldos 3-2-1 aislados (`ACT-11`) y un procedimiento de recuperación para restablecer **SIIM** y **e-GOB** ante fallos eléctricos, de hardware o ransomware. |

---

## 2. Relación con Modelos y Estándares de Seguridad (2.2)

Dado que en **LOTAIP (Numeral 8, noviembre 2026)** 🟢 no se registran contrataciones de ciberseguridad, se adopta una estrategia progresiva y realista combinando cuatro marcos de referencia:

| Marco / Estándar | Elementos aplicables al GAD Municipal | Propósito en el caso de estudio |
| :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | Cláusula 4 (Contexto institucional y LOPDP/LOTAIP), Cláusula 6.1.2–6.1.3 (Evaluación y tratamiento de riesgos), Cláusula 8.2–8.3 (Operación), Cláusula 9.1 (Seguimiento y medición). | Establecer un Sistema de Gestión de Seguridad de la Información (SGSI) proporcional a una entidad pública cantonal. |
| **ISO/IEC 27002:2022** | Controles `5.1` (Políticas), `5.15` (Control de acceso), `5.17` (Información de autenticación), `8.5` (Autenticación segura), `8.7` (Protección contra malware), `8.8` (Gestión de vulnerabilidades técnicas), `8.13` (Respaldo), `8.15` (Registro de eventos), `8.20` (Seguridad de redes), `8.22` (Segregación de redes), `8.24` (Uso de criptografía). | Catálogo de controles específicos para cerrar brechas en servidores, web, bases de datos y red LAN/Wi-Fi. |
| **NIST CSF 2.0** | `GV.OC-01` (Contexto), `ID.AM-01/02` (Inventario), `ID.RA-01` (Vulnerabilidades), `PR.AA-01/03` (Identidad y MFA), `PR.DS-01/11` (Protección de datos y respaldos), `PR.PS-02` (Mantenimiento/parcheo), `DE.CM-01` (Monitoreo de red), `RC.RP-01` (Plan de recuperación). | Estructurar la hoja de ruta por funciones: Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar. |
| **CIS Controls v8 (IG1)** | `CIS 1` (Inventario hardware), `CIS 2` (Inventario software), `CIS 3` (Protección de datos), `CIS 4` (Configuración segura), `CIS 5` (Gestión de cuentas), `CIS 6` (Control de acceso/MFA), `CIS 7` (Gestión de vulnerabilidades), `CIS 8` (Logs), `CIS 10` (Malware), `CIS 11` (Recuperación de datos), `CIS 14` (Concientización). | Priorizar controles técnicos esenciales de bajo costo y alto impacto (*Implementation Group 1*). |

---

## 3. Medidas de Seguridad Física y Lógica Propuestas (2.3)

1. **Control de acceso físico al cuarto de servidores (Física):** Puerta con cerradura/control de acceso restringido únicamente al Jefe y Analista de la Unidad de Informática, con bitácora de ingreso y UPS/climatización básica (`ISO 27002: 7.1, 7.2`).
2. **Protección de equipos y bloqueo de sesión (Física/Lógica):** Bloqueo automático de pantalla tras 5 minutos de inactividad y prohibición de puertos USB de almacenamiento sin autorización en áreas financieras (`CIS 4`).
3. **Copias de seguridad 3-2-1 aisladas (Lógica):** Mantener 3 copias, en 2 medios distintos y 1 copia fuera de línea o fuera de sitio (desconectada de la red LAN) para proteger `ACT-01` y `ACT-05` contra ransomware (`ISO 27002: 8.13`, `CIS 11`).
4. **Antivirus / EDR centralizado en estaciones y servidores (Lógica):** Despliegue uniforme en todas las PCs (`ACT-12`) y servidores (`ACT-05`) con actualización automática de firmas (`ISO 27002: 8.7`, `CIS 10`).
5. **Gestión de parches y actualización de CMS/sistemas (Lógica):** Calendario mensual de parches para SO, motores de BD y **Portal Web Joomla** (`ACT-08`) (`ISO 27002: 8.8`, `CIS 7`).
6. **Gestión de contraseñas y MFA (Lógica):** Contraseñas de ≥12 caracteres, eliminación de cuentas genéricas compartidas y activación de MFA en cuentas administrativas, **Webmail** (`ACT-09`), **e-GOB** (`ACT-02`) y carga LOTAIP (`ISO 27002: 5.17, 8.5`, `CIS 5, 6`).
7. **Políticas de usuarios y concientización (Organizacional/Lógica):** Capacitación trimestral contra phishing e ingeniería social para todo el personal municipal (`CIS 14`).
8. **Registro centralizado de eventos (Logging) (Lógica):** Activar registros de auditoría en **SIIM**, **e-GOB**, firewall y servidor principal (`ISO 27002: 8.15`, `CIS 8`).
9. **Segmentación de red LAN y Wi-Fi (Lógica):** Separar en VLANs el tráfico de servidores críticos, estaciones administrativas y red Wi-Fi de invitados/BYOD (`ISO 27002: 8.22`).
10. **Cifrado y gestión automática de certificados TLS (Lógica):** Implementar renovación automática (ACME/Let's Encrypt) y alertas a 30 días para **Portal Ciudadano** (`ACT-07`), **e-GOB** y **Webmail** (`ISO 27002: 8.24`).

---

## 4. Tabla Relacional Activo–Amenaza–Vulnerabilidad–Impacto–Control (2.4)

| Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002:2022 / CIS v8) | NIST CSF 2.0 | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **ACT-01** BD SIIM | Ransomware / cifrado malicioso | Sin copia de respaldo 3-2-1 aislada de la red | Paralización de recaudación municipal y pérdida de títulos de crédito | `ISO 8.13` / `CIS 11` (Respaldo 3-2-1 inmutable/offline) | `PR.DS-11` | 🟢🟣 |
| **ACT-03** Identidades | Robo de credenciales / acceso indebido | Ausencia de MFA y contraseñas débiles/reutilizadas | Acceso transversal a SIIM, e-GOB y Webmail | `ISO 8.5` / `CIS 6` (MFA obligatorio y política de contraseñas) | `PR.AA-03` | 🟣 |
| **ACT-07** Portal Ciudadano | Interrupción de servicio / pérdida de confianza | Certificado TLS vencido (`ERR_CERT_DATE_INVALID` 🟢) sin alerta automática | Bloqueo por navegadores e imposibilidad de trámites ciudadanos | `ISO 8.24` / `CIS 3` (Renovación TLS automática y monitoreo) | `PR.DS-02` | 🟢 |
| **ACT-08** Portal Web Joomla | Defacement / explotación web | CMS/extensiones desactualizadas y sin WAF | Alteración de imagen institucional o redirecciones maliciosas | `ISO 8.8` / `CIS 7` (Parcheo continuo y endurecimiento web) | `PR.PS-02` | 🟢🟣 |
| **ACT-06** Red LAN/Wi-Fi | Propagación lateral / interceptación Wi-Fi | Red LAN plana sin VLANs y Wi-Fi sin aislamiento de invitados | Compromiso masivo de equipos desde un punto infectado o móvil | `ISO 8.22` / `CIS 12` (Segmentación por VLAN y WPA2/WPA3) | `PR.IR-01` | 🟣 |
| **ACT-09** Webmail | Phishing e ingeniería social | Falta de MFA y baja concientización de usuarios | Compromiso de cuentas oficiales y envío de fraude interno/externo | `ISO 6.3` / `CIS 14` (Capacitación anti-phishing + MFA) | `PR.AT-01` | 🟢🟣 |
| **ACT-04** Datos sensibles | Exfiltración / incumplimiento LOPDP | Privilegios excesivos y falta de registro de consultas | Sanciones legales (LOPDP) y exposición de datos ciudadanos | `ISO 5.15, 8.15` / `CIS 3, 8` (Mínimo privilegio y auditoría) | `PR.AA-05` | 🟢🟣 |

---

## 5. Justificación de Controles Prioritarios (2.5)

1. **Respaldo 3-2-1 aislado (`ISO 8.13` / `CIS 11`) para `R-01` (`ACT-01`, `ACT-05`, `ACT-11`):**  
   *Por qué este control y no un SIEM/EDR comercial costoso primero:* Sin presupuesto de TI registrado en noviembre 2026, un SIEM empresarial supera la capacidad financiera del GAD. Un respaldo 3-2-1 con copia desconectada/offline cuesta una fracción mínima y garantiza continuidad operativa de **SIIM** incluso si ocurre un ataque de ransomware exitoso.
2. **MFA en cuentas críticas y Webmail (`ISO 8.5` / `CIS 6`) para `R-02` (`ACT-03`, `ACT-02`, `ACT-09`):**  
   *Por qué este control:* Cierra de inmediato la brecha más explotada en phishing y robo de credenciales sin requerir inversión en hardware adicional (puede implementarse con apps TOTP gratuitas).
3. **Renovación automática TLS (`ISO 8.24`) para `R-04` (`ACT-07`):**  
   *Por qué este control:* Resuelve un problema público real ya observado (`ERR_CERT_DATE_INVALID` en `portal.camiloponce.gob.ec`) con costo cero mediante automatización ACME/Let's Encrypt y monitoreo básico.
4. **Segmentación VLAN y aislamiento Wi-Fi (`ISO 8.22`) para `R-05` (`ACT-06`):**  
   *Por qué este control:* Aprovecha la capacidad de administración lógica de switches/APs ya existentes para contener la propagación lateral antes de adquirir equipamiento nuevo.

---

# PARTE II — GESTIÓN DEL RIESGO, AMENAZAS Y VULNERABILIDADES (SECCIÓN 3)

## 6. Amenazas Internas y Externas Aplicadas al GAD (3.1)

- **Malware y Ransomware (Externa/Interna):** Infección en estaciones de Rentas o Secretaría vía adjuntos o USB que cifra archivos compartidos y bases locales (`ACT-01`, `ACT-05`, `ACT-12`).
- **Phishing e Ingeniería Social (Externa):** Correos suplantando a entidades públicas (SRI, SERCOP, DPE) o autoridades municipales dirigidos al `Webmail` (`ACT-09`) para robar credenciales.
- **Accesos no autorizados y Robo de credenciales (Externa/Interna):** Uso de contraseñas débiles o compartidas para ingresar a **e-GOB**, **SIIM** o el portal **DPE LOTAIP**.
- **Pérdida de información (Interna):** Borrado accidental o daño físico de equipos sin respaldo actualizado fuera de sitio.
- **Errores humanos y Fallas de configuración (Interna):** Olvido de renovación de certificado TLS en **Portal Ciudadano** (`ACT-07` 🟢), permisos excesivos en carpetas o fallos al cargar reportes LOTAIP.
- **Ataques a servicios web y bases de datos (Externa):** Explotación de vulnerabilidades en **Portal Web Joomla** (`ACT-08`), **e-GOB** (`ACT-02`) o intentos de inyección SQL.
- **Interceptación en redes inalámbricas (Externa/Proximidad):** Acceso no autorizado a la red Wi-Fi municipal desde zonas de atención ciudadana si no existe separación de red de invitados (`ACT-06`, `ACT-15`).

---

## 7. Perfiles de Posibles Atacantes (3.2)

| Perfil de Atacante | Motivación | Vector Probable en el GAD | Nivel de Riesgo |
| :--- | :--- | :--- | :---: |
| **Usuario interno negligente** | Sin intención maliciosa (descuido o desconocimiento) | Clic en phishing, uso de USB personal, errores en carga LOTAIP o contraseñas débiles. | Alto |
| **Usuario interno malintencionado** | Beneficio económico, alteración de cobros o represalia | Alteración/borrado en **SIIM**, extracción de datos de contribuyentes o sabotaje interno. | Alto |
| **Ciberdelincuente** | Extorsión financiera (ransomware) o fraude | Ransomware contra servidores internos (`ACT-05`) o compromiso de **Webmail**. | Crítico |
| **Bot automatizado** | Escaneo masivo de vulnerabilidades conocidas | Explotación automatizada de plugins desactualizados en **Joomla** (`ACT-08`) o fuerza bruta. | Alto |
| **Atacante externo / Oportunista** | Curiosidad, vandalismo (defacement) o acceso gratuito | Desfiguración del portal web o conexión a Wi-Fi municipal desde exteriores. | Medio–Alto |
| **Competidor desleal / Actor interesado** | Acceso anticipado a información de contratación o litigios | Ingeniería social dirigida a Contratación Pública o Procuraduría Síndica. | Medio |

---

## 8. Matriz de Riesgos 5×5 (3.3)

**Criterios de evaluación (⚪ Juicio del analista):**  
- **Probabilidad (P):** `1 = Muy Baja`, `2 = Baja`, `3 = Media`, `4 = Alta`, `5 = Muy Alta`.  
- **Impacto (I):** `1 = Insignificante`, `2 = Menor`, `3 = Moderado`, `4 = Mayor`, `5 = Catastrófico`.  
- **Nivel de Riesgo (`NR = P × I`):** 🔴 **Crítico** `16–25` · 🟠 **Alto** `10–15` · 🟡 **Moderado** `5–9` · 🟢 **Bajo** `1–4`.

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| **R-01** | **ACT-01, ACT-05, ACT-11** (SIIM / Servidores / NAS) | Ransomware / cifrado de datos | Respaldo local en la misma red sin copia 3-2-1 aislada ni EDR completo | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** Implementar respaldo 3-2-1 offline/inmutable y EDR en servidores | 0–30 d | 🟣 |
| **R-02** | **ACT-03, ACT-02, ACT-09** (Identidades / e-GOB / Webmail) | Robo de credenciales y acceso no autorizado | Sin MFA obligatorio y uso de contraseñas simples o reutilizadas | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** Activar MFA en cuentas críticas/Webmail y política de contraseñas ≥12 caracteres | 0–30 d | 🟣 |
| **R-03** | **ACT-09, ACT-12** (Webmail / PCs) | Phishing e ingeniería social | Falta de capacitación continua y filtrado básico de correo | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** Campaña de concientización trimestral, MFA y reglas SPF/DKIM/DMARC | 0–30 d | 🟢🟣 |
| **R-04** | **ACT-07** (Portal Ciudadano) | Interrupción de servicio / pérdida de confianza ciudadana | Certificado TLS vencido (`ERR_CERT_DATE_INVALID` 🟢) sin renovación automática | 5 | 4 | **20** | 🔴 Crítico | **Mitigar:** Renovar certificado TLS y configurar renovación automática (ACME) + alertas | 0–30 d | 🟢 |
| **R-05** | **ACT-06** (Red LAN / Wi-Fi) | Propagación lateral de malware | Red LAN plana sin segmentación VLAN ni aislamiento de invitados | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** Segmentar red en VLANs (Servidores, Admin, Invitados) y ACLs internas | 1–3 m | 🟣 |
| **R-06** | **ACT-08** (Portal Web Joomla) | Defacement o explotación por bots automatizados | CMS/plugins sin calendario estricto de parches y sin WAF | 4 | 3 | **12** | 🟠 Alto | **Mitigar:** Parcheo mensual de Joomla, respaldo pre-cambio y WAF básico/CDN | 1–3 m | 🟢🟣 |
| **R-07** | **ACT-04** (Datos sensibles LOPDP) | Exfiltración o fuga de datos personales | Privilegios excesivos y falta de auditoría de consultas en BD | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** Aplicar principio de mínimo privilegio y habilitar logs de acceso | 1–3 m | 🟢🟣 |
| **R-08** | **ACT-01** (BD SIIM) | Alteración indebida o fraude interno en títulos de crédito | Controles insuficientes de segregación de funciones y trazabilidad | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** Cuentas nominales únicas, auditoría de transacciones y revisión periódica | 1–3 m | 🟢🟣 |
| **R-09** | **ACT-05, ACT-12** (Servidores / PCs) | Infección por malware vía USB o descargas | Puertos USB habilitados sin restricción y parcheo irregular de SO | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Bloqueo de medios extraíbles en áreas críticas y parcheo automatizado | 1–3 m | 🟣 |
| **R-10** | **ACT-06, ACT-15** (Wi-Fi / Móviles) | Interceptación o acceso no autorizado a Wi-Fi desde exteriores | Wi-Fi corporativa mezclada con visitantes o cifrado/clave compartida | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Red de invitados aislada, WPA2/WPA3 robusto y rotación de claves | 1–3 m | 🟣 |
| **R-11** | **ACT-14** (Portal DPE LOTAIP) | Carga errónea o modificación no autorizada de reportes | Credenciales compartidas o falta de doble validación previa | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** Lista de verificación previa a publicación y credenciales nominales | 3–6 m | 🟢🟣 |
| **R-12** | **ACT-13** (BD Control de Asistencia) | Alteración o caída del registro de marcaciones | Falta de respaldo dedicado e integración de monitoreo | 2 | 3 | **6** | 🟡 Moderado | **Mitigar:** Incluir BD de asistencia en rutina de respaldo 3-2-1 | 3–6 m | 🟢🟣 |
| **R-13** | **ACT-15** (Dispositivos móviles BYOD) | Pérdida o robo de equipo con correo institucional | Sin bloqueo remoto ni separación de datos laborales/personales | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** Exigir PIN/biometría, cifrado de dispositivo y política BYOD | 3–6 m | 🟣 |
| **R-14** | **ACT-10** (Repositorios de actas/contratos) | Pérdida de disponibilidad por fallo eléctrico o de disco | Falta de UPS con autonomía adecuada y respaldo versionado | 2 | 4 | **8** | 🟡 Moderado | **Mitigar:** Mantenimiento de UPS, control de versiones y respaldo externo | 3–6 m | 🟢🟣 |

---

## 9. Mapa de Calor 5×5 (Ubicación de Riesgos)

| Probabilidad \ Impacto | 1 (Insignif.) | 2 (Menor) | 3 (Moderado) | 4 (Mayor) | 5 (Catastrófico) |
| :-: | :-: | :-: | :-: | :-: | :-: |
| **5 (Muy Alta)** | — | — | — | 🔴 **R-04** (20) | — |
| **4 (Alta)** | — | — | 🟠 **R-06** (12) | 🔴 **R-03** (16), **R-05** (16) | 🔴 **R-01** (20), **R-02** (20) |
| **3 (Media)** | — | — | 🟡 **R-11** (9), **R-13** (9) | 🟠 **R-09** (12), **R-10** (12) | 🟠 **R-07** (15), **R-08** (15) |
| **2 (Baja)** | — | — | 🟡 **R-12** (6) | 🟡 **R-14** (8) | — |
| **1 (Muy Baja)** | — | — | — | — | — |

---

## 10. Priorización Justificada y Hoja de Ruta (3.4)

### Criterios de Priorización (⚪)
1. **Nivel de riesgo (`NR ≥ 16`):** Atención inmediata a riesgos críticos que paralizan la operación municipal o exponen múltiples sistemas.
2. **Impacto operativo, financiero y legal:** Prioridad máxima a la continuidad de recaudación (**SIIM**), atención ciudadana (**Portal Ciudadano**) y cumplimiento de **LOPDP/LOTAIP**.
3. **Relación costo–esfuerzo:** Dado que no constan inversiones recientes de ciberseguridad en LOTAIP noviembre 2026 (🟢), se priorizan controles de **alto impacto y bajo/nulo costo de licenciamiento** en los primeros 30 días.

### Hoja de Ruta de Tratamiento

| Horizonte | Riesgos Atendidos | Acciones Prioritarias | Tipo de Control |
| :--- | :--- | :--- | :--- |
| **0–30 días** *(Atención Inmediata)* | **R-04, R-01, R-02, R-03** | 1. Renovar y automatizar el certificado TLS del **Portal Ciudadano** (`R-04`).<br>2. Implementar copia de respaldo 3-2-1 desconectada/offline para **SIIM** y servidor principal (`R-01`).<br>3. Activar MFA en cuentas administrativas, **Webmail** y **e-GOB** (`R-02`).<br>4. Iniciar campaña básica anti-phishing y configurar SPF/DKIM/DMARC (`R-03`). | Correctivo y Preventivo |
| **1–3 meses** *(Corto Plazo)* | **R-05, R-07, R-08, R-06, R-09, R-10** | 1. Segmentar red LAN en VLANs y aislar red Wi-Fi de invitados (`R-05`, `R-10`).<br>2. Aplicar mínimo privilegio, cuentas nominales y logs de auditoría en **SIIM** (`R-07`, `R-08`).<br>3. Establecer ciclo mensual de parches en **Joomla**, servidores y PCs + bloqueo USB (`R-06`, `R-09`). | Preventivo y Detectivo |
| **3–6 meses** *(Mediano Plazo)* | **R-11, R-13, R-14, R-12** | 1. Formalizar políticas internas de seguridad, política BYOD y lista de verificación LOTAIP (`R-11`, `R-13`).<br>2. Integrar BD de asistencia al esquema 3-2-1 y revisar UPS/contingencia física (`R-12`, `R-14`). | Preventivo y de Monitoreo |
