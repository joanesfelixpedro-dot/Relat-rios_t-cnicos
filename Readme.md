PLAYBOOK DE INCIDENTE (TEMPLATE)

Incidente: Tentativas de Brute Force via SSH
Data: 15/01/2026
Sintoma: 
 . Múltiplas tentativas de autenticação SSH falhadas identificadas nos logs do sistema.
Impacto: 
 . Não houve comprometimento de contas ou indisponibilidade de serviços.
Causa raiz: 
 . Tentativas automatizadas de força bruta provenientes de IPs externos explorando acesso SSH exposto à internet.
Ação tomada: 
 . Análise dos logs SSH para confirmação do ataque
 . Configuração de regras de firewall utilizando UFW
 . Implementação do Fail2Ban para bloqueio automático de IPs com múltiplas tentativas falhadas
Validação:
 . Verificação do status do Fail2Ban (fail2ban-client status sshd)
 . Confirmação de bloqueio de IPs maliciosos
 . Monitoramento contínuo dos logs sem novas tentativas persistentes
Lição aprendida:
 . Monitorar logs regularmente e aplicar camadas de segurança preventiva (firewall + Fail2Ban) reduz significativamente o risco de acesso não autorizado.