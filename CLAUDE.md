# Trapiche

Site pessoal do Fabio sobre livros, séries, filmes, jogos e músicas. Também é um projeto de estudo: HTML, CSS e, mais tarde, JavaScript puro. Sem framework, sem build e sem dependência.

- `ROTEIRO.md`: onde paramos, o que já foi feito e as lições. Leia antes de começar.
- `DESIGN.md`: valores do visual (cores, fontes, medidas, peças).
- `.claude/skills/media-catalog-design/SKILL.md`: método e proibições do visual. **Use a skill antes de mexer em HTML, CSS ou texto da interface.**

## Quem faz o quê
- **HTML e JavaScript: o Fabio escreve.** O Claude revisa e dá dicas, sem entregar a resposta pronta.
- **CSS: o Claude escreve e explica.** Um passo por vez, com o motivo de cada regra nos comentários e um resumo do que ela ensina.
- **O Claude escreve** os comentários didáticos, arruma o recuo e preenche conteúdo (fichas de livro, música etc.) quando o Fabio pede.
- Escolha de clima, cor e fonte é do Fabio. O Claude propõe, ele decide.
- Um pedaço por vez: cada passo ensina uma coisa nova.

## Páginas e divisórias
- `index.html` é o painel: em andamento, Favoritos e Catálogo. As fichas moram em `livros.html`, `series.html`, `filmes.html`, `jogos.html` e `musicas.html`.
- As divisórias são padrão, nesta ordem. **Não inventar outros nomes:**

| Página | Em andamento | Para depois | Concluído | |
| --- | --- | --- | --- | --- |
| Livros | Lendo | Quero ler | Lidos | Favoritos |
| Séries | Assistindo | Quero ver | Vistos | Favoritos |
| Filmes | | Quero ver | Vistos | Favoritos |
| Jogos | Jogando | Quero jogar | Jogados | Favoritos |
| Músicas | Ouvindo | Quero ouvir | Ouvidos | Favoritos |

- Divisória sem item não aparece.
- Menu, `<head>` e rodapé se repetem nas seis páginas: mudou em uma, mude em todas.

## Código
- Recuo de 2 espaços. Comentários em português, explicando o que é, para que serve e quando usar.
- Página `<h1>`, divisória `<h2>`, obra `<h3>`. Cada obra é um `<article>` com `<details>`: ano, título e autor no `<summary>`, o resto numa `<dl>`.
- Item novo, removido ou que mudou de divisória: atualizar também o `index.html` (capa e contagem do Catálogo).
- O `id` da obra fica na `<dl>`, para o link do início abrir a ficha.
- `id` sem acento e sem espaço. Página nova ganha link no `<nav>`.
- CSS só no `style.css`. Nada de `style=""` no HTML, `!important` ou cor fora dos tokens.
- Classe com nome do que a coisa é (`ficha`, `menu`), não de como parece (`caixa-azul`).

## Conteúdo
- Opinião, nota e status são do Fabio. Nunca inventar.
- Dado que não foi confirmado fica de fora ou vira comentário no código.
- Sem letra de música e sem trecho longo de livro. Resumo com palavras próprias e sem spoiler.
- Capa vem de API, pelo identificador da obra (livro: ISBN na Open Library; série: TVmaze, com crédito no rodapé; disco: release group do MusicBrainz no Cover Art Archive). Não baixar imagem para o repositório.

## Antes de concluir
- Conferir em 360, 768 e 1366 px, sem rolagem horizontal, e navegar só com o teclado.
- Validar o HTML em validator.w3.org.
- Atualizar o `ROTEIRO.md`.

## Git
- Commits só no nome do Fabio. Sem `Co-Authored-By` e sem "Generated with Claude".
- Repositório público: nada de senha, chave de API ou dado pessoal.
