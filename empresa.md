# NorteSul Autopeças Distribuidora (empresa fictícia)

**Ramo:** distribuição atacadista de autopeças (filtros, freios, suspensão, elétrica) para oficinas e lojas do estado de São Paulo.
**Produtos/serviços:** venda por pedido (telefone, e-mail e portal), separação, etiquetagem e expedição.
**Horário:** segunda a sexta, 8h–18h; expedição em 2 turnos (6h–14h e 12h–20h). Sábado só plantão da TI sobre o sensor.
**Como a tecnologia participa:** ERP web (pedidos, estoque, financeiro, notas), etiquetas térmicas na expedição, arquivos compartilhados, e-mail/videoconferência e monitoramento da sala de servidores.

## Cenário escolhido: A — matriz e duas filiais
| Unidade | Funcionários | Departamentos |
|---|---|---|
| Matriz (São Paulo) | 30 | Diretoria 2, Administrativo/RH 4, Financeiro 5, Comercial 8, TI 3, Estoque e Expedição 8 |
| Filial 1 (Campinas) | 10 | Comercial/Atendimento 3, Administrativo 2, Estoque e Expedição 5 |
| Filial 2 (Santos) | 10 | Comercial/Atendimento 3, Administrativo 2, Estoque e Expedição 5 |
| **Total** | **50** | 42 postos de computador (o estoque compartilha postos entre turnos) |

## Organograma (texto)
Diretoria → Administrativo/RH, Financeiro, Comercial, TI, Estoque e Expedição (Matriz) → responsáveis locais nas filiais (Administrativo e Estoque).

## Necessidades tecnológicas iniciais
- Todos os setores: ERP (navegador), e-mail, arquivos compartilhados, Internet e Wi-Fi.
- Financeiro/Administrativo/Comercial: planilhas, videoconferência, impressão multifuncional.
- Estoque e Expedição: ERP, impressão de etiquetas.
- TI: administração de servidores, virtualização, monitoramento, backup.
- Servidores na matriz (autenticação, arquivos, ERP/banco, monitoramento); filiais acessam via VPN.
- IoT: sensor de temperatura na sala de servidores da matriz.
