# Instruções para agentes de código

## Antes de alterar o workspace

1. Leia este arquivo e os documentos relevantes em `docs/`.
2. Trate `docs/project/brief.md` como a fonte do escopo do MVP e `docs/design.md` como direção visual; sinalize conflitos em vez de resolvê-los silenciosamente.
3. Separe fatos, hipóteses e decisões. Não transforme hipóteses em requisitos confirmados.
4. Confira o estado do Git e preserve alterações existentes do usuário.

## Como trabalhar

- Entenda o problema e os critérios de aceite antes de propor uma implementação.
- Para trabalho com escopo não trivial, apresente um plano curto e divida-o em mudanças pequenas e verificáveis.
- **Priorize DRY (Do not Repeat Yourself):** siga o princípio e os limites de abstração definidos em `docs/workflow.md`; consulte as fontes existentes antes de duplicar lógica, regras ou documentação.
- Mantenha mudanças dentro do escopo solicitado; não faça refactors ou alterações de branch não autorizados.
- Atualize a documentação afetada junto com o comportamento implementado.
- Ao terminar, execute as verificações disponíveis e pertinentes. Informe claramente o que foi e o que não foi verificado.

## Commits e Git

- Siga Conventional Commits e as convenções de branch documentadas em `docs/workflow.md`.
- Não crie commits sem solicitação explícita do usuário.

## Segurança e dados

- Nunca grave PATs, credenciais, tokens ou dados reais do Azure DevOps no código, documentação, logs ou commits.
- O PAT deve ser tratado como segredo e o produto deve manter o modo de leitura previsto no brief.
- Use dados fictícios em exemplos, testes, screenshots e documentação.

## Decisões e documentação

- Registre decisões técnicas duráveis em ADRs sequenciais dentro de `docs/adr/`, seguindo as convenções de `docs/workflow.md`.
- Mantenha requisitos em linguagem verificável e marque explicitamente questões em aberto.
- Siga o fluxo e as convenções de branch descritos em `docs/workflow.md`.
