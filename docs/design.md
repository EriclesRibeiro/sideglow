# Direção de design — Sideglow

## Produto e público

Sideglow é um app desktop para Windows, usado por desenvolvedores que precisam consultar rapidamente Tasks e Bugs atribuídos a si no Azure DevOps Services, sem alternar para o navegador.

## Trabalho principal da tela

Encontrar um item atribuído, entender seu estado e prioridade e, se necessário, abrir os detalhes ou o item no Azure DevOps. A tela inicial agrupa os itens por projeto; Tasks e Bugs ativos aparecem por padrão.

## Princípios

- Clareza e confiança antes de decoração.
- Densidade suficiente para varrer vários itens, sem sacrificar leitura.
- Usar a linguagem e os valores do Azure DevOps para tipos, estados e prioridades; não inventar mapeamentos.
- Contagens, filtros e itens apresentados devem ser coerentes entre si.
- Distinguir Task de Bug sem depender apenas de cor.
- Manter leitura somente; não sugerir criação ou edição de work items.
- Indicar atualização e indisponibilidade sem esconder dados parciais ou erros.

## Status do design

- Design do MVP fechado para handoff: **10 pranchas** em **Conceitos de interface**, **2 pranchas** no **Design System**, 57 variáveis e 5 componentes.
- Direção visual aprovada para implementação; o arquivo é estático e ainda não possui protótipo clicável, pois o MCP do Paper não expõe criação de interações.
- A validação restante é de implementação e uso com dados reais, especialmente escopos e APIs do Azure e iterações por projeto; as categorias de `PR Approval` e `Cancelled` já foram confirmadas.

## Direção visual aprovada

- Ferramenta desktop calma, precisa e discreta, familiar no Windows sem imitar literalmente a interface do Azure DevOps.
- Superfícies claras; usar as cores do mark de Sideglow com função: navy `#0A2552` para hierarquia, ação, foco e marcador de seleção; ciano `#85C3D2` na marca e teal `#1C6B76` no tipo Tarefa; terracota `#9B4F32` reservado à prioridade alta; ameixa `#7A3F5F` no tipo Bug; verde `#2E7D5B` em conexão validada e estados concluídos; âmbar `#8A5A10` em conexão expirada e estados resolvidos; vermelho `#B42318` em token inválido. Seleção usa cinza-azulado neutro `#EEF1F3`, para não competir com o azul de InProgress.
- Tipografia Inter: títulos de página 26 px, título de painel/diálogo 24 px, seções e tabela 14 px, texto auxiliar e metadados 12–13 px. O wordmark mantém sua escala de marca; validar a disponibilidade e a renderização no Windows quando a tecnologia do app for definida.
- Espaçamento baseado em 4/8/12/16/24/32 px; divisórias leves, poucos contornos e sem sombras decorativas.
- Cantos arredondados fazem parte explícita da moldura do app e dos diálogos: 12 px na janela, 16 px no diálogo e 8 px nos campos e controles.
- Seleção, estado do work item, tipo, prioridade e saúde da conexão usam tratamentos semânticos distintos; todos os estados também terão rótulos textuais.
- Sem gradientes, glows, números decorativos ou badges sem significado.

## Direção escolhida

**Espaço de trabalho / split view** — navegação de projetos à esquerda, lista no centro e detalhes persistentes à direita. Mantém o contexto do projeto enquanto permite revisar um item sem sair da tela.

## Evolução do conceito

1. **Foco:** área principal ampla com grupos por projeto e detalhes sob demanda. Descartada.
2. **Split view:** selecionada e refinada no Paper; é a base do design aprovado.

A tela principal e os estados foram preparados para validar o fluxo de localizar, filtrar por projeto/sprint e abrir um item.

## Artefatos no Paper

Arquivo **Sideglow — conceitos de interface**. Os links abaixo são referências de design; quem pode visualizar ou editar depende das permissões de compartilhamento do arquivo no Paper.

- [Abrir os conceitos de interface](https://app.paper.design/file/01MAJ716WPYBMGQ7PPRBM1DEXH/Pa1)
- [Abrir o Design System](https://app.paper.design/file/01MAJ716WPYBMGQ7PPRBM1DEXH/Pa3)
- A página antiga **Design System** foi renomeada para **Conceitos de interface**; a página **Design System** agora separa fundamentos e componentes.
- **Sideglow — Espaço de trabalho:** card da organização, projetos, filtros de projeto, sprint, tipo e estado, configurações, lista agrupada e detalhes persistentes. O cabeçalho usa `assets/brand/sideglow-mark.svg`, sincronização, atualização e controles da janela.
- A lista diferencia Tarefas de Bugs por cor e texto, e exibe o estado em badge pela categoria do Azure. O filtro de estado usa os nomes do processo: To do, Backlog, In progress (6 itens), PR Approval, Cancelled e Done. O padrão **Ativos** mantém To do, Backlog, In progress e PR Approval marcados; Cancelled e Done ficam fora. A seleção usa fundo cinza-azulado claro e marcador navy; “Todos os projetos” está selecionado, por isso os três grupos aparecem. O cabeçalho de Projetos inclui um controle visual para recolher a sidebar.
- O painel de detalhes começa pelo estado e tipo, destaca o título e segue com projeto, prioridade, atualização, descrição, tags, área e iteração. Estado e tipo usam os mesmos badges da lista; o “×” de fechar foi removido porque o painel é persistente.
- A revisão tipográfica usa Inter: 12–13 px para metadados e texto auxiliar, 14 px para texto de tabela e seções, 24 px para título do item/painel e 26 px para títulos de página. Menu e detalhes usam neutros claros e o centro fica branco; os badges têm fundos próprios por tipo.
- O mockup usa seis itens fictícios (4 Tasks e 2 Bugs) distribuídos em três projetos; filtros e contagens são coerentes.
- **Sideglow — Estados essenciais:** exemplos de carregamento, erro com nova tentativa e ausência de itens ativos. O estado de erro não apresenta dados locais como atuais.
- **Sideglow — Configuração:** diálogo com organização, PAT mascarado, validação de acesso e estados de conexão. Conectado usa verde; expirado, âmbar; inválido, vermelho; não conectado, neutro. As variações são mutuamente exclusivas na interface real. O PAT de demonstração é fictício e permanece mascarado.
- **Design System:** 57 variáveis para cores semânticas, Inter (escala-base 12/14/24/26 px; `--font-size-meta` adiciona 13 px para tabela, filtros e metadados), pesos, alturas, espaçamento, foco e raios; componentes `Button`, `TextField`, `ConnectionStatus`, `WorkItemTypeBadge` e `WorkItemStateBadge`, com exemplos de uso e contraste revisado.
- **Sideglow — Primeiro uso:** onboarding real sem dados fictícios, com passos para informar a organização, criar um PAT somente leitura e validar; CTA “Configurar conexão”.
- **Sideglow — Sessão e consulta:** folha de estados reais com conexão expirada, token inválido, atualização mantendo os dados visíveis, resultado parcial (2 de 3 projetos), busca sem resultados e filtro sem resultados.
- **Sideglow — Navegação recolhida:** rail de 56 px com avatar da organização e botão de expandir; a lista aumenta de largura e mantém detalhes persistentes.
- **Sideglow — Janela compacta:** 1180×760 com navegação recolhida; a lista redistribui as colunas, títulos quebram em duas linhas e os detalhes continuam visíveis e operáveis.
- **Sideglow — Conteúdo extremo:** regras para projetos longos na sidebar (elipse + tooltip, contagem preservada), estados longos (até duas linhas, linha cresce) e dados ausentes (omissões explícitas).
- **Sideglow — Projeto e sprint:** projeto Aplicativo Móvel selecionado; a sidebar exibe a seção **SPRINT** com o seletor “Sprint 24 · 12–23 mai”, chip “Sprint: Sprint 24” no topo, lista restrita a 2 itens do projeto e contagens de tipo/estado coerentes com esse escopo.
- **Sideglow — Estados de sprint:** projeto sem iterações (seletor desabilitado com “Sem sprints” e lista sem filtro de sprint) e sprint sem itens (vazio contextual com “Ver todas as sprints” e “Limpar filtros”, sem sugerir erro de conexão).
- **Design System · Estados de interação:** prancha complementar na página Design System com `Button`, `TextField`, checkboxes, filtros e linhas de tabela em estados padrão, hover, foco, desabilitado e carregamento; foco com anel navy de 2 px e afastamento de 2 px.
- **Configuração:** o PAT não oferece mais “Mostrar”; o campo exibe apenas máscara e o rótulo estático “Protegido”. O status “Conectado” não repete a ação de validação: **Salvar configuração** é a única ação primária no rodapé.
- Os controles são representações visuais para revisão; não há fluxos ou interações clicáveis configurados no arquivo do Paper.

## Estados de work items no Azure DevOps

- A cor do estado segue a `stateCategory` retornada pelo Azure DevOps, não o nome do estado. Nomes variam por processo e tipo de work item; estados customizados herdam a cor da categoria à qual pertencem.
- Categorias: `Proposed` (neutro; ex.: To do, New, Approved), `InProgress` (azul; ex.: Active, Committed, In progress), `Resolved` (âmbar; ex.: Resolved, Ready for testing), `Completed` (verde; ex.: Done, Closed, Completed) e `Removed` (neutro; ex.: Removed). Categoria ausente ou desconhecida usa tom neutro.
- O rótulo exibido é sempre o nome original do estado no Azure DevOps, preservando a linguagem do processo. O badge `WorkItemStateBadge` recebe `stateCategory` e `label` separadamente.
- Os tokens `--color-work-item-state-*` e `--color-work-item-state-*-bg` ficam separados dos tokens de conexão, seleção e tipo. `Completed` reutiliza o verde de sucesso; `Proposed` e `Removed` usam neutros distintos.
- O padrão **Ativos** seleciona estados cuja `stateCategory` não é `Completed` nem `Removed`. No mockup, `Cancelled` e `Done` ficam fora; `PR Approval` fica ativo porque pertence a `Resolved`.
- **Confirmado no processo:** `PR Approval` pertence a `Resolved` (âmbar) e `Cancelled` pertence a `Removed` (neutro). A implementação deve ler `stateCategory` dos metadados do Azure, sem inferir pelo nome.
- **Design fechado para V1:** estados, filtros de projeto e sprint, paleta, configuração, janela compacta, conteúdo extremo e estados de interação estão especificados no Paper. A próxima validação é comportamental e com dados reais do Azure, não mais de layout.

## Sprint por projeto

- A sprint é uma dimensão do **projeto selecionado**, não um filtro global. Com **Todos os projetos** selecionado, a seção SPRINT não aparece.
- Ao selecionar um projeto, a sidebar mostra a seção **SPRINT** com as iterações daquele projeto. O padrão é a **sprint atual** — a iteração do projeto cujo período inclui a data atual, sem depender de time; o menu oferece “Sprint atual”, as demais sprints do projeto e “Todas as sprints”.
- Trocar de projeto redefine a sprint para a sprint atual do novo projeto. A escolha pode ser salva localmente por projeto.
- A lista, o subtítulo, o chip de resumo e as contagens de tipo/estado refletem o projeto + sprint selecionados; as contagens da lista de projetos continuam sendo o total de cada projeto.
- Projeto sem iterações mostra o seletor desabilitado com “Sem sprints”. Sprint sem itens usa o estado vazio contextual, sem sugerir falha de conexão.

## Conteúdo de demonstração

Usar dados fictícios explicitamente tratados como exemplo. Em cada tela, os totais do cabeçalho, filtros e grupos devem bater. Não apresentar a lista como completa se houver falha ou resultado parcial da API.

## Restrições do MVP

Windows; uma organização do Azure DevOps Services; itens atribuídos à identidade do PAT; leitura sem alterações; Tasks e Bugs; filtros por projeto, sprint do projeto selecionado, tipo e estado; busca por título/ID; ordenação por prioridade e depois atualização; detalhes com descrição, tags, caminho de área e iteração; atualização ao abrir e manual. Comentários ficam fora da V1 e serão reavaliados depois. Releases, edição, notificações e persistência dos work items estão fora do MVP.

## Estados essenciais para a direção escolhida

- **Carregando:** indicar que os itens atribuídos estão sendo consultados; não mostrar dados de exemplo como se fossem resultados atuais.
- **Erro de rede/Azure:** explicar que os itens não puderam ser carregados e oferecer nova tentativa; não sugerir que há cache local.
- **Sem itens ativos:** distinguir ausência de itens ativos de falha; permitir ampliar o filtro de estado.
- **Lista carregada:** filtros, contagens por tipo e projeto e itens visíveis devem representar o mesmo conjunto.
