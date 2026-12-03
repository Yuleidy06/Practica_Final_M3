# VPN Sitio a Sitio — GRE + IPsec + OSPF

**Autora:** Yuleidy Barrientos · **Matrícula:** 2022-0949
**Asignatura:** Seguridad en Redes — ITLA

## 🎥 Video de la práctica
▶️ **[Ver video en YouTube](https://youtu.be/QUn6nv1rD3k)**

## 📌 Propósito del laboratorio
Conectar dos sedes de forma segura a través de Internet, intercambiando rutas dinámicas de manera cifrada. Se implementa una VPN sitio a sitio: un túnel GRE que une las sedes a través del ISP, protegido con IPsec (solo tráfico ESP), y OSPF autenticado corriendo únicamente por el túnel. En la Sede A se usan VLAN 10 y 20 con router-on-a-stick y DHCP, y ambas sedes aplican NAT. El ISP no conoce las redes privadas.

## 🗺️ Topología
![Topología](PF.GNS3/topologia.png)

## 🔢 Tabla de direccionamiento (matrícula 2022-0949)
| Segmento | Dispositivo (Interfaz) | Dirección IP |
|---|---|---|
| VLAN 10 (Sede A) | SEDE-A Fa0/0.10 | 10.10.49.1/24 |
| VLAN 20 (Sede A) | SEDE-A Fa0/0.20 | 10.20.49.1/24 |
| LAN Sede B | SEDE-B Fa1/0 | 10.30.49.1/24 |
| WAN Sede A – ISP | SEDE-A Fa1/0 | 200.1.49.1/30 |
| WAN Sede A – ISP | ISP Fa0/0 | 200.1.49.2/30 |
| WAN ISP – Sede B | ISP Fa1/0 | 200.2.49.1/30 |
| WAN ISP – Sede B | SEDE-B Fa0/0 | 200.2.49.2/30 |
| Túnel GRE | SEDE-A Tunnel0 | 172.16.49.1/30 |
| Túnel GRE | SEDE-B Tunnel0 | 172.16.49.2/30 |

## ⚙️ Descripción de lo implementado
Router-on-a-stick + DHCP en SEDE-A; NAT/PAT en ambas sedes con rutas por defecto; túnel GRE (172.16.49.0/30) con MTU 1400 y MSS 1360; IPsec (ISAKMP AES-256/SHA/DH-5 + ESP) protegiendo el túnel; OSPF autenticado (MD5) corriendo solo por el túnel.

## ✅ Evidencias por requisito

### Requisito 2 — LAN e Internet (VLANs, DHCP, NAT)
![DHCP](PF.GNS3/PF4.png)
![NAT y conectividad pública](PF.GNS3/PF1.png)
![ISP sin redes privadas](PF.GNS3/PF2.png)

### Requisito 3 — Túnel GRE
![Configuración GRE](PF.GNS3/PF3.png)
![Traceroute por el túnel](PF.GNS3/PF4.png)

### Requisito 4 — Cifrado IPsec
![Asociaciones de seguridad](PF.GNS3/pf5.png)
![Wireshark: solo ESP](PF.GNS3/pf6.png)

### Requisito 5 — OSPF sobre el túnel
![Vecino OSPF FULL](PF.GNS3/pf7.png)
![Ruta aprendida por OSPF](PF.GNS3/pf8.png)
![Ping LAN a LAN](PF.GNS3/pf9.png)
![Desaparición al bajar el túnel](PF.GNS3/pf10.png)
