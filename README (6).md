<p align="center">
  <img src="01-Empresa/imagens/nortesul-empresa.png" alt="Ilustração da NorteSul Autopeças: matriz e duas filiais" width="85%">
</p>

<h1 align="center">NorteSul Autopeças Distribuidora</h1>
<p align="center"><b>Projeto de Infraestrutura Computacional</b><br>Arquitetura de Computadores • Sistemas Operacionais • Redes • Internet das Coisas</p>

---

## 📌 Resumo
Planejamento completo da infraestrutura de TI de uma empresa **fictícia** de distribuição de autopeças, com **matriz em São Paulo** e **filiais em Campinas e Santos**. O projeto integra computadores, servidor, sistemas, redes e um protótipo de IoT, sempre com as mesmas quantidades.

## 📊 Números do projeto
| 👥 Funcionários | 💻 Computadores | 🖥️ Servidor | 🌐 Sub-redes | 📶 Access points | 🌡️ IoT |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **50** | **42** | **1** (+ NAS) | **17** | **5** | **1** sensor |

| Unidade | Funcionários | Postos | Principais áreas |
|---|:-:|:-:|---|
| Matriz — São Paulo | 30 | 26 | Diretoria, Administrativo/RH, Financeiro, Comercial, TI, Estoque |
| Filial 1 — Campinas | 10 | 8 | Comercial, Administrativo, Estoque |
| Filial 2 — Santos | 10 | 8 | Comercial, Administrativo, Estoque |

## 🗂️ Navegue pelo projeto
| Pasta | O que você encontra |
|---|---|
| [01-Empresa](01-Empresa/) | A empresa, a estrutura e a tabela-mestra de quantidades |
| [02-Arquitetura](02-Arquitetura/) | Perfis de hardware, compatibilidade, servidor/RAID/nobreak, inventário e orçamento |
| [03-Sistemas-Operacionais](03-Sistemas-Operacionais/) | Sistemas, serviços, permissões, segurança, backup e licenças |
| [04-Redes](04-Redes/) | VLANs, plano IPv4, Wi-Fi, portas, plantas e topologia |
| [05-IoT](05-IoT/) | Monitor de temperatura da sala de servidores (Tinkercad) |
| [07-Referencias](07-Referencias/) | Fontes consultadas |

## 🧭 Visão da solução
```mermaid
flowchart TB
  NET((Internet)) --> FWM[Firewall Matriz]
  FWM --> SWM[Switch Matriz]
  SWM --> SRV[Servidor Hyper-V<br/>AD • Arquivos • ERP • Monitoramento]
  SWM --> NAS[NAS de backup]
  SWM --> USR[Usuários e Wi-Fi]
  SWM --> IOT[Sensor de temperatura]
  FWM -- VPN IPsec --> FW1[Filial 1 - Campinas]
  FWM -- VPN IPsec --> FW2[Filial 2 - Santos]
```

## 🔎 Como consultar
1. Comece por [01-Empresa](01-Empresa/) para conhecer a empresa.
2. Siga as pastas 02 a 05. Cada uma tem um `README.md` explicando seus arquivos.
3. As planilhas `.xlsx` trazem os cálculos; os `.md` trazem as explicações.

## 🛠️ Ferramentas
Excel • Word • Draw.io • Packet Tracer • Tinkercad • GitHub

## 🔗 Links técnicos
- 🌡️ Projeto IoT no Tinkercad: **COLE_O_LINK_AQUI**

---
<sub>Última atualização: 29/11/2026 • Empresa fictícia criada para fins acadêmicos.</sub>
