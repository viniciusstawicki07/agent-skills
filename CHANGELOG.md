# Changelog

Todas as mudanças relevantes deste repositório são registradas aqui.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Unreleased]

### Added

- `stawix-pipeline`: o agente passa a executar o git e o GitHub (branch, add, commit, push, issues, labels e PRs, com acompanhamento do CI), adicionando os arquivos um a um e conferindo o diff. Merge, tag, release, apagar branch remoto e fechar issue ou PR de outra pessoa só com pedido explícito; force push, reescrita de histórico, push em branch protegido e `--no-verify` nunca.
- `stawix-pipeline`: autoria só do responsável: nenhum `Co-Authored-By`, "Generated with", "Requested by", link de sessão ou nome de pessoa em commits, issues, PRs e comentários.
- `stawix-pipeline`: fluxo git por projeto, declarado no `AGENTS.md` (`Fluxo git:`). O padrão continua direto no `main`, para os repositórios privados; com `branches e PRs`, cada tarefa vai num branch e chega ao `main` por pull request, inclusive o fechamento de versão, e a tag só é criada depois do merge.
- `stawix-pipeline`: referência do card no formato devolvido pelo Skyle (`#24` ou `SK-24`), com a issue do GitHub junto quando houver.

### Changed

- `stawix-pipeline`: `skyle_done` recebe `testar`, com até 5 passos para a pessoa conferir a entrega na tela Revisar do Skyle.
- `stawix-pipeline`: texto neutro, sem nome pessoal ("o responsável" no lugar do nome), para uso em projetos open source.
- `stawix-pipeline`: ao iniciar um card, ler o retorno do `skyle_start` e usar `skyle_card`/`skyle_anexo` quando a descrição vier cortada, houver anexos ou campos do bug; nunca abrir a interface do Skyle para ler um card.
- `stawix-pipeline`: ao fechar uma versão, atualizar também o selo de versão do `README.md`, se existir.
- `stawix-pipeline`: formato da tag configurável por projeto (`Formato de tag:` no `AGENTS.md`, senão o padrão das tags existentes, senão `vX.Y.Z`); comandos de release usam `<tag>`.
- `stawix-pipeline`: tarefas que alteram mais de um repositório atualizam o CHANGELOG e geram comandos de commit para cada repositório.
- `stawix-pipeline`: checklist do card no Skyle — `passos` no `skyle_start` para tarefas com mais de duas etapas e `skyle_passo` ao concluir cada etapa.
- `stawix-pipeline`: atualizar o Skyle a cada card concluído (`skyle_done` antes do próximo), sem acumular para o fim da conversa.

### Added

- Skill `stawix-pipeline`: integração com o Skyle via MCP, CHANGELOG no formato Keep a Changelog, versionamento semântico e geração de comandos git sem executá-los.
- README do repositório e da skill, com instalação por projeto para Claude Code e Codex.
- Licença MIT.
