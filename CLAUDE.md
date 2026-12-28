# Hobby Hub

Site pessoal do Fabio sobre livros, séries, filmes, jogos e músicas. Também é um projeto de estudo: HTML, CSS e, mais tarde, JavaScript puro. Sem framework, sem build e sem dependência.

- `ROTEIRO.md`: onde paramos, o que já foi feito e as lições. Leia antes de começar.
- `DESIGN.md`: fonte de verdade do visual. Leia antes de mexer em qualquer CSS.

## Quem faz o quê
- **HTML e JavaScript: o Fabio escreve.** O Claude revisa e dá dicas, sem entregar a resposta pronta.
- **CSS: o Claude escreve e explica.** Um passo por vez, com o motivo de cada regra nos comentários e um resumo do que ela ensina.
- **O Claude escreve** os comentários didáticos, arruma o recuo e preenche conteúdo (fichas de livro, música etc.) quando o Fabio pede.
- Escolha de clima, cor e fonte é do Fabio. O Claude propõe, ele decide.
- Um pedaço por vez: cada passo ensina uma coisa nova.

## Código
- Recuo de 2 espaços. Comentários em português, explicando o que é, para que serve e quando usar.
- Cada item é um `<article>` com `<h3>` e `<dl>`: uma informação, um par `<dt>` + `<dd>`.
- `id` sem acento e sem espaço. Seção nova ganha link no `<nav>`.
- CSS só no `style.css`. Nada de `style=""` no HTML, `!important` ou cor fora dos tokens.
- Classe com nome do que a coisa é (`ficha`, `menu`), não de como parece (`caixa-azul`).

## Conteúdo
- Opinião, nota e status são do Fabio. Nunca inventar.
- Dado que não foi confirmado fica de fora ou vira comentário no código.
- Sem letra de música e sem trecho longo de livro. Resumo com palavras próprias e sem spoiler.
- Capas e imagens virão da API, na fase 4. Não colocar à mão.

## Antes de concluir
- Conferir em 360, 768 e 1366 px, sem rolagem horizontal, e navegar só com o teclado.
- Validar o HTML em validator.w3.org.
- Atualizar o `ROTEIRO.md`.

## Git
- Commits só no nome do Fabio. Sem `Co-Authored-By` e sem "Generated with Claude".
- Repositório público: nada de senha, chave de API ou dado pessoal.
