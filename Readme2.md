Incidente: Disco raíz / cheio

Data: 16/01/2026

Sintoma: 
 . Lentidão Geral no sistema
 . Serviços a falharem ou pararem de forma recorrente
Impacto:
 . Impossibilidade de escrita de dados pelas aplicações em produção
 . Interrupção parcial ou total de serviços críticos
Causa raiz:
 . A partição raiz (/) atingiu 100% de utilização, impedindo o sistema e os serviços de criarem ficheiros temporários e logs.
Ação tomada:
 . Verificação da utilização do disco
 . Identificação dos diretórios com maior consumo de espaço
 . Remoção de ficheiros desnecessários (logs antigos, ficheiros temporários)
 . Aplicação de políticas de limpeza quando necessário
Validação:
 . Confirmação de espaço livre disponível na partição raiz
 . Verificação do funcionamento normal dos serviços afetados
Lição aprendida:
 . Monitorar regularmente a utilização do disco e implementar políticas de retenção e limpeza evita indisponibilidade de serviços e falhas inesperadas.