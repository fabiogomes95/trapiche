# Design do Trapiche

Status: **direção aprovada em 28/12/2026.** Os valores vivem no `style.css`. Este arquivo diz quando usar cada um. O método e as proibições estão na skill [`media-catalog-design`](.claude/skills/media-catalog-design/SKILL.md).

## 1. Direção

Arquivo e ficha catalográfica: cartolina acinzentada, linha fina, texto de máquina e azul de carimbo.

- **O que fica na memória:** a obra sem capa é uma ficha composta só com tipografia, no formato real da mídia.
- **Nome:** o trapiche é o armazém no cais onde os Capitães da Areia dormem e guardam o que é deles.
- **Fundo:** claro e escuro, seguindo o sistema.
- **Do KDE, só o comportamento:** tema do sistema, densidade e uso por teclado. O visual não copia o Breeze.

## 2. Cores

| Token | Claro | Escuro | Uso |
| --- | --- | --- | --- |
| `--fundo` | `#E6E9E5` | `#1E2321` | Página (60%) |
| `--superficie` | `#F4F6F2` | `#282E2B` | Fichas (30%) |
| `--linha` | `#C2C8C1` | `#3E4642` | Divisórias de 1px |
| `--controle` | `#747D76` | `#7D8781` | Borda do que é clicável |
| `--texto` | `#1C2320` | `#E4E8E3` | Títulos e conteúdo |
| `--apoio` | `#505A54` | `#A6AFA9` | Metadado e rótulo |
| `--acento` | `#2B4C9B` | `#9DB4EA` | Link, foco e, depois, em andamento, favorito e nota (10%) |

- Texto, apoio e acento passam de 5,9:1 nas duas superfícies. `--controle` passa de 3,5:1.
- Cor nova entra nos dois temas. Se mudar `--fundo`, mude também o `theme-color` no HTML e o `manifest.webmanifest`.
- Status é sempre texto. A cor reforça, nunca explica sozinha.

## 3. Tipografia

| Papel | Fonte | Tamanho |
| --- | --- | --- |
| Título da página | Literata 600 | 40px, 56px no desktop |
| Divisória | Literata 600 | 28px |
| Título de obra e índice | Literata 600 | 18px |
| Texto e resumo | Literata 400 | 17px / 1,55 |
| Metadado e índice | IBM Plex Mono 400 | 14px / 1,5 |

- **Literata:** serifada criada para leitura de e-books.
- **IBM Plex Mono:** parente das máquinas de escrever da IBM, como as fichas batidas à máquina.
- Arquivos `.woff2` em `fontes/`, com as licenças. Nada vem de servidor de terceiros.

## 4. Medidas

- Escala: 4, 8, 12, 16, 24, 32, 48, 64 e 96px.
- Página até 1120px. Texto até 65 caracteres por linha.
- Canto reto no site inteiro. Sem sombra.
- O CSS começa pelo celular. A partir de 800px, o título da divisória vai para a coluna da esquerda.

## 5. Peças

- **Menu (`.menu`):** links em texto corrido, iguais nas seis páginas. A página atual perde o sublinhado.
- **Início:** divisórias em andamento, Favoritos e Catálogo. Cada capa leva à ficha aberta.
- **Catálogo (`.indice`):** sumário com a quantidade por divisória. O número é escrito à mão até a fase do JavaScript.
- **Prateleira (`.prateleira`):** livros, filmes e séries, em 2:3. A ficha aberta ocupa a linha inteira.
- **Capa (`.capa img`):** fica por cima da ficha escrita, inteira e apoiada na base. Se a imagem falhar, a ficha aparece.
- **Em andamento (`.andamento`):** borda no acento, sempre com o grupo ou o status em texto.
- **Faixas (`.faixas`):** músicas. `<ol>` na fita, `<ul>` nas avulsas. A faixa aberta mostra a capa do disco em 1:1, com até 176px.
- **Ficha aberta (`.dados`):** rótulo e valor lado a lado, com o status primeiro.
- **Ícone (`icones/icone.svg`):** o "T" do título em tinta escura sobre a cartolina, com um traço azul. Sem desenho de prédio ou livro. Mudou o SVG, gere os PNG de novo.
- **Vazio (`.vazio`):** uma frase.
- Abrir e fechar é `<details>` nativo. Só uma ficha por página fica aberta.

## 6. Ainda não existe

- Capas de filme e jogo, filtros, nota e favorito. O jogo na proporção da caixa entra junto com o primeiro item.
