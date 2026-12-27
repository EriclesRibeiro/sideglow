# Fluxo de engenharia

Este fluxo mantém o trabalho rastreável e revisável, inclusive quando agentes de IA participam. Ele não presume uma linguagem, framework ou provedor de hospedagem.

## Princípio prioritário: DRY

Mantenha uma única fonte de verdade para cada regra, dado, requisito ou decisão. Antes de adicionar lógica, configuração ou documentação, procure o que já existe e reutilize-o quando fizer sentido. Ao alterar informação repetida, prefira consolidá-la e referenciar a fonte canônica. DRY não significa criar abstrações prematuras: evite duplicação sem sacrificar clareza, coesão ou simplicidade.

## Ciclo de trabalho

1. **Descobrir:** identificar o problema, o usuário, os limites do brief e as incertezas.
2. **Especificar:** registrar requisitos e critérios de aceite verificáveis antes de implementar. Atualizar o brief/PRD quando o escopo mudar.
3. **Projetar:** definir arquitetura e detalhes técnicos proporcionais ao risco. Registrar decisões duráveis como ADRs.
4. **Planejar:** dividir o trabalho em mudanças pequenas, com resultado e verificação esperados.
5. **Implementar:** fazer a menor mudança coerente, seguindo os padrões existentes e sem incluir segredos.
6. **Verificar:** executar testes, análise estática e/ou checagens disponíveis; revisar diff, documentação e critérios de aceite.
7. **Integrar:** revisar a mudança e integrá-la à branch principal pelo mecanismo disponível no repositório.

Para mudanças pequenas, as etapas podem ser combinadas; não pule a verificação nem esconda suposições.

### Artefatos de engenharia

- `docs/project/brief.md` é a fonte de verdade para problema, público, escopo e hipóteses atuais.
- Criar `docs/project/prd.md` quando requisitos detalhados e critérios de aceite forem necessários.
- Criar `docs/project/hld.md` para decisões de arquitetura de alto nível e `docs/project/lld.md` para contratos e detalhes de implementação, quando o estágio do projeto justificar.
- Manter a direção visual em `docs/design.md`.
- Guardar decisões técnicas duráveis em `docs/adr/NNNN-titulo-curto.md`. Incluir contexto, opções consideradas, decisão, status e consequências; nunca reutilizar números. Ao substituir uma decisão, marcar a ADR anterior como superseded e referenciar a nova.
- Não criar arquivos vazios. Evitar copiar o mesmo conteúdo entre documentos: referencie a fonte canônica.

## Uso de IA

- Forneça ao agente o contexto e os critérios de aceite relevantes, não apenas uma solução presumida.
- Peça um plano antes de tarefas amplas e valide decisões que afetem segurança, dados, arquitetura ou escopo.
- Trate código e conclusões gerados por IA como propostas: revise diffs e evidências de teste.
- Não forneça credenciais ou dados sensíveis nos prompts.
- Relate limitações de execução, testes indisponíveis e hipóteses que permaneceram abertas.

## Git e branches

- Branch principal: `main`.
- Use branches curtas para trabalho, com prefixos descritivos, por exemplo `feat/azure-work-items`, `fix/retry-error` e `docs/engineering-workflow`.
- Evite desenvolver diretamente em `main`; integre mudanças revisadas e verificadas.
- Não faça push, rebase de branches compartilhadas ou alteração do branch padrão do provedor sem solicitação e configuração adequada.
- A `main` é protegida por ruleset no GitHub: mudanças entram por PR, exigem uma aprovação e resolução das conversas; aprovações antigas são descartadas quando novos commits são enviados. O mantenedor do repositório tem exceção para merge de PRs próprios. Push direto, force-push e exclusão da branch são bloqueados.
- Não há checks de CI obrigatórios configurados ainda; adicione-os à proteção quando houver workflows estáveis no repositório.
- Formato de commit: Conventional Commits, `<type>[optional scope]: <description>`, por exemplo `feat(work-items): filtre itens por projeto`, `fix(auth): trate token expirado` ou `docs: esclareça fluxo de engenharia`.
- Tipos usuais: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci` e `chore`. Use `!` e um rodapé `BREAKING CHANGE:` para mudanças incompatíveis.
- Mantenha commits focados e não crie commits sem solicitação explícita.
