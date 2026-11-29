# Guia para desenhar plantas e topologia (você desenha; os dados abaixo já fecham)

Ferramentas: Packet Tracer (topologia) e Draw.io (plantas). Exporte PNG em `04-Redes/imagens/`.
> Observação: o documento da disciplina é contraditório sobre o Packet Tracer (em um trecho é obrigatório; nos critérios, não é exigida configuração/simulação). Confirme com o professor; desenhar a topologia no Packet Tracer e exportar a imagem atende às duas leituras.

## Legenda
PT = ponto de rede · AP = access point · SW = switch · SRV = servidor · IMP = multifuncional · ETQ = impressora de etiquetas · IOT = sensor · FW = firewall

## Matriz (São Paulo) — 37 pontos + porta do firewall (38/48 portas)
| Área | Postos | Pontos | Equipamentos |
|---|---|---|---|
| Diretoria | 2 | PT-MAT-001 a 002 | — |
| Administrativo/RH | 4 | PT-MAT-003 a 006 | IMP-MAT-01 (PT-MAT-027) |
| Financeiro | 5 | PT-MAT-007 a 011 | (usa IMP-MAT-01) |
| Comercial | 8 | PT-MAT-012 a 019 | IMP-MAT-02 (PT-MAT-028) |
| TI | 3 | PT-MAT-020 a 022 | — |
| Estoque/Expedição | 4 | PT-MAT-023 a 026 | IMP-MAT-03 (PT-MAT-029), ETQ-MAT-01 (PT-MAT-030) |
| Sala de servidores (rack 16U) | — | PT-MAT-031 (SRV-HV01 dados), PT-MAT-032 (iDRAC), PT-MAT-033 (NAS) | SW-MAT-01, FW-MAT-01, patch panels, nobreak |
| Sensor | — | PT-MAT-034 (IOT-TEMP-01) | — |
| Wi-Fi | — | PT-MAT-035 a 037 | AP-MAT-01 (Admin/Financeiro/Diretoria), AP-MAT-02 (Comercial), AP-MAT-03 (Estoque/TI) |

## Filial 1 (Campinas) e Filial 2 (Santos) — 11 pontos + firewall (12/24 portas) cada
Comercial/Atendimento PT-F1-001 a 003 · Administrativo PT-F1-004 a 005 · Estoque PT-F1-006 a 008 · IMP-F1-01 PT-F1-009 · ETQ-F1-01 PT-F1-010 · AP-F1-01 PT-F1-011. Filial 2: mesmo padrão com `F2`.

## Topologia física
Internet (matriz 500 Mbps; filiais 200 Mbps) → FW (FortiGate) de cada unidade → switch (uplink 1 GbE) → usuários, impressoras, APs (PoE). Servidor com 2 × 1 GbE no switch da matriz. VPN IPsec: FW-F1 ↔ FW-MAT (172.16.0.0/30) e FW-F2 ↔ FW-MAT (172.16.0.4/30).

## Topologia lógica
VLANs e sub-redes conforme `plano-ipv4.xlsx`; gateways no firewall; regras conforme `vlans-e-acessos.xlsx`.

## Ordem de implantação
1) Rack, nobreak e cabeamento; 2) firewall e switches; 3) servidor e serviços; 4) VPN; 5) APs; 6) estações; 7) testes.

## Checklist de validação (registre prints)
- [ ] Usuário recebe IP da faixa DHCP da própria VLAN
- [ ] Visitante navega, mas não alcança servidores
- [ ] IoT chega ao SRV-MON01 e não aos usuários
- [ ] Filial alcança SRV-FILE01 pela VPN
- [ ] Portas usadas ≤ portas do switch; quantidades batem com o inventário
