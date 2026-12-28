# Design do Hobby Hub

Status: **regras prontas, direção em aberto.** O CSS só começa depois que a seção 1 estiver preenchida.

## 1. Direção (decisão do Fabio)

- **Clima:** a decidir
- **O que fica na memória:** a decidir. Uma coisa só, que faça alguém lembrar deste site.
- **Referências:** a decidir. Pelo menos duas, e de preferência que não sejam sites: capa de disco, livro, jogo, revista.
- **Cor que tem que entrar:** a decidir
- **Cor proibida:** a decidir
- **Fundo:** claro e escuro, seguindo o sistema (decidido em 28/12/2026)

**Teste:** trocando o nome e os textos, o site serviria para qualquer outra pessoa? Se sim, está genérico.

## 2. Cores

Tudo vira token no `:root` do `style.css`. Nenhuma cor é escrita fora desse bloco.

| Token | Valor | Uso |
| --- | --- | --- |
| `--fundo` | a decidir | Página (60%) |
| `--superficie` | a decidir | Blocos dentro da página (30%) |
| `--linha` | a decidir | Divisórias de 1px |
| `--texto` | a decidir | Títulos e conteúdo |
| `--texto-apoio` | a decidir | Rótulos (`<dt>`) e detalhes |
| `--acento` | a decidir | Link, foco e item em destaque (10%) |

- Um acento só.
- Cada token tem valor para o claro (`:root`) e para o escuro (`prefers-color-scheme: dark`). Cor nova entra nos dois.
- Contraste mínimo de 4,5 para texto e 3,0 para bordas de controle (WCAG AA).
- Status (`Lido`, `Quero ler`) é sempre texto. A cor pode reforçar, nunca explicar sozinha.

## 3. Tipografia

- No máximo duas famílias, escolhidas pelo clima. A escolha precisa de um motivo escrito aqui.
- Arquivos `.woff2` em `fontes/`, junto da licença. Nenhum pedido a servidor de terceiros.
- Texto com 16px ou mais, entrelinha de 1,5 a 1,6 e até 65 caracteres por linha.
- Ano, páginas e ISBN com `tabular-nums`.
- Rótulos em caixa normal, sem maiúsculas espaçadas.

## 4. Espaço e forma

- Escala: 4, 8, 12, 16, 24, 32, 48, 64 e 96px. Nenhum valor fora dela.
- Um raio de canto para o site inteiro.
- Separar com espaço e linha, não com caixa. Sem cartão dentro de cartão.
- O CSS começa pela tela do celular e cresce daí.

## 5. Conteúdo na tela

- A lista é longa: a ficha precisa ser compacta, com rótulo e valor lado a lado.
- Cada tipo de item pode ter a sua forma. Livro, música e jogo não precisam ser o mesmo cartão repetido.
- O que é pessoal (status e opinião) aparece mais que o dado técnico (ISBN, editora).

## 6. Movimento

- Só entra se explicar algo ou responder a uma ação. Cor de link e botão em até 150ms.
- Nada de seção surgindo ao rolar, cartão flutuando, texto se digitando ou número contando.
- `prefers-reduced-motion` desliga tudo.

## 7. Texto

- Primeira pessoa, do jeito que o Fabio fala. Frase curta.
- Sem slogan, sem exclamação de propaganda e sem "bem-vindo ao meu universo".

## 8. Não entra (cara de IA)

- Gradiente, principalmente roxo com azul. Vidro fosco, brilho, neon e sombra suave.
- Grade de cartões idênticos com canto muito redondo.
- Emoji como ícone ou enfeite. Ícone dentro de círculo colorido.
- Pílula em volta de cada etiqueta.
- Título gigante centralizado com subtítulo vago e dois botões.
- Faixa colorida na lateral do cartão, bolha ou forma borrada no fundo.
- Fundo creme com serifa e terracota, ou preto com verde-limão, só porque é o padrão.
- Imagem gerada por IA, número inventado e botão sem função.
- Fonte, cor ou efeito sem motivo escrito neste arquivo.
