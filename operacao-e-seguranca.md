# Plano de operação e segurança

| Tema | Procedimento | Responsável | Frequência | Como verificar |
|---|---|---|---|---|
| Atualizações | WSUS/GPO: testar em 2 PCs da TI e liberar aos demais | TI | Mensal (críticas em até 7 dias) | Relatório de conformidade |
| Proteção contra malware | Microsoft Defender gerenciado por GPO | TI | Contínua | Painel/alertas no Zabbix |
| Firewall | Regras por VLAN (ver Redes); VPN apenas entre unidades | TI | Revisão trimestral | Exportar regras |
| Criptografia | BitLocker em notebooks e na TI; backups criptografados | TI | Na instalação | `manage-bde -status` |
| Logs | Auditoria de logon e acesso a pastas sensíveis; retenção 12 meses | TI | Contínua; revisão semanal | Revisão e amostragem |
| Contas administrativas | Contas separadas, MFA, rodízio de senha | Líder da TI | Revisão trimestral | Lista de membros dos grupos privilegiados |
| Entrada de funcionário | Criar usuário, colocar no grupo GG-, entregar equipamento | RH + TI | Por evento | Checklist de admissão |
| Saída de funcionário | Desativar conta no mesmo dia, recolher equipamento, revisar acessos | RH + TI | Por evento | Checklist de desligamento |
| Senhas | Mínimo 12 caracteres, bloqueio após tentativas | TI (GPO) | Contínua | Relatório da política |
