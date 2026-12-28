---
name: media-catalog-design
description: Direção visual do Hobby Hub, catálogo pessoal de livros, séries, filmes, jogos e músicas. Use antes de criar ou alterar qualquer HTML, CSS, componente, texto de interface ou estado vazio deste projeto, e ao revisar se algo ficou com cara de IA.
---

# Design de catálogo de mídia

O site é um **arquivo editorial feito à mão**: ficha catalográfica, índice de revista, estante física. Nunca um painel de SaaS. Espírito de Letterboxd, Are.na e Criterion Collection, sem copiar nenhum deles.

Os valores (cores, fontes, medidas) ficam no `DESIGN.md`. Aqui ficam o método e as proibições. Se os dois divergirem num valor, vale o `DESIGN.md`.

## Antes de mexer
1. Leia o `DESIGN.md` e a parte do `index.html` que vai mudar.
2. Diga de que mídia se trata e qual é o formato físico dela.
3. Se a mudança pede cor, fonte ou medida nova, proponha primeiro. Quem decide é o Fabio.

## Regras

### 1. Cada mídia tem a sua geometria
| Mídia | Forma |
| --- | --- |
| Livro, filme, série | Vertical, 2:3, em prateleira |
| Álbum, vinil | Quadrado, 1:1 |
| Música avulsa | Linha de uma lista de faixas |
| Fita ou playlist | Lista numerada, porque a ordem importa |
| Jogo | Proporção da caixa original |

- Capa fora da proporção aparece inteira, alinhada pela base. Nunca cortada ou esticada.
- O que une as mídias é a linha de base, a fonte e a legenda. Nunca o mesmo cartão para tudo.

### 2. Superfície silenciosa
- Fundo neutro. A capa da obra é a cor da tela.
- Sem capa, a tipografia segura a página sozinha. Não compensar com cor ou enfeite.
- Proibido: gradiente, vidro fosco, sombra pesada, brilho, neon, textura falsa de papel.

### 3. 60/30/10
- 60% fundo e respiro, 30% superfície e linha de 1px, no máximo 10% de acento.
- Um acento só, e só com função: link, foco, em andamento, favorito, nota.

### 4. Zero SaaS
- Proibido: cartão de número no topo, ícone em círculo colorido, etiqueta em pílula, barra lateral.
- Contagem e filtro são texto corrido, como num índice: `Livros 12, Músicas 17`.

### 5. Tipografia
- Serifada em título de obra, cabeçalho, resumo e opinião. Mono em metadado.
- Uma sans só entra se a leitura em tamanho pequeno exigir, e com motivo escrito no `DESIGN.md`.
- Proibido no automático: Inter, Roboto, Poppins, Space Grotesk.
- Sem maiúsculas espaçadas e sem rótulo solto acima de título.

### 6. Texto humano
- Direto e específico. Sem "sua jornada", exclamação ou emoji.
- Vazio em uma frase: `Nenhum filme no catálogo ainda.`
- Nunca inventar nota, opinião, data ou obra para preencher espaço.

### 7. Movimento
- De 150 a 220ms, `ease-out`, só em resposta a uma ação: hover, foco, abrir ficha.
- Nada aparece sozinho ao rolar. `prefers-reduced-motion` desliga tudo.

### 8. Casos extremos
| Caso | Solução |
| --- | --- |
| Título muito longo | Quebra e a ficha cresce. Sem reticências que escondem o nome |
| Sem capa | Ano, título e autor compostos no formato da mídia. Nunca ícone genérico |
| Resenha extensa | Fica dentro da ficha aberta, com linha de até 65 caracteres |
| Coleção vazia | Uma frase, sem ilustração nem botão |
| Coleção enorme | Agrupar por status ou lista. Não aumentar o cartão |

## Conferir antes de entregar
- Capturas em 360, 768 e 1366px, nos temas claro e escuro, sem rolagem horizontal.
- Uma ficha aberta e um título com mais de 80 caracteres.
- Teclado: menu, abrir e fechar ficha, foco visível.
- Contraste de 4,5 em texto e 3,0 em controle.
- Teste final: trocando nome e textos, o site serviria para qualquer pessoa? Se sim, refazer. Depois, tire um enfeite.
