# Sideglow — requisitos do MVP

* **Autor:** Ericles Ribeiro
* **Status:** Aprovado
* **Data:** 2026-12-27
* **Referências:** [`brief.md`](brief.md), [`../design.md`](../design.md)

## Problema e usuários

**Usuário principal:** desenvolvedor individual que usa Azure DevOps Services em vários projetos.

Hoje, para descobrir o que está atribuído a ele, qual o estado e a prioridade de cada item e abrir os detalhes, precisa alternar entre abas do navegador e procurar itens em projetos diferentes. Isso interrompe o fluxo de trabalho e dificulta manter uma visão rápida do que exige atenção.

O Sideglow deve oferecer um app desktop para Windows, somente leitura, que reúne Tasks e Bugs atribuídos à identidade do PAT, agrupados por projeto, com filtros e detalhes sem sair do app.

## Histórias de usuário

### REQ-1: Configurar organização e PAT

Como desenvolvedor no primeiro uso, quero configurar a organização e um PAT somente leitura, para começar a consultar meus itens com segurança.

Pronto quando:

* O primeiro uso exibe uma tela de conexão sem dados fictícios de work items; a ação principal é **Configurar conexão**.
* A organização aceita o identificador sem URL completa e o PAT é exibido apenas mascarado.
* O PAT fica no Cofre de Credenciais do Windows e nunca é exibido em texto claro, gravado em logs ou documentação.
* A validação mostra um único estado por vez: **Conectado**, **Expirado**, **Inválido** ou **Não conectado**, com uma mensagem que explica o resultado.
* Em token expirado ou inválido, o usuário entende o problema e pode corrigir e reenviar sem perder os outros campos; nenhum work item é mostrado como se a conexão estivesse válida.

### REQ-2: Ver a lista padrão de itens atribuídos

Como desenvolvedor, quero ver meus Tasks e Bugs ativos agrupados por projeto para saber o que está atribuído a mim sem abrir o navegador.

Pronto quando:

* A lista contém apenas Tasks e Bugs atribuídos à identidade do PAT na organização configurada.
* Os grupos aparecem em ordem alfabética de projeto, expandidos, com o nome do projeto e a contagem de itens.
* O filtro inicial de estados representa os itens ativos — estados cuja categoria não é `Completed` nem `Removed`.
* O subtítulo e as contagens de projeto, tipo, estado e sprint correspondem aos itens visíveis no escopo atual.
* Enquanto os dados são consultados, a tela mostra carregamento sem apresentar dados de exemplo como atuais; se a consulta falhar, aplica-se o REQ-9.

### REQ-3: Selecionar projeto e sprint

Como desenvolvedor, quero filtrar um projeto e escolher uma sprint desse projeto para focar na iteração atual.

Pronto quando:

* **Todos os projetos** é a seleção inicial; nesse caso, a seção SPRINT não aparece.
* Ao selecionar um projeto, a sidebar mostra a seção **SPRINT** com as iterações do projeto; a sprint atual é a seleção padrão.
* O seletor oferece a sprint atual, as demais sprints do projeto e **Todas as sprints**.
* Trocar de projeto redefine a sprint para a sprint atual do novo projeto; a escolha fica salva localmente por projeto.
* Lista, subtítulo, chip de resumo e contagens de tipo/estado refletem o projeto e a sprint selecionados; as contagens da lista de projetos continuam sendo o total de cada projeto.
* Um projeto sem iterações mostra o seletor desabilitado com **Sem sprints** e a lista continua filtrando apenas pelos demais critérios.
* Uma sprint sem itens mostra **Nenhum item nesta sprint**, com ações para ver todas as sprints ou limpar filtros, sem sugerir falha de conexão.

### REQ-4: Filtrar por tipo e estado

Como desenvolvedor, quero filtrar por tipo e estado para reduzir a lista ao trabalho que importa agora.

Pronto quando:

* Os filtros de tipo permitem Tasks e Bugs de forma independente; os filtros de estado usam os nomes retornados pelo Azure DevOps.
* O padrão de estado mantém marcados os estados ativos e deixa de fora os estados `Completed` e `Removed`; estados customizados usam a `stateCategory` retornada pelo Azure.
* Alterar tipo ou estado atualiza a lista e as contagens do escopo atual.
* Quando nenhum item corresponde aos filtros, a tela mostra um vazio contextual com ação para limpar filtros ou voltar aos ativos, distinto de erro de rede ou autenticação.
* Os badges de estado usam o rótulo original do Azure e a cor padronizada pela `stateCategory`; quando a categoria não é conhecida, usa-se tom neutro.

### REQ-5: Buscar por título ou ID

Como desenvolvedor, quero buscar por título ou ID para encontrar rapidamente um item específico.

Pronto quando:

* A busca considera título e ID dentro dos filtros ativos de projeto, sprint, tipo e estado, sem alterar esses filtros.
* Limpar a busca restaura a lista anterior.
* Sem resultados, a tela mostra **Nenhum item encontrado**, exibe o termo pesquisado e oferece **Limpar busca**.
* O estado de busca sem resultados é diferente do vazio de filtros e de falha de conexão.

### REQ-6: Ler e ordenar a lista

Como desenvolvedor, quero varrer a lista por prioridade e atualização para identificar os itens mais importantes primeiro.

Pronto quando:

* As colunas mostram ID, título, tipo, estado, prioridade e atualizado.
* Dentro de cada grupo de projeto, os itens são ordenados por prioridade e depois por atualização, com itens sem prioridade por último.
* Tarefa e Bug são distinguidos por texto e cor, não apenas por cor; o estado é exibido em badge com o rótulo do Azure.
* Prioridade alta usa o tom de prioridade reservado; prioridade ausente mostra `—`.
* Títulos longos quebram em mais linhas quando necessário e o badge de estado preserva o rótulo, quebrando em até duas linhas se não couber.
* A linha selecionada usa fundo de seleção neutro e marcador navy, sem se confundir com badges de estado.

### REQ-7: Ver detalhes do item

Como desenvolvedor, quero consultar os detalhes do item selecionado sem perder a lista de vista para decidir meu próximo passo.

Pronto quando:

* Selecionar um item mantém os detalhes visíveis no painel direito com título, tipo, estado, projeto, prioridade, atualizado, descrição, tags, caminho de área e iteração.
* O painel de detalhes permanece visível durante a navegação; não há ação de fechar o painel.
* Valores ausentes são explícitos com `—` ou **Sem prioridade / Sem tags / Sem descrição**, sem inventar dados.
* **Abrir no Azure DevOps** abre o item no navegador; voltar ao app mantém o contexto da lista e do item selecionado.
* Caminhos de área e iterações longos quebram em linhas sem cortar o conteúdo.

### REQ-8: Atualizar os itens

Como desenvolvedor, quero atualizar os dados ao abrir e manualmente para trabalhar com o estado atual do Azure DevOps.

Pronto quando:

* O app atualiza ao abrir e oferece o botão **Atualizar**; o cabeçalho mostra o horário da última sincronização.
* Durante uma atualização manual, os itens já exibidos continuam visíveis com indicação de **Atualizando…** e o horário da última sincronização; a lista não é apagada.
* Ao concluir com sucesso, lista, contagens, título e horário de sincronização são atualizados.
* Se a atualização falhar, os itens já exibidos permanecem visíveis e um aviso indica que são da última sincronização, com ação para tentar novamente.
* Nenhum work item é salvo localmente entre execuções.

### REQ-9: Entender erros e estados de conexão

Como desenvolvedor, quero ver erros claros para saber se devo tentar novamente ou corrigir minha conexão.

Pronto quando:

* Erro de rede ou indisponibilidade do Azure mostra que os itens não puderam ser carregados, explica o problema e oferece **Tentar novamente**, sem sugerir cache local.
* Sessão expirada mostra **Sua sessão do Azure expirou** e oferece **Renovar token**.
* Token inválido mostra **Não foi possível autenticar** e oferece **Revisar PAT** e **Tentar novamente**.
* Resultado parcial mostra os projetos carregados com seus itens e indica qual projeto falhou; oferece nova tentativa apenas para o projeto que falhou.
* Carregando, erro, vazio, resultado parcial e atualização em andamento são visualmente distintos; nenhum dado de exemplo é apresentado como resultado atual.

### REQ-10: Estados vazios

Como desenvolvedor, quero distinguir ausência de itens de falha para não interpretar um filtro vazio como erro.

Pronto quando:

* Não há itens ativos, sprint sem itens, busca sem resultados, filtro sem resultados e projeto sem sprints têm textos e ações próprios.
* Os estados vazios mostram contagens coerentes com zero itens.
* Nenhum estado vazio usa mensagem de erro de rede ou de autenticação.

### REQ-11: Janela, layout e acessibilidade

Como desenvolvedor, quero usar o app em uma janela compacta e com teclado para consultar itens em qualquer configuração de trabalho.

Pronto quando:

* O layout tem navegação à esquerda, lista no centro e detalhes persistentes à direita.
* A sidebar pode ser recolhida para um rail estreito com avatar da organização e botão para expandir; a lista ocupa o espaço liberado.
* Em janela compacta de **1180×760**, a lista, o rail, os filtros e os detalhes continuam acessíveis e legíveis, com títulos longos quebrando em linhas.
* Nomes longos de projetos na sidebar são truncados com elipse e contagem preservada; o nome completo fica disponível em tooltip.
* Controles são alcançáveis por teclado e exibem foco visível; nenhum estado depende apenas de cor.
* O visual segue a paleta semântica, a tipografia e os componentes descritos em [`../design.md`](../design.md).

### REQ-12: Privacidade e garantia de leitura somente

Como desenvolvedor, quero ter certeza de que o app não altera meus itens nem guarda dados desnecessários.

Pronto quando:

* O app não cria, edita nem exclui work items em nenhuma situação.
* O PAT é usado apenas para leitura e permanece no cofre de credenciais do Windows.
* Preferências e filtros podem ser salvos localmente, mas work items não são persistidos.
* Logs, documentação e exemplos não contêm PAT, credenciais ou dados reais do Azure DevOps.

## Regras de negócio

* O escopo é uma única organização do Azure DevOps Services; os itens são os atribuídos à identidade do PAT.
* O produto é somente leitura; ações de escrita não existem na interface.
* Itens ativos são os que pertencem a categorias de estado diferentes de `Completed` e `Removed`; o nome exibido do estado é sempre o original do Azure.
* A cor do estado segue a `stateCategory`: `Proposed` (neutro), `InProgress` (azul), `Resolved` (âmbar), `Completed` (verde) e `Removed` (neutro); categoria desconhecida usa tom neutro. No processo do usuário, `PR Approval` pertence a `Resolved` (âmbar) e `Cancelled` pertence a `Removed` (neutro).
* A sprint é uma dimensão do projeto selecionado; com **Todos os projetos** não há filtro de sprint. A sprint atual é a iteração do projeto cujo período inclui a data atual, sem depender de time; o fuso horário é definido no HLD.
* Os filtros são combinados por interseção: projeto, sprint do projeto, tipos marcados, estados marcados e busca.
* Contagens de tipo e estado refletem o projeto e a sprint selecionados; as contagens da lista de projetos são o total de cada projeto.
* A ordenação dentro de cada projeto é por prioridade e depois por atualização, com itens sem prioridade por último.
* Todo estado de tela deve deixar claro se os dados são atuais, de uma última sincronização ou ausentes por causa de erro.

## Restrições

* App desktop para Windows.
* Integração apenas com Azure DevOps Services, uma organização por instalação; Azure DevOps Server e múltiplas organizações ficam fora.
* PAT somente leitura, armazenado no Cofre de Credenciais do Windows e nunca exibido em texto claro.
* Nenhum work item persistido localmente; o app não é um cache offline.
* Atualização ao abrir e manual, sem promessa de sincronização em tempo real ou em segundo plano.
* Interface em português, preservando os nomes de estados e valores retornados pelo Azure DevOps.
* Acessibilidade: foco visível, navegação por teclado, contraste adequado e nenhum estado comunicado apenas por cor.
* Metas numéricas de desempenho ainda não definidas; ver “Decisões tomadas e pendências”.

## Premissas

* O PAT pertence ao próprio usuário e sua identidade determina os itens atribuídos.
* As APIs de leitura do Azure DevOps expõem projetos, iterações e a categoria de estado necessários; escopos e endpoints serão validados no spike do HLD.
* O primeiro uso e os dados de demonstração são fictícios; nenhum item real será usado em exemplos ou documentação.

## Fora de escopo

* Releases e acompanhamento de entregas.
* Azure DevOps Server/on-premises.
* Múltiplas organizações.
* Criar, editar, comentar ou excluir work items.
* Notificações e sincronização em segundo plano.
* IA ou interface conversacional.
* Cache persistente de work items.
* Mapeamentos personalizados de estados ou prioridades por projeto.
* Comentários somente leitura: adiados para depois da V1.

## Medidas de sucesso

Metas iniciais são hipóteses, não resultados observados:

* Após a configuração, localizar um item atribuído leva menos de **30 segundos**, incluindo busca ou filtro.
* Em uma semana de uso pessoal, a maioria das consultas rotineiras de Tasks é concluída sem abrir o Azure DevOps no navegador.
* Configurar a organização e validar o PAT leva menos de **5 minutos**.
* Se a configuração, expiração ou confiança no token impedir o uso recorrente, o fluxo de autenticação precisa ser reavaliado.

## Decisões tomadas e pendências

* **Escopos e APIs do PAT:** decidido validar em um spike técnico no HLD os escopos mínimos para projetos, identidade, work items, iterações e metadados de processo, preferindo o menor conjunto somente leitura. Pendência no HLD; afeta REQ-1, REQ-2, REQ-3 e REQ-7.
* **Categorias de estado:** confirmado no processo que `PR Approval` pertence a `Resolved` (âmbar) e `Cancelled` pertence a `Removed` (neutro). A implementação lê `stateCategory` dos metadados do processo e nunca infere pelo nome.
* **Sprint atual por projeto:** decidido usar as iterações do projeto por data, sem depender de time; o fuso horário e a API de iterações são definidos no HLD. Afeta REQ-3.
* **Comentários somente leitura:** decidido adiar para depois da V1. Não fazem parte do escopo dos REQs atuais.
* **Metas de desempenho:** decidido medir o tempo de abertura e atualização com dados reais e definir alvos numéricos antes da aprovação da V1. Pendência para o HLD/protótipo; afeta critérios de aceite de desempenho do REQ-8.
