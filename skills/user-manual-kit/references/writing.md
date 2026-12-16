# Redação de manuais de usuário

Regras de redação da skill `user-manual-kit`. As particularidades de cada produto ficam no `CONTEXT.md` do projeto e prevalecem sobre este arquivo: nome oficial, glossário, regras de domínio, idiomas e proibições.

As regras valem para qualquer idioma e qualquer formato de saída. Onde um exemplo cita um idioma ou um gerador, ele é só exemplo.

Um manual ensina **para que serve a funcionalidade, o que a pessoa faz e o que a informação significa**. Ele não descreve a tela como um inventário de campos.

## 1. Para quem se escreve

Para quem usa o produto (operador, analista, administrador), não para quem mantém o código. O `CONTEXT.md` lista os perfis. Cada página diz para qual perfil é e deixa essa pessoa capaz de concluir uma tarefa e reconhecer o resultado.

## 2. Evidência antes do texto

| O que afirmar | Evidência exigida |
| --- | --- |
| Rótulos, caminho de menu, aparência, abas, estados visíveis | A tela: uso do produto ou captura verificada, em ambiente de demonstração |
| Regras, permissões, efeito de gravar ou confirmar, mensagens de erro, transições de status, limites | Código ou testes; se a tela existir, confira nela também |
| Comportamento que depende de integração externa (impressora, ERP, e-mail, pagamento) | Código mais um cenário simulado declarado; sem isso, só o que o código sustenta |

Regras:

- Sem evidência, não escreva: registre como **dúvida** no `DEFECTS.md` do projeto.
- Uma captura comprova só o que mostra. Um botão visível não comprova o que ele faz.
- Se tela e código divergem, a divergência é um registro (`inconsistencia`), não uma escolha silenciosa. Escreva o que os dois sustentam em comum.
- **Comportamento errado do produto não vira instrução.** Não documente um defeito como se fosse a regra. Registre o defeito. Na página, escreva só o que está confirmado como intencional, ou deixe o trecho de fora até a decisão.
- Ao mencionar uma regra ou um efeito, anote no log do lote onde está a evidência (arquivo e linha, teste ou captura). O texto da página não leva essas referências.
- Não escreva sobre o futuro ("em breve", "na próxima versão") nem sobre versões antigas, salvo se o `CONTEXT.md` pedir.

## 3. Vocabulário

| Escreva | Não escreva |
| --- | --- |
| nome oficial do produto | apelidos, nome do repositório ou sigla interna |
| botão **Enviar** | `submit`, nome de classe ou de view |
| aba ou seção com o **rótulo da tela** | nome de componente, template ou classe CSS |
| o rótulo do campo na tela (**Usuário**, **Senha**) | nome do campo no código (`username`, `password`), salvo em página de API |
| área com o nome que a pessoa vê (ex.: **Administração**) | namespace de URL, nome de módulo ou de grupo interno |

- Use o **mesmo termo** que aparece na interface, no idioma da página. Se a interface está em inglês e a página em português (ou o contrário), diga isso no `CONTEXT.md` e siga a decisão.
- Mantenha o **glossário** do `CONTEXT.md` consistente entre páginas e idiomas. Um conceito, um termo. Termo novo entra no glossário antes de entrar em uma segunda página.
- Rótulos de interface em **negrito**. Caminhos de menu com um separador fixo do projeto (ex.: **Menu → Item**). Teclas e valores literais em código.
- Texto de link descreve o destino ("veja Consultar pedidos"), não "clique aqui".

## 4. Tom e estilo

- Escreva no idioma da página, com as convenções dele (formato de data, número, moeda e hora conforme o `CONTEXT.md`).
- Presente do indicativo (ou equivalente), voz ativa, frases curtas.
- Imperativo nos passos: "Clique em **Salvar**." Um passo, uma ação. Em geral, não passe de 7 passos seguidos: divida em fases com título.
- Fale com a pessoa pelo que ela faz, não pelo que o sistema "permite".
- Sem emoji decorativo, sem adjetivo promocional ("poderoso", "simples", "intuitivo"), sem "basta" e "apenas".
- Siglas e termos de domínio: defina na primeira ocorrência da página, ou aponte para o glossário.

## 5. Idiomas

- Cada idioma é escrito a partir da **tela e do código**, não traduzido do outro. Tradução literal é a origem de rótulos que não existem na interface.
- Todos os idiomas declarados no projeto têm as **mesmas páginas e as mesmas seções**. Divergência de conteúdo entre idiomas é registrada como `i18n`.
- Capturas de cada idioma mostram a interface naquele idioma. Se a interface não tem tradução para um texto, registre `i18n`, não corrija na página.
- Termo sem tradução oficial: mantenha o termo da interface e explique na primeira ocorrência.

## 6. Tipos de página

Escolha o tipo antes de escrever. O tipo define a estrutura.

| Tipo | Quando | Estrutura mínima |
| --- | --- | --- |
| **Visão geral** | Entrada do manual | Seção 7 |
| **Tarefa** | Uma tela ou fluxo que a pessoa executa | Seção 8 |
| **Consulta** | Tela que mostra informação (lista, painel, relatório) | Para que serve, Quando usar, Como filtrar e ler, O que cada coluna ou indicador significa, Se algo der errado |
| **Cadastro** | Criar ou alterar um registro | Para que serve, Antes de usar, Campos que exigem decisão, O que acontece ao gravar, Se algo der errado |
| **Administração** | Área de configuração | Quem pode acessar, o que muda para os usuários, Antes de usar, Como configurar, Efeitos |
| **Referência** | Status, códigos, perfis, glossário | Tabela com a pergunta que cada item responde |
| **Integração / API** | Contrato publicado | Pode citar endpoint e JSON, com o vocabulário do contrato |

Cadastros genéricos **não** repetem texto padrão ("clique no nome para alterar", "use Pesquisar / Exportar"). Documente só o que muda de uma entidade para outra: quem cadastra, de onde vem o dado, o que depende dele.

## 7. Visão geral (obrigatória)

A página de entrada do manual de cada idioma não pode ser um "manual das telas". Ela contém:

1. **Áreas do produto**: quais existem, para quem servem e como entrar.
2. **Ciclo do produto**: de onde nasce o trabalho, por onde passa e como termina.
3. **O que precisa existir antes**: cadastros, permissões, grupos, configurações.
4. **Como usar o manual**: navegação e onde pedir ajuda.

A visão geral aparece primeiro na navegação.

## 8. Estrutura da página de tarefa

Use estas seções, nesta ordem, omitindo as que não se aplicam:

1. **Para que serve**: 2 a 4 linhas sobre a tarefa de negócio, não o nome cru da tela.
2. **Quando usar**: a pergunta que a tela responde ou a situação que leva a pessoa até ela.
3. **Antes de usar**: pré-requisitos (cadastros, permissões, documentos liberados) e o perfil que executa.
4. **Como usar**: caminho de menu e passos. Apresente cada campo pelo **papel** que cumpre, nunca pelo texto de exemplo do campo.
5. **O que a informação significa**: status, cores, códigos e diferença entre telas parecidas.
6. **O que acontece depois**: o efeito de gravar ou confirmar, em linguagem de quem usa. Destaque o que **não pode ser desfeito**.
7. **Se algo der errado**: só mensagens e regras com evidência, com o que a pessoa pode conferir e quando procurar o suporte.
8. **Abas e seções expansíveis**: para cada uma capturada, um subtítulo com o **rótulo visível** e a imagem.
9. **Dicas e avisos**: só quando evitam um erro comum ou uma perda. Um aviso por risco real, não por hábito.

A imagem ilustra o passo e o texto não é legenda dela. As instruções precisam funcionar para quem não vê a imagem.

## 9. Proibido

- Seção **Tela inicial** (ou equivalente) que só descreve o que aparece na captura.
- Páginas **gêmeas**: telas parecidas com o mesmo texto e o substantivo trocado. Cada uma tem sua origem do trabalho e seu efeito ao concluir.
- Transcrever o texto de exemplo dos campos ("Insira…", "Search for…") e a palavra "placeholder".
- Enumerar colunas sem dizer **qual pergunta cada uma responde**.
- Descrever controles, permissões, limites ou fluxos sem evidência, mesmo que apareçam na captura.
- Dado real, credencial, token, e-mail ou nome de pessoa em texto, exemplo ou legenda. Use dados sintéticos do seed.
- Instruções de desenvolvedor (comando de terminal, SQL, caminho de código) em página de usuário final. Cabem só em páginas de administrador técnico ou integrador, e só se o `CONTEXT.md` permitir.
- Orientar a pessoa a contornar uma regra do produto ou a explorar um defeito.

## 10. Imagens no texto

- Texto alternativo: o que a pessoa reconhece na tela e por que está ali. Não repita a legenda nem comece com "imagem de".
- Uma captura por estado visível distinto (base, cada aba, cada seção aberta, cada passo simulado). Não repita estados equivalentes.
- Ao mudar só o texto, mantenha as imagens existentes. Regras de captura: `visual-evidence.md`.

## 11. Antes de entregar

- [ ] Cada afirmação de regra, efeito, limite ou erro tem evidência registrada no log do lote.
- [ ] Rótulos e caminhos de menu conferem com a tela, no idioma da página.
- [ ] Nenhum item da lista "Proibido" aparece.
- [ ] Cada página tem um tipo (seção 6) e segue a estrutura dele. Nenhuma é gêmea de outra.
- [ ] Todos os idiomas têm as mesmas páginas e seções, e os termos batem com o glossário.
- [ ] A visão geral existe e a navegação aponta para todas as páginas, sem links quebrados.
- [ ] Defeitos e inconsistências encontrados estão em `DEFECTS.md`; lacunas viraram dúvidas, não parágrafos.
- [ ] Nenhum dado real ou credencial no texto ou nas imagens.
