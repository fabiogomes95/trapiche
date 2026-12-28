# Trapiche: roteiro de estudos

Site pessoal pra estudar desenvolvimento web, montado **pedaço por pedaço**.
Tema: meus livros, séries, filmes, jogos e músicas.

---

## 📍 ONDE PARAMOS (leia isto primeiro)

**Última sessão:** 28/12/2026. **O primeiro CSS está pronto**, com tema claro e escuro.
**Próximo passo:** ler o `style.css` de cima para baixo e fazer os exercícios abaixo.

### Exercícios de CSS
1. Troque o valor de `--acento` e veja tudo que muda de uma vez.
2. Mude `minmax(144px, 1fr)` na `.prateleira` para `200px` e veja o número de colunas.
3. Cadastre o primeiro filme em `filmes.html`, copiando uma divisória de `livros.html`, e atualize a contagem no início.

A direção visual está decidida no [DESIGN.md](DESIGN.md): ficha catalográfica.

> Evitar a "cara de IA": nada de gradiente roxo/azul genérico, cards todos iguais com sombra suave, emojis decorando tudo. Toda escolha visual tem que ter um motivo meu.

---

## Regras do projeto

As regras para o Claude estão no [CLAUDE.md](CLAUDE.md), e as do visual, no [DESIGN.md](DESIGN.md).

1. **Um pedaço por vez.** Cada passo adiciona UMA coisa nova (uma seção, uma tag nova). Nada de fazer tudo de uma vez.
2. **Uma fase por vez.** Agora é a do CSS. JavaScript só entra quando eu decidir passar pra próxima fase.
3. **Código todo comentado, didático, em português.** Cada tag nova vem com um comentário explicando o que é, pra que serve e quando usar.
4. **Sem cara de IA.** Nada de layout genérico, gradiente roxo, emoji por todo lado e textos de marketing. A personalização visual é **do meu jeito**: eu decido cores, fontes e estilo na fase do CSS.
5. **Conteúdo de exemplo é provisório.** Onde tiver `TROQUE`, eu coloco meu conteúdo de verdade.
6. **Commits só no meu nome.** Sem linha de coautoria do Claude (`Co-Authored-By`) nem "Generated with Claude".
7. **Salvar sempre.** Commit + push no fim de cada passo, pra nunca mais perder trabalho.

---

## O que já foi feito

### Sessão 1 (26/11/2026)
- [x] Estrutura base: `<!DOCTYPE>`, `<html lang>`, `<head>` (charset, viewport, title), `<body>`
- [x] `<header>` com `<h1>` e subtítulo
- [x] `<nav>` com menu (`<ul>`, `<li>`, `<a href="#...">`)
- [x] `<main>` e `<footer>` (footer ainda vazio)
- [x] Seção **Livros**: `<section id>`, `<h2>`, `<h3>`, `<article>`, `<strong>`, `<em>`
- [x] Seção **Séries**: lista de descrição `<dl>`, `<dt>`, `<dd>` (ficha técnica)
- [x] Seção **Jogos** (feita por mim, revisada): aprendi que toda tag que abre, fecha, e que o título da seção fica FORA do `<article>`
- [x] **Rodapé** (feito por mim, revisado): `<small>`, `&copy;`, link "voltar ao topo" (`id="topo"` no `<h1>`), link externo com `target="_blank"`
- [x] **Seção Filmes** (feita por mim, de primeira!): link no menu + `id`, mesmo molde das outras seções
- [x] `<meta name="description">` no `<head>` + subtítulo atualizado com filmes
- [x] **Livros padronizados com `<dl>`** (feito por mim, revisado): título no `<h3>` dentro do `<article>`, um par `<dt>`+`<dd>` por informação; campos novos Resumo e Páginas
- [x] Git iniciado e projeto no GitHub (o push eu faço manualmente)
- [x] **✅ FASE HTML BASE CONCLUÍDA**

### Sessão 2 (28/12/2026)
- [x] **Livros:** os 12 da lista do Charlie (*As Vantagens de Ser Invisível*) como "Quero ler", com Tradução, Editora e ISBN (preenchidos pelo Claude)
- [x] **Seção Músicas** nova, com link no menu e as 17 músicas do livro como "Quero ouvir" (feita pelo Claude no molde das outras)

- [x] **CLAUDE.md, DESIGN.md e skill `media-catalog-design`:** regras do projeto e do visual
- [x] **Primeiro CSS** (feito pelo Claude, comentado): tokens, tema escuro, prateleira 2:3, lista de faixas e ficha que abre
- [x] HTML reorganizado: `<details>`, grupos com `<h3>` e obras com `<h4>`. As fichas falsas saíram
- [x] *Capitães da Areia*, *As Vantagens de Ser Invisível* e *Grande Sertão: Veredas* no grupo "Lendo"
- [x] O site mudou de nome: de Hobby Hub para **Trapiche**
- [x] Capas de 7 livros pela Open Library, com `<img>` e o ISBN, sem JavaScript
- [x] Capas dos discos nas 17 músicas, pelo Cover Art Archive
- [x] Ícone próprio e `manifest.webmanifest`, para instalar o site como app no celular
- [x] 8 séries com pôster, pelo TVmaze
- [x] **Site dividido em seis páginas:** início e uma para cada mídia, com divisórias padrão (Lendo, Quero ler, Lidos, Favoritos...)

### Como estamos trabalhando
- **Eu escrevo a lógica** (as tags). O Claude **revisa e dá dicas**, sem entregar a resposta pronta.
- **No CSS, o Claude escreve e me explica**, um passo por vez (decidido em 28/12/2026).
- **O Claude escreve os comentários didáticos** depois que a estrutura estiver certa.
- **O Claude cuida do recuo (indentação)** do arquivo. Eu foco na lógica.

### Lições que aprendi
- **Toda tag que abre, fecha** (exceções: `<meta>`, `<img>`, `<br>`...). O navegador "conserta" sozinho, mas isso vira bug no CSS.
- **O que é da seção fica no `<section>`; o que é do item fica no `<article>`.** Pergunta-chave: "isso fala deste jogo ou da seção inteira?"
- **Link entre páginas:** `livros.html` abre outra página, `#topo` vai para um id da mesma página e `livros.html#walden` faz os dois.
- **Bloco × em linha:** `<p>`, `<h1>`, `<section>` ocupam a linha inteira. `<a>`, `<small>`, `<strong>`, `<em>` ficam lado a lado.
- **`<dl>`: uma informação = um par `<dt>` + `<dd>`.** O `<dt>` é o NOME do campo (Autor, Ano), nunca o conteúdo. O título do item fica no `<h4>`, fora da `<dl>` e dentro do `<article>`.
- **Indentação:** cada nível "dentro" ganha 2 espaços. Não muda nada no navegador, mas mostra quem está dentro de quem.

### Tags que já aprendi
| Tag | Pra que serve |
|---|---|
| `<header>` | Cabeçalho do site (topo) |
| `<nav>` | Bloco de navegação/menu |
| `<main>` | Conteúdo principal (só um por página) |
| `<section>` | Bloco temático, tipo um "capítulo" |
| `<article>` | Conteúdo que faz sentido sozinho (cada livro/série/jogo) |
| `<footer>` | Rodapé |
| `<h1>` a `<h3>` | Títulos em hierarquia: não pular níveis |
| `<p>` | Parágrafo |
| `<ul>` / `<li>` | Lista sem numeração / item da lista |
| `<a href="#id">` | Link que pula pra uma seção da página |
| `<strong>` / `<em>` | Importância (negrito) / ênfase (itálico) |
| `<dl>` / `<dt>` / `<dd>` | Lista de descrição: rótulo → valor |
| `<small>` | "Letras miúdas": créditos, direitos autorais |
| `&copy;` | Entidade HTML que vira © (também `&amp;`, `&lt;`, `&gt;`) |
| `<a href="https://..." target="_blank">` | Link externo que abre em aba nova |
| `<details>` / `<summary>` | Bloco que abre e fecha sem JavaScript / a parte sempre visível |
| `<ol>` | Lista numerada: use quando a ordem importa |
| `<div>` / `<span>` | Caixas sem significado, só para o CSS (bloco / em linha) |
| `<img>` | Imagem: `src` é o endereço, `alt` é a descrição |
| `<cite>` | Título de uma obra citada |
| `aria-current="page"` | Marca, no menu, a página em que a pessoa está |
| `<link rel="stylesheet">` | Liga o arquivo CSS à página |
| `<meta name="description">` | Resumo do site pro Google e pra prévias de link (não aparece na página) |

---

## Pendências de HTML (dá pra fazer a qualquer momento)

- [ ] **Jogos:** adicionar o primeiro, e talvez um "top 3" com `<ol>` (lista numerada)
- [ ] Cadastrar meus filmes e dizer quais séries já terminei
- [ ] (Opcional) Uma seção "Sobre mim"
- [ ] Formulário de "Adicionar" (`<form>`, `<input>`, `<button>`): fazer junto com a fase do JavaScript
- [ ] Hábito: validar o HTML em validator.w3.org antes de cada fase nova

> **Imagens/capas: NÃO fazer à mão.** Elas vão vir automaticamente da API (ver fase 4).

## Fases depois do HTML
1. **CSS**: aqui entra a personalização do meu jeito (cores, fontes, layout)
2. **Responsividade**: o site ficar bom no celular
3. **JavaScript básico**: filtros, contador etc.
4. **Dados automáticos via API**: cada filme/série/livro/jogo terá um **id**, e o JavaScript vai usar esse id pra puxar de sites externos a capa, a sinopse, o ano, o gênero etc.
   - Filmes/séries: TMDB ou OMDb (o IMDb em si não tem API gratuita aberta)
   - Livros: Open Library ou Google Books
   - Jogos: RAWG ou IGDB
   - **Por que o HTML de agora importa:** os `<article>` com `<dl>` que estou montando viram o "molde" que o JavaScript vai preencher. Então vale pensar desde já em quais campos eu quero (gênero, ano, plataforma...) e o que vai ser meu (status, opinião) e o que vem da API.

---

## Como continuar de outro computador

**Primeira vez no computador novo** (baixa o projeto):
```bash
git clone https://github.com/fabiogomes95/trapiche.git
cd trapiche
```

**Toda vez antes de começar** (pega o que foi feito no outro PC):
```bash
git pull
```

**Toda vez que terminar um passo** (salva e manda pro GitHub):
```bash
git add .
git commit -m "Descreve aqui o que foi feito"
git push
```

**Pra ver o site:** é só abrir o `index.html` com dois cliques (abre no navegador).

### Se for usar o Claude de novo
Abra a pasta do projeto e diga algo como:
> "Leia o ROTEIRO.md inteiro, principalmente 'Onde paramos', 'Regras do projeto' e 'Como estamos trabalhando'. Vamos continuar do próximo passo (começar o CSS) seguindo essas regras: no HTML, eu escrevo e você revisa com dicas; no CSS, você escreve um passo por vez e me explica. Commits sem coautoria do Claude."

**No fim de cada sessão:** pedir pro Claude atualizar a parte "📍 ONDE PARAMOS" e o "O que já foi feito".
