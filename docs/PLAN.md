# Plano: skill `user-manual-kit`

Skill separada da `make-user-manual` (família Anytask). Não altera os repositórios da família, o `core.sh` nem as skills globais do ambiente.

## Decisões confirmadas (2026-12-16)

| # | Decisão |
| --- | --- |
| 1 | Nome: `user-manual-kit`. Comandos: `/setup-user-manual` e `/run-user-manual-batch`. |
| 2 | **Não** é instalada no ambiente do usuário (diretórios de skills globais do agente, como `~/.agents` e `~/.claude`), para não conflitar com a `make-user-manual`. Vive só neste repositório (`user-manual-kit`), clonado em qualquer pasta. O uso em um projeto-alvo é explícito (apontando para este repositório), não por instalação global. |
| 3 | Idiomas livres e configuráveis por projeto. |
| 4 | Formato de saída padrão: o mesmo da família Anytask (**Docsify**). Markdown simples e MkDocs ficam como adaptadores opcionais. |
| 5 | Nada é executado antes de este plano estar salvo (feito). Sem commit e sem push, salvo pedido. |

## 1. O que o nexus ensina

Base: `nexus/docs/plans/user-manual/PLAN.md` (726 linhas) e `DEFECTS.md` (297 linhas).

**Manter:**
- `PLAN.md` com tabela de Estado, Fases e Histórico como contexto entre sessões.
- `DEFECTS.md` numerado (D-NN, situação, como reproduzir, evidência, páginas afetadas), separando defeito de dúvida.
- Seeds sintéticos com roteiro de reprodução.

**Corrigir:**
- `PLAN.md` virou arquivo único gigante (histórico, receitas de seed e decisões misturados).
- Decisões, pontos abertos e pendências externas espalhados.
- Sem prompt de passagem; o "Como retomar" é prosa livre.
- A descoberta automática falhou (`discover.mjs` achou 0 telas) e o YAML foi mantido à mão.

## 2. Forma da skill

- **Local:** este repositório. Estrutura prevista do repositório:

```
user-manual-kit/
├── README.md                 # como usar em um projeto-alvo sem instalar globalmente
├── docs/PLAN.md              # este plano
├── skills/user-manual-kit/
│   ├── SKILL.md              # comandos e regras
│   ├── references/           # schema do config, modelos, adaptadores de saída
│   ├── templates/            # modelos dos arquivos gerados no projeto-alvo
│   └── scripts/              # doctor, scan, capture, defects (Node)
└── evals/                    # casos de disparo e testes dos scripts
```

- **Dois comandos:** `/setup-user-manual` (analisa, pergunta, gera estrutura e plano) e `/run-user-manual-batch [id]` (executa um lote e entrega o prompt de passagem).
- **Redação:** referencia as regras de `user-manual-writing` por caminho, sem duplicar (ver Riscos sobre a dependência).
- **Scripts:** um único runtime (Node, para reaproveitar Playwright), com `doctor`, `scan`, `capture`, `defects`.

## 3. Estrutura gerada no projeto-alvo

Diretório padrão `docs/plans/user-manual/` (configurável):

```
docs/plans/user-manual/
├── manual.config.yaml     # stack, como rodar, login, idiomas, formato de saída, telas
├── CONTEXT.md             # produto, perfis, glossário, regras de domínio, o que NÃO documentar
├── PLAN.md                # só Estado (tabela) + lista de lotes + decisões. Curto
├── SEED.md                # dados de demonstração e roteiro de reprodução (um bloco por cenário)
├── DEFECTS.md             # defeitos, inconsistências e dúvidas
├── batches/NN-<nome>.md   # escopo, telas, pré-requisitos, critérios de pronto, checklist
├── handoff/NN-to-MM.md    # prompt gerado ao fim do lote NN
├── log/NN.md              # histórico do lote: feito, evidências, comandos
└── evidence/              # capturas de defeitos e saídas de validação
```

O histórico sai do `PLAN.md` e vai para `log/NN.md`: cada sessão lê só `PLAN.md`, `CONTEXT.md` e o seu lote.

## 4. `/setup-user-manual`

1. **Análise (sem perguntar):** detectar stack, framework, gerenciador de pacotes e como o app sobe; listar rotas e telas por heurística por framework, com fallback de varrer a navegação do app em execução; detectar i18n, autenticação, papéis, seeds, manual existente e seu formato. Resultado em `evidence/analysis.md`.
2. **Perguntas (só o que a análise não resolveu)**, via AskUserQuestion, até 4 por rodada, recomendada primeiro: público e perfis, idiomas, formato/destino da saída, como subir o app, credenciais de demonstração (só o nome da variável de ambiente), fora de escopo, política de dados reais.
3. **Geração:** `manual.config.yaml`, `CONTEXT.md`, lotes por afinidade (casca e navegação, fluxos de operação, administração, visão geral e revisão), `PLAN.md`, `batches/*.md`, `DEFECTS.md` vazio com cabeçalho e regras.
4. **Fecha com `doctor`:** valida config, app respondendo, login e captura de uma tela de teste. Não sobe o app nem faz commit.
5. **Saída:** resumo curto e o prompt da primeira sessão (`handoff/00-to-01.md`).

## 5. `/run-user-manual-batch`

1. Ler `PLAN.md`, `CONTEXT.md`, o lote e o último handoff. Recusar se o handoff anterior não existir ou o lote anterior não estiver concluído.
2. Preflight: `doctor`, seed do lote, conferência de que não há dado real nas telas.
3. Para cada tela: levantar o comportamento no código/testes; usar a aplicação e capturar (login por seletor, abas, folds, ações e mock de rede no YAML; troca de idioma configurável: `none`, `url-param`, `cookie`, `header`, `actions`); **registrar defeitos na hora**; redigir (sem evidência vira dúvida, não texto).
4. Fechar: atualizar Estado do `PLAN.md`, escrever `log/NN.md`, rodar "Antes de entregar", gerar o prompt de passagem.
5. Não commita, não publica, não corrige o produto.

## 6. Registro de defeitos

- **Tipos:** `bug`, `inconsistencia` (UI x código, entre telas, entre idiomas), `i18n`, `ux`, `lacuna-doc`.
- **Campos:** D-NN sem reuso, tela, tipo, gravidade (`bloqueia` / `atrapalha` / `cosmético`), o que acontece, esperado, passos, evidência (arquivo:linha e captura em `evidence/`), páginas afetadas, situação, commit em que foi visto.
- **Dúvidas:** seção própria, sem número D.
- **Resumo:** tabela do topo gerada pelo script `defects`, que valida numeração e links.
- **Regra:** registra e avisa; não corrige o produto na branch do manual. O relatório do lote lista os defeitos novos com gravidade.

## 7. Prompt de passagem

`handoff/NN-to-MM.md`, autocontido:

1. Missão em uma linha e caminho do repositório.
2. Leitura obrigatória, em ordem: `PLAN.md`, `CONTEXT.md`, `batches/MM-*.md`, defeitos abertos relacionados.
3. Estado exato: concluído, pendente, decisões mudadas.
4. Preparo do ambiente (seed, comandos) e o que não fazer.
5. Critérios de pronto.
6. O comando `/run-user-manual-batch MM` e a instrução de gerar o próximo handoff.

Também é exibido no chat, pronto para colar.

## 8. Generalidade e limites

- Alvo principal: aplicações web de qualquer stack; a stack só afeta análise e extração de fontes. A captura usa só o navegador.
- Saída padrão Docsify; adaptadores `markdown` e `mkdocs` opcionais.
- Fora da v1: desktop, CLI e mobile (ponto de extensão, sem implementação).

## 9. Etapas de construção

| # | Entrega | Verificação |
| --- | --- | --- |
| 1 | Esqueleto, `SKILL.md`, schema do `manual.config.yaml`, modelos dos arquivos gerados | Revisão dos modelos contra o nexus |
| 2 | `scan` e `doctor` | Rodar em 3 repositórios de stacks diferentes, um sem Django |
| 3 | `capture` genérico | Capturar uma tela de um app de teste não Django |
| 4 | Fluxo `/setup-user-manual` | Executar em cópia do nexus em diretório temporário e comparar com o `PLAN.md` real |
| 5 | `/run-user-manual-batch`, handoff e `defects` | Rodar um lote de ponta a ponta e dar o prompt a uma segunda sessão limpa |
| 6 | Evals de disparo e documentação | Casos que devem e não devem acionar a skill |

Ponto crítico: na etapa 5, uma segunda sessão sem contexto precisa continuar só com handoff e arquivos; se não conseguir, ajustar os modelos.

## 10. Riscos

- **Conflito de nome/disparo** com `user-manual-writing` e `make-user-manual`. Como a skill não é instalada globalmente, o conflito some por padrão; ela só é carregada quando o projeto-alvo a referencia. Resta definir como carregá-la em uma sessão (ver Pontos em aberto).
- **Dependência de `user-manual-writing`** fora do repositório: se o caminho não existir no ambiente de quem usa, a skill precisa de fallback. Avaliar copiar as regras para `references/` (e aceitar divergência) ou referenciar com checagem no `doctor`.
- **Dado real em capturas:** regra de zero dado real e pergunta explícita no setup.
- **Heurísticas de rota frágeis:** análise é ponto de partida; perguntas obrigatórias com baixa confiança; varredura pelo app em execução como plano B.

## 11. Pontos em aberto

1. **Como a skill é carregada sem instalar:** opções são `claude --plugin-dir`/diretório de skills do projeto-alvo apontando para este repositório, ou o usuário pedir ao agente para ler `skills/user-manual-kit/SKILL.md` diretamente. Definir na etapa 1 e documentar no `README.md`.
2. ~~Fonte das regras de redação~~ **Resolvido (2026-12-16):** as regras foram trazidas para `skills/user-manual-kit/references/` (`writing.md` e `visual-evidence.md`), revisadas e melhoradas. Os originais, da skill global `user-manual-writing` do autor, não foram alterados. A revisão e os pontos para decisão estão em [writing-review.md](writing-review.md). A skill não depende mais de arquivos fora deste repositório.

## Estado

| Etapa | Situação |
| --- | --- |
| Plano salvo | Concluído em 2026-12-16 |
| 1 a 6 | Não iniciadas |
