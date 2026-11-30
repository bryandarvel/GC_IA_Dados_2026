# Resumo diário de tarefas com n8n

Atividade de automação do curso de IA e Dados do Geração Caldeira.

## O problema

Todos os dias eu conferia o que precisava fazer para o IFsul, o Geração Caldeira, a Residência Fullstack, o Grupo +Unidos e meus compromissos pessoais. As demandas chegavam por fontes diferentes, como o Moodle e a plataforma do curso, ou eram organizadas por mim. Eu usava checkboxes no planejamento semanal do Notion, mas tinha dificuldade para manter a lista atualizada e lembrar de conferi-la.

Agora posso registrar uma tarefa com título, data e categoria num formulário curto ou diretamente na base **Tarefas** do Notion. O resumo chega ao Gmail, que já faz parte da minha rotina. A inclusão de tarefas vindas das plataformas continua manual.

## Como funciona

- **Cadastro.** O envio do formulário aciona o nó Notion, que cria uma linha na base. A tarefa nasce com **Concluída** desmarcado.
- **Resumo.** Às **7h de cada dia**, no fuso `America/Sao_Paulo`, o agendamento consulta a mesma base. O nó JavaScript mantém as tarefas pendentes com data igual ou anterior ao dia do disparo e monta um único e-mail. Tarefas concluídas, futuras ou sem data ficam fora. Se não houver pendências para o resumo, o Gmail não executa.

## Como configurar

1. Importe [workflow.json](workflow.json) no n8n. A cópia está inativa e precisa das credenciais e dos destinos da sua conta.
2. Crie no Notion uma base **Tarefas** com as propriedades **Tarefa** (título), **Data** (data sem horário), **Categoria** (seleção) e **Concluída** (checkbox). Use as opções **IFSul**, **Geração Caldeira**, **Residência Fullstack**, **Grupo +Unidos** e **Pessoal** em Categoria.
3. Crie uma integração interna do Notion com permissão de leitura e inserção e conceda acesso à base. No n8n, configure a credencial da integração e selecione a mesma base nos dois nós do Notion.
4. Configure uma credencial **Basic Auth** no gatilho do formulário. No nó Gmail, configure a credencial **Gmail OAuth2 API** e preencha **To** com seu endereço. Se o app OAuth estiver em modo externo de teste, pode ser necessário reconectar o Gmail após sete dias. Salve as credenciais no n8n.
5. Confira o fuso do workflow e a regra diária das 7h. Teste com registros seus e envie o e-mail de teste somente para sua própria conta. Depois de publicar, use a **Production URL** do formulário e confira o histórico em **Executions**.

## Testes e evidências

| Entrada | Resultado esperado | Resultado observado | Status |
|---|---|---|---|
| Formulário de teste com tarefa, data e categoria | Criar uma linha pendente no Notion | Linha **Jogar valorant**, de 29/11/2026, categoria **Pessoal**, conferida no Notion | Passou |
| Execução manual com uma tarefa pendente elegível | Gerar um resumo e enviá-lo ao meu Gmail | O nó Code gerou um item e o e-mail foi recebido | Passou |
| Execução manual com a tarefa marcada como concluída e dois registros sem data | Encerrar sem chamar o Gmail | O Notion retornou três registros, o Code executou e o Gmail ficou sem executar | Passou |
| Envio pela **Production URL** após publicação | Disparar o fluxo de cadastro real | Funcionamento confirmado pelo autor. Título e dados da execução não foram registrados aqui | Confirmado pelo autor |
| Disparo automático às 7h com pelo menos uma tarefa pendente elegível | Registrar a execução automática e entregar o resumo no Gmail | Aguardando confirmação no histórico do n8n e na caixa de entrada | Pendente |

A captura do canvas completo será entregue separadamente.
