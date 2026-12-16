# Revisão das regras de redação

Origem: `references/writing.md` (md5 `7bd232b2…`) e `references/visual-evidence.md` (md5 `90bbd42d…`) da skill global `user-manual-writing` do autor, lidos em 2026-12-16. Os originais **não foram alterados**. As versões novas ficam em `skills/user-manual-kit/references/`.

## Problemas encontrados no original

| # | Problema | Efeito no kit |
| --- | --- | --- |
| 1 | Acoplado à família Anytask: cita `make-user-manual`, `core.sh writing`, "edite aqui, nunca na cópia", `make-user-manual.local.md`, exemplos **APP / Administração** e `group_redirects`. | Sem sentido fora da família; confunde o agente. |
| 2 | Acoplado ao Docsify: "`README.md` de cada idioma no Docsify", "Começando → Visão geral", `> [!TIP]`. | O kit tem formato de saída configurável. |
| 3 | Idiomas fixos (pt-BR, en-US) no Tom. | O kit tem idiomas livres por projeto. |
| 4 | Uma só estrutura de página (9 seções) para todo tipo de tela. | Convida a texto de enchimento em consultas, cadastros e referências, e à repetição que a própria lista "Proibido" condena. |
| 5 | A evidência não cobre integrações externas, divergência entre tela e código nem defeitos do produto. | Sem regra para o que o kit mais encontra: o agente pode documentar um bug como regra. |
| 6 | Sem regra para consistência entre idiomas além de "glossário consistente". | Traduções literais criam rótulos que não existem na interface. |
| 7 | Sem regra de estilo para links, destaques, siglas, listas longas de passos, avisos, dados sensíveis em texto ou ações irreversíveis. | Lacunas que cada sessão resolve de um jeito. |
| 8 | A checklist final não verifica idiomas, tipo de página nem defeitos registrados. | Entrega pode passar sem o que o kit exige. |
| 9 | `visual-evidence.md` não trata estado da tela (spinner, hora variável), nomes de arquivo, dados sensíveis na imagem nem versão da captura. | Imagens instáveis e vazamento de dado. |
| 10 | O texto da página era o único registro de evidência. | Sem rastro auditável entre sessões. |

## O que mudou

- Removi referências à família Anytask e ao Docsify. A saída é a do `manual.config.yaml`.
- Idiomas livres; nova seção **Idiomas** (escrever de cada fonte, mesmas páginas, termo sem tradução).
- Nova seção **Tipos de página** (visão geral, tarefa, consulta, cadastro, administração, referência, integração) e a estrutura de 9 seções passou a valer só para a página de tarefa.
- Evidência: linha para integração externa; divergência vira `inconsistencia`; defeito não vira instrução; evidência registrada no **log do lote**, não na página; proibido escrever sobre o futuro.
- Vocabulário e estilo: texto de link, separador de menu, siglas, limite de passos, sem adjetivo promocional.
- **Proibido** ampliado: dado real, instrução de desenvolvedor em página de usuário, contornar regra ou explorar defeito.
- Checklist de entrega agora inclui tipo de página, paridade entre idiomas, glossário, defeitos e dados sensíveis.
- `visual-evidence.md`: estado da tela, nomes de arquivo, revisão de dados sensíveis, versão da captura e registro de divergência como defeito.

## O que ficou igual

Princípio central (ensinar para que serve, o que fazer e o que significa), a tabela de evidência e a regra de "sem evidência, não escreva", a visão geral obrigatória, a proibição de páginas gêmeas, de transcrever texto de exemplo de campo e de enumerar colunas sem a pergunta que respondem, e a regra de zero dado real.

## Pontos para a sua decisão

- O limite de **7 passos** (seção 4) é uma sugestão minha, não veio do original. Diga se prefere remover.
- A regra "sem adjetivo promocional / sem *basta* e *apenas*" também é nova.
- O `CONTEXT.md` agora precisa declarar: perfis, glossário, formatos de data/número, relação entre idioma da interface e da página, e se há páginas técnicas permitidas. Isso entra nos modelos da etapa 1.
