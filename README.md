# Sideglow

Sideglow é um app desktop para Windows que ajuda desenvolvedores a consultar Tasks e Bugs atribuídos a si no Azure DevOps Services. O escopo e as hipóteses do MVP estão em [`docs/project/brief.md`](docs/project/brief.md).

## Status

O design visual e o PRD do MVP estão aprovados. As próximas etapas são o HLD e o LLD antes de definir a stack de implementação.

## Documentação

- [`docs/project/brief.md`](docs/project/brief.md): problema, público, escopo e hipóteses do MVP.
- [`docs/design.md`](docs/design.md): direção visual aprovada, artefatos no Paper e estados de interface.
- [`docs/project/prd.md`](docs/project/prd.md): requisitos e critérios de aceite do MVP aprovados.
- [`docs/workflow.md`](docs/workflow.md): fluxo de desenvolvimento, uso de IA e convenções de Git.
- `docs/project/hld.md` e `lld.md`: criar quando essas etapas forem necessárias; não manter documentos vazios.
- `docs/adr/`: decisões arquiteturais, conforme as convenções em `docs/workflow.md`.

## Design

O design do MVP está fechado para handoff no Paper:

- [Conceitos de interface](https://app.paper.design/file/01MAJ716WPYBMGQ7PPRBM1DEXH/Pa1)
- [Design System](https://app.paper.design/file/01MAJ716WPYBMGQ7PPRBM1DEXH/Pa3)

As decisões visuais, a paleta semântica, os estados e as regras de filtro por projeto e sprint estão em [`docs/design.md`](docs/design.md).

Os links do Paper são referências de design. O acesso é controlado pelo compartilhamento do arquivo no Paper; para consulta pública sem risco de edição, use preferencialmente um link de visualização ou um export somente leitura.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

## Desenvolvimento

O workspace ainda não define uma stack de implementação. Consulte o brief e os documentos de engenharia antes de escolher tecnologias ou começar a implementação. As instruções para agentes de código estão em [`AGENTS.md`](AGENTS.md).

## Branch principal

A branch principal é `main`. Trabalhe em branches curtas e integre mudanças em `main` após revisão. Consulte [`docs/workflow.md`](docs/workflow.md) para detalhes.
