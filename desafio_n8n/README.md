# Resumo diário de tarefas com n8n

Atividade do curso de IA e Dados do Geração Caldeira.

## Por que fiz

Eu conferia tarefas no Moodle, na plataforma do curso e nas minhas listas. Usava o planejamento semanal do Notion, mas era difícil manter os checkboxes em dia e lembrar de olhar a lista.

## Como funciona

Cadastro título, data e categoria pelo formulário ou direto na base Tarefas do Notion. O formulário salva a tarefa como pendente. Ainda registro à mão as tarefas que chegam pelas plataformas.

Todo dia às 7h (`America/Sao_Paulo`), o n8n lê a base. O JavaScript junta as pendências de hoje e as atrasadas em um e-mail para o meu Gmail. Tarefas concluídas, futuras ou sem data ficam de fora. Se a lista estiver vazia, o fluxo encerra sem enviar.

## Como configurar

1. Importe [workflow.json](workflow.json) no n8n. A cópia vem inativa.
2. No Notion, crie a base Tarefas com Tarefa (título), Data (sem horário), Categoria (seleção) e Concluída (checkbox). Use as categorias IFsul, Geração Caldeira, Residência Fullstack, Grupo +Unidos e Pessoal.
3. Dê à integração interna do Notion acesso de leitura e inserção à base. Configure a credencial no n8n e selecione Tarefas nos dois nós do Notion.
4. Configure Basic Auth no formulário e Gmail OAuth2 API no nó de envio. Preencha To com seu e-mail e salve as credenciais. Em modo externo de teste, o Gmail pode precisar ser reconectado após sete dias.
5. Confira o fuso e o horário. Teste com seus registros e seu próprio e-mail. Após publicar, abra a Production URL e confira o histórico em Executions.

## Testes

| Entrada | Esperado | Observado | Status |
|---|---|---|---|
| Formulário de teste | Criar tarefa pendente | Conferi no Notion a tarefa Jogar valorant, de 29/11/2026, na categoria Pessoal | Passou |
| Uma pendência, execução manual | Enviar um resumo | O Code gerou um item e recebi o e-mail | Passou |
| Uma tarefa concluída e duas sem data, execução manual | Encerrar sem enviar | O Notion retornou três itens, o Code rodou e o Gmail não executou | Passou |
| Formulário pela Production URL | Cadastrar em produção | Confirmei o funcionamento | Passou |
| Disparo automático às 7h com pendência | Registrar a execução e enviar o resumo | Falta conferir o histórico e o Gmail | Pendente |

A captura do fluxo será entregue à parte.
