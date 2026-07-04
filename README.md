# 08 — VPN L2TP/IPSec IKEv1 Client-to-Site

> **Laboratorio de Redes y VPN** | PNetLab + Cisco IOSv + Kali Linux
> 📌 Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026

---

## Índice

1. [Objetivo del laboratorio](#1-objetivo-del-laboratorio)
2. [Objetivo de la VPN](#2-objetivo-de-la-vpn)
3. [Conceptos clave](#3-conceptos-clave)
4. [Parámetros de configuración](#4-parámetros-de-configuración)
5. [Documentación de la red](#5-documentación-de-la-red)
6. [Scripts de configuración](#6-scripts-de-configuración)
7. [Configuración del cliente Kali Linux](#7-configuración-del-cliente-kali-linux)
8. [Verificación y funcionamiento](#8-verificación-y-funcionamiento)
9. [Capturas de pantalla](#9-capturas-de-pantalla)
10. [Archivos del repositorio](#10-archivos-del-repositorio)

---

## 1. Objetivo del laboratorio

Demostrar la implementación de una VPN **Client-to-Site** usando **L2TP (Layer 2 Tunneling Protocol) sobre IPSec con IKEv1**. El router Cisco actúa como servidor **LNS (L2TP Network Server)**, y **Kali Linux** actúa como cliente remoto usando **StrongSwan** (IPSec) y **xl2tpd** (L2TP).

A diferencia de las VPNs Site-to-Site anteriores, aquí un **usuario individual** se conecta a la red corporativa desde cualquier ubicación.

---

## 2. Objetivo de la VPN

| Campo | Detalle |
|-------|---------|
| **Tipo** | Client-to-Site (usuario remoto → red corporativa) |
| **Protocolo L2** | L2TP (UDP 1701) |
| **Protocolo cifrado** | IPSec ESP (modo transport) |
| **Protocolo Fase 1** | IKEv1 |
| **Servidor** | Cisco IOSv como LNS |
| **Cliente** | Kali Linux (StrongSwan + xl2tpd) |
| **Asignación IP** | Desde pool local `172.20.31.100–150` |

---

## 3. Conceptos clave

### ¿Por qué L2TP/IPSec?

| Característica | L2TP solo | IPSec solo | L2TP/IPSec |
|----------------|-----------|-----------|------------|
| Cifrado | ❌ No | ✅ Sí | ✅ Sí |
| Asignación IP dinámica | ✅ Sí (PPP) | ❌ No | ✅ Sí |
| Autenticación usuario | ✅ CHAP/PAP | ❌ No | ✅ CHAP |
| Compatibilidad clientes | Alta | Media | Muy alta |

### Capas de encapsulación

```
Paquete enviado por Kali Linux al R1-LNS:

┌──────────────────────────────────────────────────────────────┐
│  IP Header (WAN): src 20.23.20.2  dst 20.23.13.1             │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  ESP (IPSec cifrado AES-256)                          │    │
│  │  ┌────────────────────────────────────────────────┐  │    │
│  │  │  UDP Header: puerto 1701                        │  │    │
│  │  │  ┌──────────────────────────────────────────┐  │  │    │
│  │  │  │  L2TP Header                              │  │  │    │
│  │  │  │  ┌────────────────────────────────────┐  │  │  │    │
│  │  │  │  │  PPP Frame                          │  │  │  │    │
│  │  │  │  │  ┌──────────────────────────────┐  │  │  │  │    │
│  │  │  │  │  │  IP LAN + Datos del usuario   │  │  │  │  │    │
│  │  │  │  │  └──────────────────────────────┘  │  │  │  │    │
│  │  │  │  └────────────────────────────────────┘  │  │  │    │
│  │  │  └──────────────────────────────────────────┘  │  │    │
│  │  └────────────────────────────────────────────────┘  │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### Proceso de conexión

```
Kali Linux                                    R1-LNS
    │                                              │
    │──── UDP 500: IKE Phase 1 (IKEv1) ─────────>│
    │<─────────────────────────────────────────── │
    │       Canal IPSec establecido (AES-256)      │
    │                                              │
    │──── UDP 1701: L2TP Tunnel Request ─────────>│
    │<──── L2TP Tunnel Response ────────────────── │
    │       Túnel L2TP establecido                 │
    │                                              │
    │──── PPP LCP + CHAP (vpnuser/cisco123) ─────>│
    │<──── PPP Auth OK + IP 172.20.31.100 ─────── │
    │       Sesión PPP establecida                 │
    │       IP asignada desde pool VPN_POOL        │
```

### Componentes en R1 (LNS)

```
crypto dynamic-map DYNMAP    ← Acepta cualquier cliente IP variable
        ↓
vpdn enable                  ← Habilita L2TP
vpdn-group L2TP_VPN          ← Acepta conexiones L2TP entrantes
        ↓
virtual-template1            ← Interfaz PPP por cliente
        ↓
ip local pool VPN_POOL       ← Asigna IPs a clientes
        ↓
aaa + username               ← Autenticación usuario
```

---

## 4. Parámetros de configuración

### IPSec IKEv1 (Fase 1)

| Parámetro | Valor |
|-----------|-------|
| Policy | 10 |
| Cifrado | AES-256 |
| Hash | SHA-256 |
| Auth | Pre-shared Key (wildcard) |
| Grupo DH | 14 |
| Lifetime | 86400 seg |
| PSK | `C1sc0VPN123!` address `0.0.0.0 0.0.0.0` |

### IPSec Fase 2

| Parámetro | Valor |
|-----------|-------|
| Transform Set | `TS_L2TP` |
| Protocolo | ESP |
| Cifrado | AES-256 |
| Integridad | SHA-256 |
| **Modo** | **transport** |
| Crypto map | Dynamic (DYNMAP) |

### L2TP / PPP

| Parámetro | Valor |
|-----------|-------|
| Protocolo | L2TP (UDP 1701) |
| Virtual Template | 1 |
| Auth PPP | CHAP |
| Usuario | `vpnuser` |
| Contraseña | `cisco123` |
| Pool IPs | `172.20.31.100 – 172.20.31.150` |
| IP Virtual-Template | unnumbered ethernet0/0 |

### Puertos usados

| Puerto | Protocolo | Para qué |
|--------|-----------|---------|
| UDP 500 | IKE | Negociación IKEv1 |
| UDP 4500 | NAT-T | IKE detrás de NAT |
| Proto 50 | ESP | Cifrado IPSec |
| UDP 1701 | L2TP | Túnel L2TP (dentro de IPSec) |

---

## 5. Documentación de la red

### Topología

```
  Kali Linux                    ISP                     R1-LNS         LAN Corp
  eth0:                    ┌─────────┐              ┌──────────┐    ┌─────────┐
  20.23.20.2/30            │         │              │          │    │  SW-A   │
       │                   │  ISP    │  e0/0──e0/1  │ R1 LNS   │────│         │
       │──────────────────>│         │──────────────│20.23.13.1│    │         │
                e0/1       │         │              │172.20.31.1│   └────┬────┘
             20.23.20.1    │         │              │VTmpl1    │        │
                           └─────────┘              └──────────┘    VPC-LAN
                                                                    172.20.31.10
   ◄═══ IPSec IKEv1 (UDP 500 + ESP) ═══►
   ◄═════ L2TP/PPP (UDP 1701 cifrado) ═══►

   IP asignada a Kali: 172.20.31.100 (desde VPN_POOL via PPP)
```

### Tabla de direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|-------------|----------|-------------|---------|-------------|
| R1 (LNS) | e0/1 | 20.23.13.1 | /30 | WAN hacia ISP |
| R1 (LNS) | e0/0 | 172.20.31.1 | /24 | LAN corporativa |
| R1 (LNS) | Virtual-Template1 | unnumbered e0/0 | — | Interfaz PPP clientes |
| ISP | e0/0 | 20.23.13.2 | /30 | Hacia R1 |
| ISP | e0/1 | 20.23.20.1 | /30 | Hacia Kali |
| Kali Linux | eth0 | 20.23.20.2 | /30 | WAN cliente |
| Kali VPN | ppp0 | 172.20.31.100 | /32 | IP asignada por LNS |
| VPC-LAN | eth0 | 172.20.31.10 | /24 | Host LAN corporativa |

---

## 6. Scripts de configuración

### 6.1 ISP

```bash
enable
configure terminal
hostname ISP
no ip domain-lookup

interface ethernet0/0
 description WAN-hacia-R1
 ip address 20.23.13.2 255.255.255.252
 no shutdown

interface ethernet0/1
 description WAN-hacia-Kali
 ip address 20.23.20.1 255.255.255.252
 no shutdown

end
write memory
```

### 6.2 R1 — LNS Server

```bash
enable
configure terminal
hostname R1-LNS
no ip domain-lookup

! --- INTERFACES ---
interface ethernet0/0
 description LAN-Corporativa
 ip address 172.20.31.1 255.255.255.0
 no shutdown

interface ethernet0/1
 description WAN-hacia-ISP
 ip address 20.23.13.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.13.2

! --- AAA y USUARIO ---
aaa new-model
aaa authentication ppp default local
aaa authorization network default local

username vpnuser password cisco123

! --- IPSEC IKEv1 (Fase 1) ---
crypto isakmp policy 10
 encr aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400

crypto isakmp key C1sc0VPN123! address 0.0.0.0 0.0.0.0

! --- IPSEC FASE 2 (TRANSPORT para L2TP) ---
crypto ipsec transform-set TS_L2TP esp-aes 256 esp-sha256-hmac
 mode transport

! --- DYNAMIC CRYPTO MAP ---
crypto dynamic-map DYNMAP 10
 set transform-set TS_L2TP

crypto map CMAP 10 ipsec-isakmp dynamic DYNMAP

interface ethernet0/1
 crypto map CMAP

! --- VPDN L2TP ---
vpdn enable

vpdn-group L2TP_VPN
 accept-dialin
  protocol l2tp
  virtual-template 1
 no l2tp tunnel authentication

! --- POOL DE IPs ---
ip local pool VPN_POOL 172.20.31.100 172.20.31.150

! --- VIRTUAL TEMPLATE (PPP) ---
interface virtual-template1
 ip unnumbered ethernet0/0
 peer default ip address pool VPN_POOL
 ppp authentication chap
 ppp encrypt mppe auto

end
write memory
```

---

## 7. Configuración del cliente Kali Linux

### Paso 1 — Configurar red

```bash
sudo ip addr add 20.23.20.2/30 dev eth0
sudo ip link set eth0 up
sudo ip route add default via 20.23.20.1
sudo ip route add 20.23.13.0/30 via 20.23.20.1
```

### Paso 2 — /etc/ipsec.conf

```
config setup
    charondebug="ike 2, knl 2, cfg 2"
    uniqueids=no

conn L2TP-PSK
    authby=secret
    auto=add
    keyexchange=ikev1
    type=transport
    left=20.23.20.2
    leftprotoport=17/1701
    right=20.23.13.1
    rightprotoport=17/1701
    ike=aes256-sha256-modp2048
    esp=aes256-sha256
```

### Paso 3 — /etc/ipsec.secrets

```
20.23.20.2 20.23.13.1 : PSK "C1sc0VPN123!"
```

### Paso 4 — /etc/xl2tpd/xl2tpd.conf

```
[global]
port = 1701

[lac vpn-connection]
lns = 20.23.13.1
ppp debug = yes
pppoptfile = /etc/ppp/options.l2tpd.client
length bit = yes
```

### Paso 5 — /etc/ppp/options.l2tpd.client

```
ipcp-accept-local
ipcp-accept-remote
refuse-eap
require-chap
noccp
noauth
mtu 1410
mru 1410
noipdefault
defaultroute
name vpnuser
password cisco123
```

### Paso 6 — /etc/ppp/chap-secrets

```
vpnuser    *    cisco123    *
```

### Paso 7 — Levantar la VPN

```bash
sudo ipsec restart
sudo ipsec up L2TP-PSK
sudo systemctl restart xl2tpd
sudo sh -c "echo 'c vpn-connection' > /var/run/xl2tpd/l2tp-control"
sleep 5
ip addr show ppp0
sudo ip route add 172.20.31.0/24 dev ppp0
```

---

## 8. Verificación y funcionamiento

```bash
# En R1 — Ver sesión L2TP activa
show vpdn session

# En R1 — Ver Fase 1 IKEv1
show crypto isakmp sa

# En R1 — Ver Fase 2 contadores
show crypto ipsec sa | include encaps|decaps

# En R1 — Ver usuarios PPP conectados
show ppp all

# En Kali — Ver interfaz ppp0 con IP asignada
ip addr show ppp0

# En Kali — Ping al gateway de la LAN
ping 172.20.31.1 -c 4

# En Kali — Ping a VPC interna
ping 172.20.31.10 -c 4
```

### Salida esperada — show vpdn session

```
L2TP Session Information Total tunnels 1 sessions 1
LocID  RemID  TunID  Username    State    Last Chg
8686   65130  6588   vpnuser     est      00:05:23
```

### Salida esperada — ip addr show ppp0

```
ppp0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1410
    link/ppp
    inet 172.20.31.100 peer 172.20.31.1/32 scope global ppp0
```

---

## 9. Capturas de pantalla

### 9.1 Topología en PNetLab
```
[CAPTURA 1] — R1-LNS, ISP, Kali Linux, SW-A, VPC-LAN activos.
```
### 9.2 Kali — sudo ipsec up L2TP-PSK
```
[CAPTURA 2] — Terminal de Kali mostrando negociación IKEv1 exitosa.
```
### 9.3 Kali — ip addr show ppp0
```
[CAPTURA 3] — Interfaz ppp0 activa con IP 172.20.31.100 asignada por el pool.
```
### 9.4 R1 — show vpdn session
```
[CAPTURA 4] — Sesión L2TP en estado est (established) con usuario vpnuser.
```
### 9.5 R1 — show crypto isakmp sa
```
[CAPTURA 5] — SA IKEv1 activa entre 20.23.20.2 y 20.23.13.1.
```
### 9.6 Kali — Ping a VPC-LAN
```
[CAPTURA 6] — ping 172.20.31.10 exitoso desde Kali a través del túnel VPN.
```

---

## 10. Archivos del repositorio

```
20231310_L2TP-IPSec-IKEv1-C2S/
├── README.md
├── 20231310_L2TP-IPSec-IKEv1-C2S_Documentacion.pdf
├── capturas/
│   ├── 01_topologia_pnetlab.png
│   ├── 02_kali_ipsec_up.png
│   ├── 03_kali_ppp0_ip.png
│   ├── 04_r1_vpdn_session.png
│   ├── 05_r1_isakmp_sa.png
│   └── 06_ping_lan_desde_kali.png
└── scripts/
    ├── 20231310_L2TP-IPSec-IKEv1-C2S_R1-LNS.txt
    ├── 20231310_L2TP-IPSec-IKEv1-C2S_ISP.txt
    ├── 20231310_L2TP-IPSec-IKEv1-C2S_Kali-ipsec.conf
    ├── 20231310_L2TP-IPSec-IKEv1-C2S_Kali-xl2tpd.conf
    └── 20231310_L2TP-IPSec-IKEv1-C2S_Kali-ppp-options.txt
```

---

> 📹 **Video:** Ver `links.txt`
> 📄 **PDF:** `20231310_L2TP-IPSec-IKEv1-C2S_Documentacion.pdf`

*Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026*
# L2TP-IPSec-IKEv1-C2S
