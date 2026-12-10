# Organiza · Jonathan

Mini CRM pessoal de uma página para organizar as demandas do dia a dia.

**Abas**
- **Visão geral** — tarefas concluídas, produtividade dos últimos 10 dias, status, histórico de atividades e foco por categoria.
- **Controle financeiro** — entradas e saídas por mês, gastos por categoria e orçamento mensal.
- **Kanban** — colunas A fazer / Em andamento / Revisão / Concluído, com arrastar e soltar, prioridade, categoria, prazo e checklist.
- **Configurações** — nome, cor do tema, orçamento, categorias, backup (exportar/importar JSON) e reset.

**Como usar:** abra o `index.html` no navegador. Os dados ficam salvos no próprio navegador (localStorage).
Atalho: tecla `N` cria uma nova tarefa; duplo clique num card edita.

## Dados na nuvem (GitHub)
Em **Configurações → Sincronização na nuvem**, conecte um token do GitHub e um **repositório privado** (ex.: `organiza-dados`).
O app salva tudo em `organiza-dados.json` nesse repositório, automaticamente, a cada alteração. Abra em outro computador ou no celular, conecte o mesmo repositório e os dados aparecem lá.

- Use um repositório **privado**: este repositório do app é público.
- Token recomendado: *Fine-grained*, só com acesso ao repositório de dados, permissão **Contents: Read and write**.
- O token fica só no navegador (não vai para a nuvem nem para o backup).
- Se dois aparelhos editarem ao mesmo tempo, as alterações são mescladas item a item.
