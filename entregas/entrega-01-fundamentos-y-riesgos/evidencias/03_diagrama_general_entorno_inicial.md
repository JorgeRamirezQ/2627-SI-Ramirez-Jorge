# 03 — Diagrama General del Entorno Tecnológico Inicial (Sección 1.5)

> ⚠️ **Aviso obligatorio:** **Modelo académico, no representa la red real.**  
> La arquitectura interna, segmentación y controles mostrados corresponden a un modelo conservador generado para fines académicos, basado en los sistemas públicos verificados del **GAD Municipal del Cantón Camilo Ponce Enríquez**.

---

## 1. Leyenda de Procedencia

| Etiqueta | Significado | Aplicación en el diagrama |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Sistemas y servicios públicos observables (`Portal Web Joomla`, `Webmail`, `Portal Ciudadano`, `e-GOB`, `SIIM`, `LOTAIP DPE`). |
| 🟣 | **Generado (modelo académico)** | Topología interna de red, servidores locales, firewall/router perimetral, Wi-Fi, usuarios internos y controles faltantes. |

---

## 2. Diagrama General del Entorno Inicial (Mermaid)

```mermaid
flowchart TB
    %% Externo
    subgraph EXT["🌐 Internet y Servicios Externos"]
        CIU["👥 Ciudadanos / Contribuyentes 🟢"]
        DPE["☁️ Portal Nacional de Transparencia DPE\n(transparencia.dpe.gob.ec) 🟢"]
        WEB["🌍 Portal Web Joomla\n(camiloponce.gob.ec) 🟢🟣"]
        MAIL["📧 Webmail Institucional\n(webmail.camiloponce.gob.ec) 🟢🟣"]
        PC["🏛️ Portal Ciudadano\n(portal.camiloponce.gob.ec)\n⚠️ TLS vencido observado 🟢🟣"]
        EGOB["🖥️ Sistema e-GOB\n(egob.camiloponce.gob.ec) 🟢🟣"]
    end

    %% Perímetro
    subgraph PER["🛡️ Perímetro (Modelo Académico 🟣)"]
        ISP["📡 Enlace Fibra Óptica / Router ISP 🟣"]
        FW["🧱 Firewall Perimetral Básico 🟣\n❌ Sin WAF dedicado\n❌ Sin IDS/IPS activo"]
    end

    %% Red Interna
    subgraph INT["🏢 Red Interna Municipal — Modelo Académico (No representa la red real) 🟣"]
        SW["🔀 Switch Core / Acceso LAN (Red plana, sin VLANs) 🟣"]

        subgraph USR["👥 Usuarios y Áreas Municipales 🟢🟣"]
            FIN["💰 Dirección Financiera / Rentas\n(PCs operación SIIM) 🟢🟣"]
            CAT["🗺️ Avalúos, Catastros y Planificación 🟢🟣"]
            ADM["🏛️ Alcaldía, Despacho, Talento Humano,\nObras Públicas y Sindicatura 🟢🟣"]
            TIC["🛠️ Unidad de Informática (TIC)\n(Jefe y Analista) 🟢"]
        end

        subgraph WIFI["📶 Red Inalámbrica 🟣"]
            AP["📡 Puntos de Acceso Wi-Fi\n⚠️ Sin separación clara Corporativa/Invitados 🟣"]
            MOV["📱 Dispositivos Móviles / BYOD 🟣"]
        end

        subgraph SRV["🗄️ Servidores y Datos Internos 🟣"]
            APP_SRV["🖥️ Servidor Interno de Aplicaciones y Archivos 🟣\n❌ Sin MFA ni SIEM centralizado"]
            DB_SIIM[("🗄️ Base de Datos SIIM\n(Recaudación / Catastro) 🟢🟣")]
            DB_ASIST[("🗄️ BD Control de Asistencia 🟢🟣")]
            AUTH["🔑 Directorio de Identidades Local 🟣\n⚠️ Sin políticas estrictas de contraseñas"]
            NAS["💾 Respaldo Local / NAS 🟣\n❌ Sin copia inmutable fuera de sitio (3-2-1)"]
        end
    end

    CIU -->|HTTPS / HTTP| WEB
    CIU -->|HTTPS ⚠️ TLS vencido| PC
    CIU -->|HTTPS| EGOB
    CIU <-->|SMTP / HTTPS| MAIL

    WEB --- ISP
    PC --- ISP
    EGOB --- ISP
    MAIL --- ISP
    DPE <-->|Carga mensual LOTAIP| ISP

    ISP --> FW
    FW --> SW

    SW --> FIN
    SW --> CAT
    SW --> ADM
    SW --> TIC
    SW --> AP
    AP -.->|Wi-Fi| MOV

    SW --> APP_SRV
    APP_SRV --> DB_SIIM
    APP_SRV --> DB_ASIST
    APP_SRV --> AUTH
    APP_SRV -.->|Respaldo local en la misma red| NAS
```

---

## 3. Controles Existentes vs. Controles Faltantes (🟣)

| Dominio | Controles Existentes (Modelo Inicial) | Controles Faltantes / Brechas Identificadas |
| :--- | :--- | :--- |
| **Perímetro y Web** | Firewall básico en router/gateway; HTTPS habilitado en `e-GOB`, `Webmail` y portal principal. | Sin WAF (Web Application Firewall); sin monitoreo automático de vencimiento TLS (evidenciado en `Portal Ciudadano` 🟢). |
| **Red LAN y Wi-Fi** | Conectividad cableada Ethernet e inalámbrica operativa en sedes municipales. | Red LAN plana sin segmentación por VLANs; Wi-Fi sin aislamiento estricto para invitados/BYOD; sin IDS/IPS. |
| **Identidades y Accesos** | Autenticación por usuario/contraseña en `e-GOB`, `SIIM`, `Webmail` y estaciones. | Sin autenticación multifactor (MFA) para administradores y accesos críticos; gestión básica de contraseñas. |
| **Servidores y Respaldos** | Respaldo local periódico en almacenamiento interno (NAS/disco). | Sin estrategia de respaldo 3-2-1 ni copia aislada/inmutable fuera de sitio ante ransomware; sin SIEM ni registro centralizado de eventos. |
