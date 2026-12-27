# PRODUCT BRIEF: Sideglow

> **Autor:** Ericles Ribeiro

## Resumo Executivo

Sideglow é um app desktop para Windows que ajuda desenvolvedores a consultar, sem alternar entre abas do navegador, os work items atribuídos a eles no Azure DevOps Services. O MVP reúne Tasks e Bugs ativos de uma organização em uma lista somente para leitura, organizada por projeto e acessível rapidamente. Comentários serão incluídos apenas se puderem ser carregados sob demanda sem ampliar significativamente as permissões ou a complexidade. O primeiro uso será validado pelo autor em seu projeto pessoal.

## Problema

Hoje, para localizar tarefas atribuídas e acompanhar o trabalho no Azure DevOps, o desenvolvedor precisa navegar pelo navegador, alternar entre abas e procurar itens em diferentes projetos. Isso interrompe o fluxo de trabalho e dificulta ter uma visão rápida do que requer atenção. Acompanhar Releases também é uma necessidade relatada, mas não fará parte do MVP.

## Solução

Um app desktop local consulta diretamente uma organização do Azure DevOps Services usando um PAT somente de leitura, mantido no cofre de credenciais do Windows. A identidade associada ao PAT determina quais itens são exibidos. A tela inicial agrupa Tasks e Bugs ativos por projeto; permite filtrar por projeto, sprint do projeto selecionado, tipo e estado, buscar por título ou ID e abrir detalhes sem sair do app. Comentários são opcionais e carregados apenas após uma ação explícita, se a validação técnica confirmar que são simples de suportar. Os dados dos work items não são persistidos localmente; indisponibilidade de rede ou do Azure deve resultar em erro claro e opção para tentar novamente.

## O Que Torna Isto Diferente

A proposta de valor é reduzir a troca de contexto ao oferecer acesso rápido a uma visão desktop focada nos itens atribuídos ao desenvolvedor. Não há evidência ainda de uma diferenciação sustentável frente às ferramentas e extensões existentes; a conveniência do fluxo e a utilidade da organização por projeto são hipóteses a validar.

## Quem Isto Serve

Desenvolvedor individual que usa Azure DevOps Services e precisa consultar Tasks e Bugs atribuídos em vários projetos sem manter o navegador como painel de trabalho. O primeiro caso de uso é o do próprio autor, em um projeto pessoal.

## Critérios de Sucesso

- **[SUPOSIÇÃO: meta inicial]** Após a configuração, localizar um item atribuído deve levar menos de 30 segundos, incluindo busca ou filtro.
- **[SUPOSIÇÃO: meta inicial]** Em uma semana de uso pessoal, a maioria das consultas rotineiras de Tasks deve ser concluída sem abrir o Azure DevOps no navegador; esse uso pessoal é validação inicial, não evidência de adequação ao mercado.
- **[SUPOSIÇÃO: meta inicial]** Configurar a organização e validar o PAT deve levar menos de cinco minutos; se a configuração, expiração ou confiança no token impedir o uso recorrente, o fluxo de autenticação precisa ser reavaliado.

## Escopo

**Dentro:** app desktop para Windows; Azure DevOps Services; uma organização e todos os projetos acessíveis pelo PAT; Tasks e Bugs atribuídos à identidade do PAT; leitura sem alterações; lista agrupada por projeto (ordem alfabética, grupos expandidos e contagem de itens); itens ativos por padrão; filtros por projeto, tipo e estado; filtro de sprint por projeto selecionado (sprint atual por padrão, com opção de todas as sprints); busca por título e ID; ordenação por prioridade e depois atualização (sem prioridade fica por último); detalhes com descrição, tags, caminho de área e iteração; link opcional para o item no Azure DevOps; atualização ao abrir e manual; preferências e filtros salvos localmente; erro claro e retry quando a rede ou o Azure estiver indisponível. Comentários somente leitura, carregados sob demanda, 20 mais recentes primeiro e opção de carregar mais, **condicionais à validação de que não exigem permissões adicionais ou complexidade significativa**.

**Fora:** Releases (avaliar para uma versão posterior, em área separada); Azure DevOps Server/on-premises; múltiplas organizações; edição de work items; IA ou interface conversacional; notificações; cache persistente dos work items. Esses limites mantêm o MVP focado em consulta pessoal de Tasks.

## Visão

**[SUPOSIÇÃO]** Se o fluxo de Tasks provar seu valor, o produto poderá evoluir para uma ferramenta desktop de contexto de trabalho do desenvolvedor, começando por uma área independente de Releases sem misturar esses conceitos numa única lista.

## Questões Abertas

- Confirmar os escopos mínimos de leitura do PAT e as APIs do Azure DevOps necessárias para itens e identidade; validar comentários e adiá-los se exigirem permissões adicionais ou complexidade significativa.
- Validar nos projetos usados pelo autor como categorias de estado, prioridades e iterações são fornecidas; mostrar valores do Azure DevOps e adiar mapeamentos personalizados por projeto.
- Confirmar via API as categorias de `PR Approval` e `Cancelled` e a regra de iteração atual por projeto antes de implementar o filtro de sprint.
- Validar as metas de sucesso com uso real; os limites numéricos acima são hipóteses iniciais, não resultados observados.
