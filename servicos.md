# Representação dos serviços

```mermaid
flowchart TB
  subgraph Matriz
    HV[SRV-HV01 - Dell R360 / Hyper-V]
    HV --> AD[SRV-AD01 AD, DNS, DHCP, NPS]
    HV --> FILE[SRV-FILE01 Arquivos e impressão]
    HV --> ERP[SRV-ERP01 Odoo + PostgreSQL]
    HV --> MON[SRV-MON01 Zabbix]
    NAS[NAS-BKP01 backup local]
  end
  F1[Filial 1 Campinas] -- VPN IPsec --> Matriz
  F2[Filial 2 Santos] -- VPN IPsec --> Matriz
  NAS -- cópia criptografada --> CLOUD[(Nuvem)]
  IOT[Sensor sala de servidores] --> MON
```
Para o PDF/GitHub, recrie este diagrama no Draw.io (`servicos.drawio`) e exporte PNG.
