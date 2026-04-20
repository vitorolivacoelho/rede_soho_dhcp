# 🌐 Projeto de Redes — Cisco Packet Tracer
 
Simulação de uma rede segmentada de pequeno porte configurada do zero no **Cisco Packet Tracer**, cobrindo roteamento entre sub-redes, DHCP, DNS e controle de acesso com ACL estendida.
 
---
 
## 📋 Visão Geral
 
Este projeto faz parte da minha jornada de aprendizado em **redes e cibersegurança**. O objetivo foi construir uma rede funcional com segmentação lógica, automação de endereçamento e regras de controle de acesso — conceitos fundamentais cobrados em certificações como CCNA e CompTIA Security+.
 
---
 
## 🖧 Topologia
 
```
                        ┌─────────────┐
        ┌───────────────│  Roteador   │───────────────┐
        │  Gig0/0       │ Cisco 2911  │  Gig0/2       │
        │               └──────┬──────┘               │
        │                      │ Gig0/1               │
        ▼                      ▼                      ▼
  ┌──────────┐           ┌──────────┐           ┌──────────┐
  │  Switch  │           │ Servidor │           │  Switch  │
  │ (Rede 01)│           │ (Rede 03)│           │ (Rede 02)│
  └──────────┘           └──────────┘           └─────┬────┘
 hosts com fio            DNS + HTTP                  │                 
                                               ┌──────────────┐
                                               │ Access Point │
                                               └──────────────┘
                                                hosts wireless
```
 
---
 
## 📡 Endereçamento IP
 
| Sub-rede | Interface | Rede         | Máscara           | Gateway       | Faixa DHCP           |
|----------|-----------|--------------|-------------------|---------------|----------------------|
| Rede 01  | Gig0/0    | 192.168.1.0  | 255.255.255.0 /24 | 192.168.1.1   | .10 – .254           |
| Rede 02  | Gig0/1    | 192.168.2.0  | 255.255.255.0 /24 | 192.168.2.1   | .10 – .254           |
| Rede 03  | Gig0/2    | 192.168.3.0  | 255.255.255.0 /24 | 192.168.3.1   | Estático (Servidor)  |
 
> O servidor possui IP estático `192.168.3.200` para garantir consistência no DNS.
 
---
 
## ⚙️ O Que Foi Configurado
 
### 1. Roteador — Interfaces e Sub-redes
Cada interface do Cisco 2911 foi configurada com o IP de gateway da sua respectiva sub-rede:
 
```
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 no shutdown
```
 
### 2. DHCP
Configurado diretamente no roteador, com pools separados para as redes 01 e 02:
 
```
ip dhcp excluded-address 192.168.1.2 192.168.1.9
ip dhcp excluded-address 192.168.2.2 192.168.2.9
 
ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.3.200
 
ip dhcp pool W
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 192.168.3.200
```
 
### 3. DNS
Servidor DNS configurado no Server PT (`192.168.3.200`) via GUI do Packet Tracer:
- Serviço DNS: **ON**
- Registro A: `www.servidor.local` → `192.168.3.200`
### 4. ACL Estendida
Aplicada na interface `Gig0/0` (inbound) para controlar o tráfego da Rede 01 ao servidor:
 
```
access-list 101 permit tcp any host 192.168.3.200 eq 80
access-list 101 deny icmp any host 192.168.3.200
access-list 101 permit ip any any
 
interface GigabitEthernet0/0
 ip access-group 101 in
```
 
| Regra | Protocolo | Ação    | Efeito                              |
|-------|-----------|---------|-------------------------------------|
| 1ª    | TCP 80    | permit  | Acesso HTTP ao servidor liberado    |
| 2ª    | ICMP      | deny    | Ping ao servidor bloqueado          |
| 3ª    | IP        | permit  | Todo o restante do tráfego liberado |
 
---
 
## ✅ Testes Realizados
 
| Teste                    | Resultado       |
|--------------------------|-----------------|
| Ping ao servidor (Rede 01) | ❌ Bloqueado (ACL) |
| Acesso HTTP ao servidor  | ✅ Permitido     |
| Ping entre Rede 01 e 02  | ✅ Permitido     |
| IP automático via DHCP   | ✅ Funcionando   |
| Resolução DNS            | ✅ Funcionando   |
 
---
 
## 🛠️ Tecnologias e Conceitos
 
- Cisco Packet Tracer
- Roteamento estático inter-VLAN (Router-on-a-stick simplificado)
- DHCP Server no roteador
- DNS Server
- ACL Estendida (Extended Access Control List)
- Segmentação de rede / sub-redes IPv4
---
 
## 📚 Relacionado a
 
- CompTIA Security+
- Cisco CCNA
- eJPT (eLearnSecurity Junior Penetration Tester)
---
 
## 👤 Autor
 
**Vitor Oliva Coelho** — estudante de cibersegurança aprendendo na prática.
