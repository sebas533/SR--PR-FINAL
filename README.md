# 🔐 Laboratorio M4 — Administración Centralizada con RADIUS y Roles

> **Curso:** Hacking Ético 1 | **Matrícula:** 2168  
> **Repositorio:** [SR--PR-FINAL](https://github.com/sebas533/SR--PR-FINAL)

---

## 🎬 Video de Demostración

[![Ver Video](https://img.shields.io/badge/▶%20Ver%20Video%20en%20YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/iUTW3QlKZWE)

---

## 📋 Descripción

Implementación de administración centralizada de equipos de red (router y switch Cisco) mediante **RADIUS + Active Directory + NPS** sobre Windows Server 2022. Cada técnico accede con su cuenta de dominio y solo con los permisos de su rol (niveles 1, 7 y 15).

**Escenario:** El equipo de TI requiere que cada técnico ingrese a los equipos con su cuenta de dominio y solo con los permisos de su rol.

---

## 🗺️ Topología

> Red: `10.21.68.0/24` derivada de matrícula **2168**

![Topologia](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/Topologia.png)

| Dispositivo | Hostname | IP | Rol |
|---|---|---|---|
| Router C7200 | R1-2168 | 10.21.68.1 | Gateway / Cliente RADIUS |
| Switch IOSvL2 | SW-2168 | 10.21.68.2 | Cliente RADIUS |
| Windows Server 2022 | SRV-AD | 10.21.68.10 | AD DS + NPS (RADIUS Server) |
| Ubuntu Server | UbuntuSv-1 | 10.21.68.100 | PC Administrador |

---

## 📁 Estructura del Repositorio

```
SR--PR-FINAL/
├── Configs/
│   ├── R1.txt          ← Configuración completa del router
│   └── SW.txt          ← Configuración completa del switch
├── PR-FINAL/
│   ├── Topologia.png
│   ├── Directivas de red.png
│   ├── clientes radius.png
│   ├── SSH nivel 15,7,1 en R1.png
│   ├── SSH nivel 15 SW.png
│   ├── SSH nivel 7,1 SW.png
│   ├── nivel 7 conf t falla, show r funcionable R1.png
│   ├── nivel 7 conf t falla, show r funcionable sw.png
│   ├── localadmin entra sv apagado R1.png
│   ├── localadmin entra, sv apagado S....png
│   ├── show aaa radius server apoaagdo.png
│   ├── radius apagado sw.png
│   ├── show loggin.png
│   ├── R1-Show login.png
│   ├── show ip int brief R1.png
│   ├── show ip int brief SW.png
│   ├── visor de eventos 6272.png
│   └── viso de eventos 6273.png
├── Scripts/
│   └── scripts.txt     ← Scripts PowerShell AD + NPS
└── README.md
```

---

## ✅ Objetivos Cumplidos

---

### 1️⃣ (1 pt) Direccionamiento y Conectividad Base

> IP basada en matrícula `2168` → Red `10.21.68.0/24` | Hostnames: `R1-2168` y `SW-2168`

**R1 — Show IP Interface Brief:**

![Show IP R1](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/show%20ip%20int%20brief%20R1.png)

**SW — Show IP Interface Brief:**

![Show IP SW](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/show%20ip%20int%20brief%20SW.png)

---

### 2️⃣ (2 pts) RADIUS en Ambos Equipos

> Router y Switch configurados como clientes RADIUS de NPS. Acceso SSH con cuenta de dominio demostrado en ambos.

**Clientes RADIUS registrados en NPS (R1: 10.21.68.1 | SW: 10.21.68.2):**

![Clientes RADIUS](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/clientes%20radius.png)

**SSH con cuenta de dominio — Niveles 15, 7 y 1 en R1:**

![SSH R1 niveles](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/SSH%20nivel%2015%2C7%2C1%20en%20R1.png)

**SSH con cuenta de dominio — Nivel 15 en SW:**

![SSH SW nivel 15](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/SSH%20nivel%2015%20SW.png)

---

### 3️⃣ (2 pts) Roles por Grupo — Niveles 1, 7 y 15

> Grupos en AD: `GrupoNivel1`, `GrupoNivel7`, `GrupoNivel15` con políticas NPS y Cisco-AV-Pair `shell:priv-lvl=X`

**Directivas de red configuradas en NPS:**

![Directivas de red](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/Directivas%20de%20red.png)

**Nivel 7 — puede `show running-config` pero NO puede `configure terminal`:**

![Nivel 7 R1](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/nivel%207%20conf%20t%20falla%2C%20show%20r%20funcionable%20R1.png)

![Nivel 7 SW](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/nivel%207%20conf%20t%20falla%2C%20show%20r%20funcionable%20sw.png)

**SSH niveles 7 y 1 en SW:**

![SSH SW 7 y 1](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/SSH%20nivel%207%2C1%20SW.png)

---

### 4️⃣ (2 pts) Respaldo Local

> Con servidor **apagado**: usuario local entra. Con servidor **encendido**: usuario local no sustituye a RADIUS.

**localadmin entra en R1 con servidor apagado:**

![Local R1](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/localadmin%20entra%20sv%20apagado%20R1.png)

**localadmin entra en SW con servidor apagado:**

![Local SW](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/localadmin%20entra%2C%20sv%20apagado%20S....png)

**Show AAA servers — RADIUS marcado como DOWN:**

![RADIUS down](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/show%20aaa%20radius%20server%20apoaagdo.png)

**RADIUS apagado en SW:**

![RADIUS SW down](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/radius%20apagado%20sw.png)

---

### 5️⃣ (2 pts) Auditoría

> Logs de autenticación, autorización, accounting y bloqueo ante intentos fallidos (`login block-for 60 attempts 3 within 30`).

**Show login — bloqueo activado (QUIET_MODE_ON):**

![Show login](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/R1-Show%20login.png)

**Show logging — accesos exitosos, fallidos y bloqueo en R1:**

![Show logging](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/show%20loggin.png)

**Visor de eventos — ID 6272 (acceso concedido por NPS):**

![Eventos 6272](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/visor%20de%20eventos%206272.png)

**Visor de eventos — ID 6273 (acceso denegado por NPS):**

![Eventos 6273](https://raw.githubusercontent.com/sebas533/SR--PR-FINAL/main/PR-FINAL/viso%20de%20eventos%206273.png)

---

### 6️⃣ (1 pt) Repositorio de GitHub

> Repositorio organizado con carpeta de evidencias, configuraciones y scripts.

| Carpeta | Contenido |
|---|---|
| `Configs/` | Running-config de R1 y SW |
| `PR-FINAL/` | Capturas de evidencia de cada objetivo |
| `Scripts/` | Scripts PowerShell para AD y NPS |

---

## 🗺️ Mapa Interactivo de la Red

```
                    ┌─────────────────────┐
                    │   Windows Server     │
                    │   SRV-AD.lab.local   │
                    │   10.21.68.10        │
                    │   AD DS + NPS        │
                    └──────────┬──────────┘
                               │ VMnet2
                          ┌────┴────┐
                          │  Cloud1  │
                          │ (VMnet2) │
                          └────┬────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
    ┌─────────┴────────┐  ┌────┴──────────────┐ │
    │    R1-2168        │  │    SW-2168         │ │
    │   10.21.68.1      │  │   10.21.68.2  SVI  │ │
    │   FastEthernet0/0 ├──┤   IOSvL2           │ │
    │   Cliente RADIUS  │  │   Cliente RADIUS    │ │
    └───────────────────┘  └────────┬───────────┘ │
                                    │             │
                           ┌────────┴──────────┐  │
                           │   UbuntuSv-1       │  │
                           │   10.21.68.100     │  │
                           │   PC Administrador │  │
                           └───────────────────┘  │
```

---

## 🔧 Detalles de Implementación

### AAA en R1 y SW

```
aaa new-model
aaa authentication login default group radius local
aaa authentication enable default group radius enable
aaa authorization exec default group radius local if-authenticated
aaa accounting exec default start-stop group radius
login block-for 60 attempts 3 within 30
```

### Roles implementados

| Grupo AD | Usuario | Privilegio IOS | Puede |
|---|---|---|---|
| GrupoNivel15 | usr-nivel15 | 15 | Todo — configure terminal, show, ping |
| GrupoNivel7 | usr-nivel7 | 7 | show run, ping, traceroute — NO conf t |
| GrupoNivel1 | usr-nivel1 | 1 | Comandos básicos únicamente |

### NPS — Atributo Cisco

```
Atributo: Cisco-AV-Pair
Valor:    shell:priv-lvl=15  (o 7 o 1 según el grupo)
```

---

*Lab M4 — Seguridad de Redes | Matrícula 2168*
