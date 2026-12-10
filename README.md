# Guia de Códigos da Ludnice

Anotações, comandos e aprendizados durante meus estudos em Desenvolvimento de Software.

## Sumário

- [O q é cada coisa](#o-q-é-cada-coisa)
- [Terminal e Navegação](#terminal-e-navegação)
- [Ver o site no navegador](#ver-o-site-no-navegador)
- [Git](#git)
- [Markdown](#markdown)
- [HTML](#html)
- [CSS](#css)
- [JavaScript](#javascript)
- [TypeScript e Angular](#typescript-e-angular)
- [Atalhos do VS Code](#atalhos-do-vs-code)

---

## O q é cada coisa

- **Terminal (linha de comando)**: janela onde a gente dá ordens p/ o computador escrevendo, em vez de clicar. No Windows tem o PowerShell e o Prompt de Comando (cmd).
- **VS Code**: programa onde a gente escreve e edita os códigos. Já vem c/ terminal dentro.
- **Git**: programa q guarda o histórico das mudanças dos arquivos (os commits). Fica no computador.
- **GitHub**: site onde a gente guarda os projetos do Git na internet, p/ ver de qqr lugar e mostrar p/ outras pessoas.
- **Git Extensions**: programa c/ janelas e botões p/ usar o Git sem digitar os comandos.
- **Markdown**: jeito de formatar texto c/ símbolos simples (`#`, `**`, `-`). Arquivos `.md`, tipo esse README.
- **HTML5**: linguagem q monta o esqueleto da página (títulos, textos, listas, links). O 5 é a versão + nova.
- **CSS**: linguagem q deixa a página bonita (cores, tamanhos, espaços, posição).
- **JavaScript**: linguagem q dá ação p/ página (clicar num botão e algo acontecer, por ex).
- **TypeScript**: JavaScript c/ + regras, p/ achar erros antes. É o q o Angular usa.
- **Angular**: ferramenta p/ criar sites maiores, dividindo a página em pedaços (componentes).
- **Live Server**: extensão do VS Code q abre o site no navegador e atualiza sozinho qdo salva.
- **GitHub Pages**: parte do GitHub q coloca o site no ar, c/ um endereço p/ qqr pessoa abrir.
- **GitHub Actions (o robô)**: robô do GitHub q faz tarefas sozinho. No meu portfólio, td vez q dou `git push`, ele monta o site e publica no GitHub Pages. As ordens dele ficam no arquivo `.github/workflows/deploy.yml`. (Pq precisa dele: o navegador ñ entende Angular. Qdo o projeto é Angular e vai p/ o ar, ele tem q ser traduzido antes p/ HTML, CSS e JavaScript normais, c/ o `ng build`. O robô faz essa tradução e publica sozinho. Site só c/ HTML e CSS ñ precisa de tradução.)
- **PWA**: site q dá p/ **instalar no cel**, como se fosse um app. Ganha um ícone na tela, abre sem a barra do navegador e pode funcionar sem internet. Fiz assim o reforço escolar, o salão e o ginásio.
- **Firebase**: serviço do Google q guarda os dados do app **na internet**. Tem o **Authentication** (contas e senhas, o login) e o **Firestore** (a base de dados, onde ficam as informações). Usei no ginásio.

> **localStorage x Firebase:** o localStorage guarda só no navegador daquele aparelho. O Firebase guarda na internet, então a informação aparece p/ td mundo, em qqr aparelho. P/ um app de marcação de verdade, c/ aluno e professor, precisa de algo tipo o Firebase.

### Arquivos de um projeto Angular

**Dentro de `src/app`** (o componente principal):

| Arquivo | Pra q serve |
| --- | --- |
| `app.html` | O conteúdo da página: títulos, textos, listas, links. É onde + escrevo. |
| `app.css` | O estilo **só** do `app.html`. |
| `app.ts` | O "cérebro" do componente: liga o `app.html` c/ o `app.css` e guarda as informações (tipo listas do `@for`). |
| `app.config.ts` | Configurações do projeto td. Quase nunca mexe. |
| `app.routes.ts` | As **rotas**: qual página aparece em cada endereço (ex: `/sobre`). Site de 1 página só deixa vazio. |
| `app.spec.ts` | **Testes**: código q confere se o componente funciona. Por enquanto pode ignorar. |

**Dentro de `src`:**

| Arquivo | Pra q serve |
| --- | --- |
| `index.html` | A página "casca". Tem a tag `<app-root>`, onde o Angular encaixa o componente. Quase nunca mexe. |
| `main.ts` | O botão de ligar: 1º arquivo q roda. Ñ mexe. |
| `styles.css` | Estilo da página **toda** (ex: fonte e fundo do `body`). |

> **Importante:** `styles.css` vale p/ td o site. `app.css` vale só p/ o `app.html`.

**Fora do `src`** (a raiz do projeto):

| Arquivo/pasta | Pra q serve |
| --- | --- |
| `package.json` | Lista dos pacotes do projeto e dos comandos, tipo o `npm start`. |
| `node_modules` | Pasta c/ td os pacotes baixados. Enorme, ñ vai p/ o GitHub. Ñ mexe. |
| `angular.json` | Configurações do Angular. |
| `tsconfig...json` | Configurações do TypeScript. |
| `public` | Arquivos q vão do jeito q tão p/ o site, tipo o ícone da aba (`favicon.ico`). |
| `dist` | O site já traduzido pelo `ng build`. |
| `.gitignore` | Lista do q o Git ignora (tipo o `node_modules`). |
| `.vscode`, `.editorconfig`, `.prettierrc` | Configurações do VS Code e de como organizar o código. |

> No dia a dia, quase sempre mexo só em 3: `app.html`, `app.css` e `styles.css`.

---

## Terminal e Navegação

### Ver em qual pasta estou

```bash
pwd
```

Mostra o caminho completo da pasta onde o terminal está agora (vem do inglês *print working directory*, "mostrar a pasta de trabalho").

### Ver arquivos e pastas

```bash
dir
```

Lista os arquivos e pastas existentes no local atual. O comando `ls` faz a mesma coisa.

### Entrar em uma pasta

```bash
cd nome-da-pasta
```

Exemplo:

```bash
cd exerciciodeavaliacao
```

### Voltar para a pasta anterior

```bash
cd ..
```

Volta um nível na estrutura de pastas.

### Criar uma pasta nova

```bash
mkdir nome-da-pasta
```

Cria uma pasta nova no local onde o terminal está.

### Criar um arquivo novo

```bash
ni nome-do-arquivo.txt
```

Cria um arquivo vazio na pasta q vc tá (`ni` = *New Item*, "novo item"). Funciona no PowerShell, q é o terminal do Windows. No Git Bash é `touch nome-do-arquivo.txt`.

### Apagar um arquivo

```bash
del nome-do-arquivo.txt
```

Apaga o arquivo. Cuidado: ñ vai p/ lixeira, some de vez!

### Limpar a tela do terminal

```bash
cls
```

Limpa td q tá escrito na tela. Os arquivos ñ são apagados. O `clear` faz a msm coisa.

> **Truques do teclado no terminal**
>
> - **Tab**: começa a digitar o nome da pasta ou arquivo e aperta `Tab`, o terminal completa sozinho.
> - **Seta p/ cima ↑**: mostra os comandos q vc já usou, p/ ñ ter q escrever td de novo.
> - **Ctrl + C**: para um comando q travou ou tá demorando.

### Abrir a pasta atual no VS Code

```bash
code .
```

Abre no VS Code a pasta em que o terminal está atualmente.

### Criar um projeto Angular

```bash
ng new nome-do-projeto
```

Cria a pasta do projeto já c/ td do Angular dentro.

> **Importante:** 1º cria o projeto c/ `ng new` no terminal, dps entra na pasta (`cd nome-do-projeto`) e abre no VS Code (`code .`). Se abrir uma pasta vazia no VS Code antes, ela ñ vira Angular sozinha.

### Entrar no Firebase pelo terminal

```bash
firebase login
```

Abre o navegador p/ entrar c/ a conta do Google. Só precisa fazer 1 vez no computador.

> Se o terminal disser q ñ conhece o `firebase`, instala antes (1 vez só): `npm install -g firebase-tools`. O `-g` instala p/ td o computador, ñ só p/ aquele projeto.

### Pôr o app no ar c/ o Firebase

```bash
firebase deploy
```

Manda os arquivos do app p/ internet, e ele fica num endereço tipo `https://nome-do-projeto.web.app`. Td vez q mudar alguma coisa, roda de novo p/ atualizar.

> O terminal tem q estar dentro da pasta do projeto, onde tá o `firebase.json` (o arquivo q diz ao Firebase o q enviar).

> **Ñ confundir:** o `git push` manda p/ o **GitHub** (guarda o código). O `firebase deploy` manda p/ o **Firebase** (põe o app no ar). São 2 coisas diferentes!

---

## Ver o site no navegador

### Projeto só c/ HTML e CSS: Live Server

Clica c/ o botão direito no `index.html` e escolhe **Open with Live Server**, ou clica em **Go Live** lá embaixo no VS Code.

> **Importante:** o Live Server ñ funciona c/ Angular, pq o navegador ñ entende Angular sem a tradução.

### Projeto Angular: npm start

```bash
npm start
```

Roda o Angular e deixa o site no endereço `http://localhost:4200`. Dps aperta **o** e **Enter** q o site abre no navegador.

> Funciona em qqr terminal (CMD, PowerShell ou o do VS Code), mas o terminal tem q estar dentro da pasta do projeto. P/ parar: `Ctrl + C`.

---

## Git

O Git guarda o histórico das mudanças dos arquivos.

commit são "fotos" das atualizações. Cada vez que dá commit, ele fica com a ultima foto. Mas guarda todas as mudanças como uma espécie de histórico. fica tudo guardado no computador e se der push fica também no gitHub.

### Começar a usar o Git em uma pasta

```bash
git init
```

Transforma a pasta num **repositório** (pasta q o Git fica de olho). Só precisa fazer 1 vez por projeto.

### Copiar um projeto do GitHub para o computador

```bash
git clone endereço-do-repositório
```

Exemplo:

```bash
git clone https://github.com/usuario/nome-do-projeto.git
```

Baixa o projeto todo, c/ o histórico de commits. O endereço tá no botão verde **Code** do GitHub.

### Ver o que mudou

```bash
git status
```

Mostra os arquivos q foram modificados, criados e apagados.

### Preparar os arquivos para o commit

```bash
git add .
```

Separa os arquivos alterados p/ entrarem no próximo commit. 


Isso: `.` significa: "tudo desta pasta".

### Salvar um commit

```bash
git commit -m "mensagem explicando a mudança"
```

Cria o commit. O `-m` serve para escrever a atualização. 

### Enviar para o GitHub

```bash
git push
```

Envia commits do computador para o GitHub.

### Trazer as novidades do GitHub

```bash
git pull
```

É o contrário do `push`: traz p/ o computador os commits q tão no GitHub e vc ainda ñ tem (ex: qdo edita algo direto no site).

### Ver o histórico de commits

```bash
git log --oneline
```

Mostra os commits q já fiz, 1 por linha, do + novo p/ o + antigo. Sem o `--oneline` aparece + coisa (autor, data...).

> Se a lista for grande e o terminal "travar" c/ um `:` no final, aperta **q** p/ sair.

> **Resumo do dia a dia**
>
> ```bash
> git status
> git add .
> git commit -m "o que eu mudei"
> git push
> ```

---

## Markdown

Markdown é um jeito de deixar o texto formatado (tipo esse README) usando uns símbolos simples. Os arquivos terminam em `.md`.

### Títulos

```markdown
# Título grande
## Título médio
### Título pequeno
```

Qto + `#`, menor o título.

### Negrito e itálico

```markdown
**texto em negrito**
*texto em itálico*
```

### Listas

```markdown
- item com bolinha
- outro item

1. item numerado
2. outro item
```

### Código

````markdown
Um comando no meio da frase: `git status`

Um bloco de código:

```bash
git status
```
````

1 crase de cada lado (`` ` ``) é p/ pouco código. 3 crases é p/ um bloco. A palavra dps das crases (`bash`) diz qual é a linguagem, aí o VS Code colore.

### Tabela

```markdown
| Arquivo | Pra q serve |
| --- | --- |
| app.html | O conteúdo da página |
| app.css | O estilo do app.html |
```

Fica assim:

| Arquivo | Pra q serve |
| --- | --- |
| app.html | O conteúdo da página |
| app.css | O estilo do app.html |

- **1ª linha**: os títulos das colunas. Cada `|` separa uma coluna da outra.
- **2ª linha**: `| --- | --- |` avisa q ali começa a tabela. 1 `---` p/ cada coluna.
- **Dali p/ baixo**: cada linha é uma linha da tabela.

> **Regras:** td linha tem q ter o msm nº de colunas. Ñ precisa alinhar os `|`. Os quadrados ñ são escritos, o VS Code e o GitHub desenham sozinhos qdo vê formatado (`Ctrl + Shift + V`).

### Outras coisas úteis

```markdown
> Isto vira uma caixa de citação / observação

---  (linha separadora)

[texto do link](https://www.github.com)
```

### Link q pula p/ uma seção (sumário)

```markdown
- [Terminal e Navegação](#terminal-e-navegação)
- [TypeScript e Angular](#typescript-e-angular)
```

O link vai p/ um título `##` do msm arquivo. P/ escrever o q vai no `( )`:

1. Começa c/ `#`
2. Copia o título td em minúscula
3. Troca os espaços por `-`

> Os acentos ficam (`navegação`). Sinais tipo `?`, `!` e `:` saem. Se o link ñ pular, confere se tá igualzinho ao título.

> Criou uma seção nova c/ `##`? Coloca ela no sumário tb.

---

## HTML

HTML é o "esqueleto" da página: diz o q aparece (títulos, textos, listas, links...). Cada coisa fica dentro de uma **tag**, q abre `<tag>` e fecha `</tag>`.

### Comentário

```html
<!-- isto é um comentário, ñ aparece na página -->
```

### Títulos (h1 até h6)

```html
<h1>Título + importante</h1>
<h2>Subtítulo</h2>
<h6>Título - importante</h6>
```

O `h1` é o maior e + importante, o `h6` é o menor.

### Parágrafo

```html
<p>Olá! Sou um parágrafo</p>
```

### Formatação de texto

```html
<strong>negrito</strong>
<em>itálico</em>
<u>sublinhado</u>
texto <br> outra linha
```

- `strong` = negrito
- `em` = itálico
- `u` = sublinhado
- `br` = quebra de linha. Ñ precisa fechar!

> Dá p/ colocar uma tag dentro da outra: `<strong>Olá <em>Marisa</em></strong>` fica negrito e itálico ao msm tempo.

### Listas

```html
<!-- lista c/ bolinha -->
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
</ul>

<!-- lista numerada -->
<ol>
    <li>Item 1</li>
    <li>Item 2</li>
</ol>
```

- `ul` = *unordered list*, lista ñ ordenada (bolinha)
- `ol` = *ordered list*, lista ordenada (número)
- `li` = *list item*, cada item da lista

### Links

```html
<a href="https://www.google.com" target="_blank" rel="noopener noreferrer">Visitar Google</a>
```

- `href` = endereço p/ onde o link vai
- `target="_blank"` = abre numa aba nova
- `rel="noopener noreferrer"` = proteção p/ qdo abre em aba nova (sempre usar junto c/ o `_blank`)

### Link p/ voltar ao topo

```html
<header id="topo">...</header>

<a href="#topo">Voltar ao início</a>
```

O `#` + o `id` faz o link pular p/ aquela parte da msm página.

### Div

```html
<div class="main">
    <div class="esquerdo">...</div>
    <div class="direita">...</div>
</div>
```

`div` é uma "caixa" p/ agrupar coisas. Qdo uma div tá dentro da outra, a de fora é a **pai** e as de dentro são as **filhas**.

### Tags semânticas

São tags q já dizem pelo nome o q aquela parte é:

```html
<header>cabeçalho, sempre em cima</header>

<main>
    <section>uma parte do conteúdo</section>
    <section>outra parte</section>
</main>

<footer>rodapé, final da página</footer>
```

- `header` = cabeçalho
- `main` = conteúdo principal (só 1 por página)
- `section` = uma seção/parte do conteúdo
- `footer` = rodapé

### class e id

```html
<h1 class="titulo">Ludnice Machado</h1>
<header id="topo">...</header>
```

São "apelidos" p/ achar a tag no CSS (ou no link, no caso do `id`).

- `class` = pode repetir em várias tags
- `id` = único, só 1 tag na página pode ter

> O nome da `class` ñ pode começar c/ número (tipo `class="01"`), pq o CSS ñ consegue achar. Usa `class="caixa1"`.

### O head (configurações da página)

O q fica no `head` ñ aparece na tela, são informações p/ o navegador, o Google e o WhatsApp.

```html
<head>
    <meta charset="UTF-8">   <!-- deixa usar acentos e ç -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">   <!-- site certinho no cel -->
    <title>Ludnice | Criação de Sites</title>   <!-- texto da aba -->
    <meta name="description" content="Criação de sites em Portugal e no Brasil.">   <!-- texto q aparece no Google -->
    <link rel="icon" href="favicon.svg">        <!-- iconezinho da aba (favicon) -->
    <link rel="stylesheet" href="style.css">    <!-- liga o CSS -->
</head>
```

> Sem o `viewport`, no cel o site aparece minúsculo, como se fosse no computador.

### Prévia ao compartilhar (WhatsApp, Facebook...)

```html
<meta property="og:title" content="Precisa de um site? Eu faço!">
<meta property="og:description" content="Sites bonitos e modernos.">
<meta property="og:image" content="https://ludnice.pt/previa.jpg">
<meta property="og:url" content="https://ludnice.pt/">
```

É o "cartãozinho" c/ título, texto e imagem q aparece qdo manda o link.

> A imagem tem q ter o endereço completo, c/ `https://`, senão o WhatsApp ñ acha.

### Imagem

```html
<img src="imagens/servico-site.jpg" alt="Portátil a mostrar um site">
```

- `src` = onde tá a imagem
- `alt` = descrição da imagem, p/ qm usa leitor de tela e p/ qdo ela ñ carrega. Ñ precisa fechar!

### span

```html
<h1>Precisa de um site? <span class="destaque">Eu faço!</span></h1>
```

É tipo a `div`, mas p/ um pedacinho de texto, sem pular linha. Bom p/ pintar só uma parte de outra cor.

### Menu (nav)

```html
<nav class="menu">
    <a href="#sobre">Sobre</a>
    <a href="#precos">Preços</a>
</nav>
```

`nav` = tag semântica do menu. Cada link pula p/ seção c/ aquele `id`.

### Botão

```html
<button id="botao-menu" aria-label="Abrir menu">☰</button>
```

`aria-label` = descreve o botão p/ qm usa leitor de tela, qdo ele só tem um símbolo.

### Pergunta q abre e fecha (details)

```html
<details>
    <summary>O site funciona no telemóvel?</summary>
    <p>Sim! Funciona no cel e no computador.</p>
</details>
```

- `summary` = o q aparece sempre (a pergunta)
- o resto só aparece qdo clica. Ñ precisa de JavaScript!

### Lista de termos (dl)

```html
<dl>
    <dt>Domínio</dt>
    <dd>Pode demorar até 48 horas.</dd>
</dl>
```

- `dl` = a lista
- `dt` = o termo (o título)
- `dd` = a explicação dele

### Formulário

```html
<form id="formulario">
    <label for="campo-nome">O seu nome</label>
    <input type="text" id="campo-nome" placeholder="Ex.: Maria" required>

    <label for="campo-tipo">Tipo de site</label>
    <select id="campo-tipo">
        <option>Site institucional</option>
        <option>Landing page</option>
    </select>

    <label for="campo-ideia">A sua ideia</label>
    <textarea id="campo-ideia" rows="4"></textarea>

    <button type="submit">Enviar</button>
</form>
```

- `form` = o formulário td
- `label` = o texto q explica o campo. O `for` liga ele ao campo c/ o msm `id`
- `input` = campo de 1 linha. Ñ precisa fechar!
- `placeholder` = texto clarinho de exemplo, some qdo a pessoa escreve
- `required` = obrigatório, o navegador ñ deixa enviar vazio
- `select` + `option` = caixinha de escolher
- `textarea` = caixa grande, p/ várias linhas (`rows` = qtas linhas)
- `type="submit"` = o botão q envia o formulário

### Foto c/ legenda (figure)

```html
<figure>
    <img src="imagens/bebe-chao.jpg" alt="Bebê deitado num tapete">
    <figcaption>Bebê brincando livre no chão.</figcaption>
</figure>
```

- `figure` = "moldura" q junta a foto e a legenda
- `figcaption` = a legenda, o textinho embaixo da foto

### Cartão (article)

```html
<article>
    <h3>Emmi Pikler</h3>
    <p>Pediatra húngara...</p>
</article>
```

`article` = tag semântica p/ um bloco q faz sentido sozinho, tipo um cartão ou uma notícia.

### Nome de livro (cite)

```html
<li>FALK, Judit. <cite>Abordagem Pikler: educação infantil</cite>. 2016.</li>
```

`cite` = marca o título de uma obra (livro, filme...). Aparece em itálico.

### Fonte do Google Fonts

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@800&display=swap">
```

Vai no `head` e traz a fonte do site do Google Fonts. Dps usa no CSS normal: `font-family: "Baloo 2";`.

> Outro jeito é baixar a fonte p/ pasta do site e usar o `@font-face` (ver no CSS). Aí o site ñ depende do Google.

### Virar app no cel (PWA): o manifest

O `manifest.json` é a "identidade" do app: nome, ícones e cores.

```json
{
  "name": "Meu Treino",
  "short_name": "Meu Treino",
  "start_url": "./index.html",
  "display": "standalone",
  "background_color": "#e8f1fc",
  "theme_color": "#1f6fd1",
  "icons": [
    { "src": "icones/icone-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icones/icone-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

- `name` = nome do app. `short_name` = nome curto, embaixo do ícone
- `start_url` = qual página abre 1º
- `display: "standalone"` = abre sem a barra do navegador, parece app
- `theme_color` = cor da barrinha lá de cima do cel
- `icons` = os ícones, em 2 tamanhos (192 e 512)

No `head` do HTML:

```html
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="icones/icone-192.png">   <!-- ícone p/ iPhone -->
```

### Virar app no cel (PWA): o ajudante

O cel só deixa instalar se o site tiver um "ajudante" (o **service worker**), num arquivo `sw.js`. Ele trabalha por trás e guarda uma cópia do site, p/ abrir + rápido e funcionar sem internet.

No `script.js`, liga o ajudante:

```javascript
if ("serviceWorker" in navigator) {        // o navegador conhece o ajudante?
    navigator.serviceWorker.register("sw.js");   // liga o sw.js
}
```

> O `sw.js` é + complicado, normalmente eu copio um pronto e só troco a lista de arquivos.

> **No Angular é + fácil:** no terminal, dentro da pasta do projeto, `ng add @angular/pwa`. Ele cria o manifest, os ícones e o ajudante sozinho.

> Só dá p/ instalar c/ o site no ar (c/ `https://`), ou no `localhost`.

---

## CSS

CSS é a "roupa" da página: cores, tamanhos, espaços, posição...

### Comentário

```css
/* isto é um comentário no CSS */
```

### Como escreve

```css
seletor {
    propriedade: valor;
}
```

O **seletor** diz QUEM vai mudar, a **propriedade** diz O Q muda e o **valor** diz COMO fica. Td linha termina c/ `;`.

### Seletores

```css
h1 { }           /* td h1 da página */
.titulo { }      /* qm tem class="titulo" (c/ ponto) */
#topo { }        /* qm tem id="topo" (c/ #) */
footer p { }     /* só os p q tão dentro do footer */
h1, h2, p { }    /* vários de uma vez, separados por vírgula */
```

### Cores

```css
color: white;                          /* cor da letra */
background-color: rgb(8, 150, 197);    /* cor do fundo */
background-color: rgba(38, 17, 147, 0.75);
```

- `rgb` = mistura de vermelho, verde e azul (de 0 a 255)
- `rgba` = igual, mas o último nº é a transparência (0 = invisível, 1 = normal)

### Texto

```css
text-align: center;               /* centraliza */
font-size: 20px;                  /* tamanho da letra */
font-family: Arial, sans-serif;   /* tipo da letra */
text-decoration: none;            /* tira o sublinhado (bom p/ links) */
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);  /* sombra na letra */
```

### Espaços

```css
padding: 20px;       /* espaço p/ DENTRO da caixa */
margin: 20px;        /* espaço p/ FORA da caixa */
margin: 20px auto;   /* 20px em cima e embaixo + centraliza na horizontal */
```

> `padding: 10px 20px;` = 10px em cima e embaixo, 20px dos lados.

### Caixa (bordas, sombra, tamanho)

```css
border-radius: 15px;                      /* arredonda os cantos */
border-top: 3px solid rgb(55, 23, 218);   /* linha só em cima */
box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);  /* sombra em volta da caixa */
max-width: 700px;       /* largura máxima */
width: fit-content;     /* largura do tamanho do conteúdo */
min-height: 15vh;       /* altura mínima */
```

`vh` = % da altura da tela. `100vh` = a tela inteira, `15vh` = 15% dela.

### display

```css
display: block;          /* ocupa a linha toda */
display: inline-block;   /* fica na linha, mas aceita largura */
```

### Imagem de fundo

```css
background-image: url("assets/fundo.jpeg");   /* qual imagem */
background-size: cover;                       /* cobre a tela td */
background-position: center;                  /* centraliza */
background-repeat: no-repeat;                 /* ñ repete a imagem */
```

### Efeito ao passar o mouse (hover)

```css
.botao-topo {
    cursor: pointer;     /* mãozinha */
    transition: 0.3s;    /* muda devagar, em 0.3 segundos */
}

.botao-topo:hover {
    background-color: rgba(38, 17, 147, 0.75);
    color: white;
}
```

O `:hover` só vale qdo o mouse tá em cima.

### Animação

```css
/* 1º cria a animação e dá um nome */
@keyframes aparecer {
    from {
        opacity: 0;                    /* começa invisível */
        transform: translateY(-50px);  /* começa + p/ cima */
    }
    to {
        opacity: 1;                    /* fica visível */
        transform: translateY(0);      /* volta p/ o lugar */
    }
}

/* 2º usa a animação */
.titulo {
    animation: aparecer 2s ease;   /* nome, tempo, jeito */
}
```

- `from` = como começa
- `to` = como termina

### Cor c/ #

```css
color: #d9f07a;   /* verde-limão */
```

Outro jeito de escrever cor, c/ `#` + 6 letras/nºs. O VS Code mostra um quadradinho c/ a cor do lado.

### Variáveis de cor (:root)

```css
/* guarda as cores lá em cima, c/ um nome */
:root {
    --cor-principal: #d9f07a;
    --cor-fundo: #13202e;
}

/* usa a cor pelo nome c/ o var() */
body {
    background: var(--cor-fundo);
}

h2 {
    color: var(--cor-principal);
}
```

O nome tem q começar c/ `--`. Se quiser mudar a cor do site td, é só mudar no `:root`.

### Ajustes gerais (o *)

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;   /* rola devagar qdo clica no menu */
}
```

- `*` = td as tags da página
- `margin: 0` e `padding: 0` = tira os espaços q o navegador coloca sozinho
- `box-sizing: border-box` = o `padding` e a borda ficam **dentro** da largura, ñ aumentam a caixa

> Costuma ir lá no começo do CSS.

### Fonte baixada (@font-face)

```css
/* ensina a fonte nova p/ o navegador */
@font-face {
    font-family: "DM Sans";                      /* nome q vou usar */
    src: url("fontes/dm-sans.woff2") format("woff2");   /* onde tá o arquivo */
}

/* usa a fonte */
body {
    font-family: "DM Sans", Arial, sans-serif;
}
```

O arquivo da fonte fica na pasta do site. As fontes dps da `,` são reserva, se a 1ª ñ carregar.

### Medidas: rem e line-height

```css
font-size: 1.3rem;   /* 1rem = tamanho normal da letra (16px). 2rem = o dobro */
line-height: 1.6;    /* espaço entre as linhas do texto */
```

> O `rem` é melhor q `px` p/ letra, pq respeita qdo a pessoa aumenta a letra no cel.

### Flex (lado a lado)

```css
.menu {
    display: flex;              /* coloca os filhos lado a lado */
    justify-content: center;    /* centraliza na horizontal */
    align-items: center;        /* centraliza na vertical */
    flex-wrap: wrap;            /* se ñ couber, passa p/ linha de baixo */
    gap: 1rem;                  /* espaço entre eles */
}
```

- `justify-content: space-between` = 1 na ponta esquerda e outro na direita

> O `display: flex` vai na caixa **pai**, e quem fica lado a lado são as **filhas**.

### Grid (colunas)

```css
.cartoes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem;
}
```

Cria colunas sozinho: cada uma c/ no mínimo 220px. Se a tela for pequena (cel), fica tipo 1 embaixo da outra.

### Posição (position) e z-index

```css
.cabecalho {
    position: sticky;   /* gruda no topo qdo rola a página */
    top: 0;
    z-index: 10;        /* fica por cima das outras coisas */
}
```

- `sticky` = gruda qdo chega no topo
- `fixed` = fica parado na tela, msm rolando
- `z-index` = qual fica na frente. Nº maior = + na frente. `-1` = vai p/ trás de td

### Enfeite c/ ::before

```css
/* tracinho verde em cima de cada h2 */
.secao h2::before {
    content: "";           /* obrigatório, msm vazio */
    display: block;
    width: 50px;
    height: 5px;
    background: var(--cor-principal);
}
```

`::before` cria uma "camada" extra antes do conteúdo da tag, sem mexer no HTML. Tem tb o `::after`, depois.

### Esconder: display none

```css
.botao-menu {
    display: none;   /* some da página */
}
```

### Versão do cel (@media)

```css
@media (max-width: 600px) {
    /* td aqui dentro só vale qdo a tela tem até 600px (cel) */
    .botao-menu {
        display: block;   /* no cel o ☰ aparece */
    }
}
```

> O `@media` fica lá no final do CSS, p/ ganhar das regras de cima.

### Flex 1 embaixo do outro

```css
.cartao {
    display: flex;
    flex-direction: column;   /* em vez de lado a lado, fica 1 embaixo do outro */
}
```

### Grid c/ nº certo de colunas

```css
.fases {
    display: grid;
    grid-template-columns: repeat(4, 1fr);   /* 4 colunas iguais */
}

.brincar {
    grid-template-columns: 1fr 2fr;   /* 2 colunas: a 2ª é o dobro da 1ª */
}

.fases h2 {
    grid-column: 1 / -1;   /* esse ocupa a linha td, de ponta a ponta */
}
```

`fr` = pedaço do espaço q sobra. `1fr 2fr` = divide em 3 pedaços, 1 p/ 1ª coluna e 2 p/ 2ª.

> No cel, troca no `@media` p/ `grid-template-columns: 1fr;`, aí fica 1 coluna só.

### Cor da bolinha da lista (::marker)

```css
li::marker {
    color: rgb(190, 100, 70);   /* pinta só a bolinha, ñ o texto */
}
```

### Texto td em maiúscula

```css
text-transform: uppercase;
```

Ñ precisa escrever em maiúscula no HTML, o CSS muda sozinho.

> No Angular, o `styles.css` vale p/ página td e o `app.css` só p/ o `app.html`.

---

## JavaScript

JavaScript é o q dá ação p/ página. O arquivo termina em `.js` e é ligado no final do `body`:

```html
<script src="script.js"></script>
```

> Fica no final do `body` p/ página carregar 1º e o script rodar dps.

Outro jeito é colocar no `head` c/ o `defer`:

```html
<script src="script.js" defer></script>
```

`defer` = "espera a página td carregar antes de rodar o script". Faz o msm q colocar no final do `body`.

### Console

É uma parte do navegador onde aparecem as mensagens do `console.log()` e os erros do código. P/ abrir: **F12** e clica na aba **Console**, ou `Ctrl + Shift + J` q já abre direto nele.

```javascript
console.log("Olá");   // mostra "Olá" no Console
```

### Comentário

```javascript
// comentário de 1 linha
/* comentário de
   várias linhas */
```

### Variáveis

Variável é um espaço p/ guardar um valor.

```javascript
let nome = "Ludnice";   // texto vai c/ aspas
let idade = 36;         // nº vai sem aspas
let estudando = true;   // true (verdadeiro) ou false (falso)
```

- `let` = cria a variável
- `=` = guarda o valor dentro dela

### Juntar textos

```javascript
console.log("Olá, meu nome é " + nome + " e tenho " + idade + " anos.");
```

O `+` junta os textos c/ as variáveis. Atenção c/ os espaços dentro das aspas!

### Comparações

| Sinal | Quer dizer |
| --- | --- |
| `>` | maior q |
| `<` | menor q |
| `>=` | maior ou igual |
| `<=` | menor ou igual |
| `===` | igual |
| `!==` | diferente |

### if / else (decisões)

```javascript
if (idade >= 18) {
    console.log("maior de idade");
} else {
    console.log("menor de idade");
}
```

Se o q tá no `( )` for verdade, roda o 1º `{ }`. Se ñ, roda o do `else`.

### else if (várias opções)

```javascript
if (idade < 12) {
    console.log("criança");
} else if (idade < 18) {
    console.log("adolescente");
} else if (idade < 60) {
    console.log("adulta");
} else {
    console.log("idosa");
}
```

Testa de cima p/ baixo e para no 1º q for verdade. O `else` é qdo nenhum deu certo.

### Funções

Função é um bloco de código c/ nome. Escreve 1 vez e usa qtas vezes quiser.

```javascript
// cria a função
function saudar(pessoa) {
    console.log("Olá, " + pessoa + "!");
}

// chama a função (manda rodar)
saudar("Ludnice");
saudar("Maria");
saudar(nome);   // tb dá p/ mandar uma variável
```

- `function` = cria a função
- `pessoa` = **parâmetro**, recebe o valor q vai no `( )` qdo chama a função
- O q tá no `{ }` só roda qdo a função é chamada

### Mudar o texto da página

```html
<p id="mensagem"></p>
```

```javascript
document.getElementById("mensagem").textContent = "Olá, meu nome é " + nome;
```

- `document` = a página
- `getElementById("mensagem")` = pega a tag c/ `id="mensagem"`
- `textContent` = o texto q fica dentro dela

### Botão q faz algo qdo clica

```html
<button id="botao">Clique aqui</button>
```

```javascript
function mudarTexto() {
    document.getElementById("mensagem").textContent = "Vc clicou no botão!";
}

document.getElementById("botao").addEventListener("click", mudarTexto);
```

`addEventListener` = fica "escutando". Qdo der `"click"` no botão, roda a função `mudarTexto`.

> Na última linha a função vai **sem** `()`. C/ `()` ela roda na hr, antes do clique.

### Arrays (listas)

Array é uma lista de valores numa variável só.

```javascript
let frutas = ["maçã", "banana", "uva", "laranja"];

console.log(frutas[0]);       // maçã
console.log(frutas[2]);       // uva
console.log(frutas.length);   // 4 (qtos itens tem)
```

> A contagem começa do **0**! O 1º item é o `[0]`.

### Laço for...of (repetição)

Repete o msm código p/ cada item do array.

```javascript
for (let fruta of frutas) {
    console.log("Eu gosto de " + fruta);
}
```

Lê assim: "p/ cada `fruta` da lista `frutas`, faz o q tá no `{ }`". A cada volta, `fruta` guarda um item diferente.

### Mostrar a lista na página

```html
<ul id="lista-frutas"></ul>
```

```javascript
let lista = document.getElementById("lista-frutas");   // pega a ul vazia

for (let fruta of frutas) {
    let item = document.createElement("li");   // cria um li (ainda fora da página)
    item.textContent = fruta;                  // coloca o nome da fruta nele
    lista.appendChild(item);                   // põe o li dentro da ul, agora aparece!
}
```

### const

```javascript
const numeroWhatsapp = "351912345678";
```

Igual ao `let`, mas o valor ñ muda nunca. Usa `const` p/ o q é fixo e `let` p/ o q vai mudar.

### Função sem nome (direto no clique)

```javascript
botaoMenu.addEventListener("click", function () {
    console.log("clicou!");
});
```

Em vez de criar a função antes c/ nome, escreve ela direto ali dentro. Bom qdo ela só é usada naquele lugar.

### Pegar várias tags (querySelectorAll + forEach)

```javascript
const cartoes = document.querySelectorAll(".cartao");   // pega td q tem class="cartao"

cartoes.forEach(function (cartao) {
    console.log(cartao);   // roda 1 vez p/ cada cartão
});
```

- `querySelectorAll` = pega td as tags iguais. Usa o msm jeito do CSS: `.` p/ class, `#` p/ id
- `forEach` = "p/ cada um", faz o msm q o `for...of`

> O `getElementById` pega só 1 tag (pelo id). O `querySelectorAll` pega várias.

### Colocar e tirar class (classList)

```javascript
menu.classList.add("aberto");        // coloca a class
menu.classList.remove("aberto");     // tira a class
menu.classList.toggle("aberto");     // se ñ tem, coloca. Se tem, tira
menu.classList.contains("aberto");   // pergunta se tem (true ou false)
```

O JS só troca a class, e quem muda o visual é o CSS:

```css
.menu { display: none; }          /* fechado */
.menu.aberto { display: flex; }   /* c/ a class "aberto", aparece */
```

> É assim q funciona o menu ☰ do cel e os cartões q abrem e fecham.

### Menu ☰ q abre e fecha

```javascript
botaoMenu.addEventListener("click", function () {
    menu.classList.toggle("aberto");

    if (menu.classList.contains("aberto")) {
        botaoMenu.textContent = "✕";   // aberto: mostra o X p/ fechar
    } else {
        botaoMenu.textContent = "☰";   // fechado: volta o ☰
    }
});
```

### Formulário: pegar o q a pessoa escreveu

```javascript
formulario.addEventListener("submit", function (evento) {
    evento.preventDefault();   // ñ deixa a página recarregar

    const nome = document.getElementById("campo-nome").value;   // o q escreveu no campo
    console.log(nome);
});
```

- `"submit"` = qdo clica no botão de enviar do formulário
- `preventDefault()` = o formulário recarrega a página sozinho, isso impede
- `.value` = o q a pessoa escreveu ou escolheu no campo

### Mandar p/ o WhatsApp

```javascript
let mensagem = "Olá, Ludnice! O meu nome é " + nome + ".\n";
const link = "https://wa.me/" + numeroWhatsapp + "?text=" + encodeURIComponent(mensagem);
window.open(link, "_blank", "noopener");
```

- `\n` = pula linha dentro do texto
- `encodeURIComponent` = arruma os espaços e acentos p/ poderem ir dentro de um link
- `window.open` = abre o link numa aba nova (`_blank`)

> O nº do WhatsApp vai só c/ nºs, sem espaço e sem `+`, c/ o código do país na frente (351 = Portugal, 55 = Brasil).

### Botão q só aparece dps de rolar

```javascript
window.addEventListener("scroll", function () {
    if (window.scrollY > 400) {
        botaoTopo.classList.add("visivel");     // desceu bastante: aparece
    } else {
        botaoTopo.classList.remove("visivel");  // perto do topo: some
    }
});
```

- `"scroll"` = toda vez q a pessoa rola a página
- `window.scrollY` = qtos pixels a página já desceu

### Guardar informação na tag (data-)

```html
<button class="botao-pais" data-pais="br">Brasil</button>
```

```javascript
console.log(botao.dataset.pais);   // mostra "br"
```

Dá p/ inventar um atributo c/ `data-` + um nome. No JS, lê c/ `.dataset.` + o nome.

### Ano automático

```html
<p>© <span id="ano"></span> Ludnice</p>
```

```javascript
document.getElementById("ano").textContent = new Date().getFullYear();
```

`new Date().getFullYear()` = pega o ano de hj. Assim ñ precisa mudar o rodapé td ano.

### Subir suave até o topo

```javascript
botaoTopo.addEventListener("click", function () {
    window.scrollTo({ top: 0, behavior: "smooth" });
});
```

- `scrollTo` = rola a página até um lugar
- `top: 0` = lá em cima
- `behavior: "smooth"` = devagar, sem pular

### Objeto (a ficha)

Se a variável é 1 caixinha, o **objeto** é uma **ficha**: guarda várias informações sobre a msm coisa, cada uma c/ um nome.

```javascript
let animal = { emoji: "🐻", nome: "URSO", letra: "U" };

console.log(animal.nome);    // URSO
console.log(animal.emoji);   // 🐻
```

- Fica entre `{ }`
- Cada informação é `nome: valor`, separadas por vírgula
- P/ pegar uma, usa `.` + o nome dela

### Lista de fichas (array de objetos)

```javascript
let animais = [
    { emoji: "🐻", nome: "URSO", letra: "U" },
    { emoji: "🐒", nome: "MACACO", letra: "M" }
];

console.log(animais[1].nome);   // MACACO
```

1º escolhe o andar (`[1]`), dps a informação da ficha (`.nome`).

> É assim q o jogo das letras guarda os animais e o ranking (`{ nome: "Ana", pontos: 8 }`).

### return (a função devolve um valor)

```javascript
function somar(a, b) {
    return a + b;   // devolve o resultado
}

let total = somar(2, 3);   // total fica c/ 5
```

- `return` = a função entrega o resultado p/ qm chamou
- Dps do `return` a função para, o q tá embaixo ñ roda

Por isso dá p/ usar `return;` sozinho p/ parar a função no meio:

```javascript
if (nome === "") {
    console.log("Escreva seu nome primeiro");
    return;   // para aqui, ñ salva nada
}
```

### Mexer na lista

```javascript
let letras = ["A", "B"];

letras.push("C");          // põe no final: ["A", "B", "C"]
letras.pop();              // tira o último: ["A", "B"]
letras.includes("A");      // tem "A"? true
letras.indexOf("B");       // em q andar tá o "B"? 1
letras.slice(0, 5);        // cópia só do andar 0 até o 4 (os 5 primeiros)
letras.slice();            // cópia da lista td
```

- `push` = põe no final
- `pop` = tira o último (é o "Apagar" do jogo)
- `includes` = pergunta se tem (`true` ou `false`)
- `indexOf` = diz o andar. Se ñ tem, dá `-1`
- `slice` = faz uma cópia, a lista de antes ñ muda

### Ordenar a lista (sort)

```javascript
ranking.sort(function (a, b) {
    return b.pontos - a.pontos;   // qm tem + pontos fica 1º
});
```

`sort` = coloca em ordem. `b - a` = do maior p/ o menor. `a - b` = do menor p/ o maior.

### Mexer no texto

```javascript
let nome = "  Ana  ";
nome.trim();                        // "Ana" (tira os espaços do começo e do fim)

"MA__CO".replace("_", "C");         // "MAC_CO" (troca só o 1º q achar)
"MACACO".includes("_");             // tem "_"? false
"URSO".split("");                   // ["U", "R", "S", "O"] (texto vira lista)
["U", "R", "S", "O"].join(" ");     // "U R S O" (lista vira texto)
```

- `trim` = tira os espaços das pontas
- `replace` = troca um pedaço por outro
- `includes` = pergunta se tem aquele pedaço
- `split("")` = separa letra por letra numa lista
- `join(" ")` = junta a lista num texto, c/ espaço no meio

> No jogo, `split("").join(" ")` faz o "MA__CO" virar "M A _ _ C O", c/ espaço entre as letras.

### Sortear um nº

```javascript
let sorteado = Math.floor(Math.random() * 4);   // 0, 1, 2 ou 3
```

- `Math.random()` = nº quebrado aleatório, de 0 até quase 1
- `* 4` = vai de 0 até quase 4
- `Math.floor` = tira a vírgula (arredonda p/ baixo)

> É o q o jogo usa p/ misturar as letras e os animais.

### Cronômetro (setInterval)

```javascript
let tempoRestante = 10;

function contarTempo() {
    tempoRestante = tempoRestante - 1;
    console.log("Tempo: " + tempoRestante);

    if (tempoRestante === 0) {
        clearInterval(cronometro);   // acabou: para o cronômetro
    }
}

let cronometro = setInterval(contarTempo, 1000);   // roda contarTempo a cada 1 seg
```

- `setInterval` = roda a função **várias vezes**, sempre no msm tempo
- `1000` = o tempo é em milissegundos. 1000 = 1 seg
- `clearInterval(cronometro)` = para de repetir. Por isso guarda o `setInterval` numa variável, p/ dps saber qual parar

> A função vai **sem** `()`, igual no `addEventListener`.

### Esperar um pouco (setTimeout)

```javascript
let esperaProximo = setTimeout(proximaPergunta, 2000);   // espera 2 seg e roda 1 vez
```

- `setTimeout` = espera o tempo e roda a função **1 vez só**
- `clearTimeout(esperaProximo)` = cancela antes de rodar

> No jogo, o **Pausar** usa os 2: `clearInterval` p/ o tempo e `clearTimeout` p/ ñ pular p/ próxima pergunta.

### onclick (outro jeito de fazer o clique)

```javascript
botao.onclick = recomecar;   // qdo clicar, roda a função recomecar
```

Faz o msm q o `addEventListener("click", recomecar)`, mas é + curto.

> Se a função precisa de um valor, coloca ela dentro de outra:
>
> ```javascript
> botao.onclick = function () {
>     escolherLetra("A");
> };
> ```

### Esconder e mostrar (hidden)

```javascript
botao.hidden = true;    // esconde
botao.hidden = false;   // mostra
```

É o jeito + fácil de fazer um botão sumir e aparecer, sem precisar de CSS.

> No jogo, o botão **Pausar** fica escondido até começar a jogar.

### Perguntar "Tem certeza?" (confirm)

```javascript
let confirmou = confirm("Tem certeza que quer zerar o ranking?");

if (confirmou === true) {
    localStorage.removeItem("rankingJogoDasLetras");   // só apaga se clicou em OK
}
```

Abre uma janelinha c/ **OK** e **Cancelar**.

- clicou em OK = `true`
- clicou em Cancelar = `false`

> Bom p/ antes de apagar alguma coisa.

### Repetir enquanto for verdade (while)

```javascript
let tamanhoLetra = 30;

while (tamanhoLetra > 12) {
    tamanhoLetra = tamanhoLetra - 1;   // diminui 1 a cada volta
}
```

Lê assim: "enquanto o q tá no `( )` for verdade, repete o q tá no `{ }`".

- O `for` é qdo sabe qtas vezes vai repetir
- O `while` é qdo ñ sabe, só sabe qdo tem q parar

> **Cuidado:** algo dentro do `{ }` tem q mudar, senão nunca para e a página trava!

> No jogo, o `while` diminui a letra do nome do animal até ele caber na linha.

### if curto (? :)

```javascript
let titulo = modoCadastro ? "Criar conta" : "Entrar";
```

Lê assim: "`modoCadastro` é verdade? Se sim, `"Criar conta"`. Se ñ, `"Entrar"`".

- `?` = "se for verdade"
- `:` = "se ñ"

É o msm q:

```javascript
let titulo;
if (modoCadastro) {
    titulo = "Criar conta";
} else {
    titulo = "Entrar";
}
```

> Bom p/ escolher entre 2 coisas numa linha só. No Angular, funciona dentro das `{{ }}`: `<h2>{{ modoCadastro() ? 'Criar conta' : 'Entrar' }}</h2>`

### O contrário (!)

```javascript
let estudando = true;

!estudando;               // false (o contrário de true)
estudando = !estudando;   // troca: se era true vira false, se era false vira true
```

O `!` vira o contrário: `true` vira `false` e `false` vira `true`.

> No salão, o botão "Entrar / Criar conta" usa isso p/ trocar de um p/ outro a cada clique.

### E (&&) e OU (||)

Servem p/ juntar 2 perguntas num `if` só.

```javascript
// || = OU: basta 1 ser verdade
if (podeResponder === false || emPausa === true) {
    return;   // ñ pode responder OU tá pausado: ignora o clique
}

// && = E: as 2 têm q ser verdade
if (idade >= 18 && estudando === true) {
    console.log("adulta e estudando");
}
```

| Sinal | Lê assim | Qdo dá verdade |
| --- | --- | --- |
| `&&` | E | só se as 2 forem verdade |
| `\|\|` | OU | se pelo menos 1 for verdade |

> O `|` é a tecla da barra em pé. No teclado PT, fica junto c/ o `\`, à esquerda do `1` (c/ `Shift`).

### null (nada)

```javascript
let musica = null;   // começa sem nada dentro

if (musica !== null) {
    console.log("já tem música");
}
```

`null` = "ñ tem nada aqui", de propósito. Usa qdo a variável vai ganhar um valor só dps.

> Parecido c/ o `undefined`, mas o `undefined` é qdo ninguém colocou nada, e o `null` é qdo **eu** coloquei "nada".

### Música de fundo

```javascript
let musica = new Audio("sons/musica.mp3");   // prepara a música

musica.loop = true;    // repete sem parar
musica.volume = 0.3;   // volume: 0 = mudo, 1 = máximo

musica.play();    // toca
musica.pause();   // pausa
```

> O navegador **ñ deixa** a música tocar sozinha qdo a página abre. Tem q ser dps de um clique, por isso o `play()` vai dentro da função do botão **Iniciar**.

> No jogo, dps eu troquei p/ outro jeito, o **Web Audio**, mas ele é bem + complicado. P/ começar, o `new Audio` é suficiente.

### Pausar qdo a pessoa sai da página

```javascript
document.addEventListener("visibilitychange", function () {
    if (document.hidden) {
        musica.pause();   // saiu da aba ou minimizou: pausa
    } else {
        musica.play();    // voltou: toca de novo
    }
});
```

- `"visibilitychange"` = acontece qdo a página some ou aparece (trocou de aba, minimizou, bloqueou o cel...)
- `document.hidden` = `true` se a página tá escondida

### localStorage (guardar no navegador)

É uma "gaveta" do navegador q guarda informação c/ um nome (a **chave**). Ñ some qdo recarrega a página nem qdo fecha o navegador.

```javascript
localStorage.setItem("nome", "Ludnice");   // guarda "Ludnice" na gaveta "nome"

let nome = localStorage.getItem("nome");   // pega o q tá na gaveta "nome"

localStorage.removeItem("nome");           // esvazia a gaveta "nome"
```

- `setItem` = guarda
- `getItem` = pega. Se a gaveta tá vazia, vem `null` (nada)
- `removeItem` = apaga

> **Atenção:** os dados ficam só **neste navegador, neste aparelho**. Se abrir o site no cel, ñ tem nada lá.

### Guardar lista no localStorage (JSON)

O localStorage só guarda **texto**. P/ guardar um array, tem q transformar em texto antes:

```javascript
let aulas = ["Matemática", "Português"];

localStorage.setItem("aulas", JSON.stringify(aulas));        // array vira texto e guarda

let aulasSalvas = JSON.parse(localStorage.getItem("aulas")); // texto volta a ser array
```

- `JSON.stringify` = transforma o array em texto
- `JSON.parse` = transforma o texto de volta em array

> **P/ ver a gaveta:** `F12`, aba **Application** (Aplicativo) e dps **Local Storage**. Lá aparece td q tá guardado.

### Salvar no Firebase (Firestore)

O Firestore é organizado em **coleções** (tipo pastas) c/ **documentos** dentro (as fichas).

```javascript
bd.collection("notas").doc("maria").set({ texto: "Treinou bem hj" })
    .then(function () {
        alert("Guardado!");               // deu certo
    })
    .catch(function (erro) {
        alert("Ñ deu p/ guardar.");       // deu erro (ex: sem internet)
    });
```

- `bd` = a base de dados (foi criada no arquivo q liga o app ao Firebase)
- `collection("notas")` = a pasta "notas"
- `doc("maria")` = a ficha "maria" dentro dela
- `set({ ... })` = guarda o objeto nessa ficha. Se já tinha, troca

### Ler do Firebase

```javascript
bd.collection("notas").doc("maria").get()
    .then(function (documento) {
        if (documento.exists) {                       // a ficha existe?
            console.log(documento.data().texto);      // .data() = o q tá na ficha
        }
    });
```

- `get()` = vai buscar a ficha
- `.then` = "qdo chegar, faz isso"
- `.catch` = "se der erro, faz isso"

> **Pq o `.then`?** Guardar e buscar na internet demora um pouquinho. O `.then` espera a resposta chegar, e só dps roda o q tá dentro. Igual o `setTimeout`, q tb roda dps.

> P/ usar, precisa criar o projeto no site do Firebase e colocar no `index.html` os `<script>` do Firebase, antes do `script.js`.

### Login do Firebase: criar conta, entrar e sair

```javascript
// criar conta nova
auth.createUserWithEmailAndPassword(email, senha);

// entrar
auth.signInWithEmailAndPassword(email, senha)
    .then(function () {
        alert("Entrou!");
    })
    .catch(function () {
        alert("E-mail ou senha errados.");
    });

// sair
auth.signOut();
```

- `auth` = o login do Firebase (foi criado no arquivo q liga o app ao Firebase)
- O Firebase guarda as senhas sozinho, de um jeito seguro. Eu ñ preciso guardar senha nenhuma

> A senha tem q ter no mínimo 6 letras/nºs, senão o Firebase ñ aceita.

### Lembrar qm já entrou

```javascript
auth.onAuthStateChanged(function (pessoa) {
    if (pessoa) {
        console.log("Já tá logado");   // mostra o app
    } else {
        console.log("Ninguém entrou");  // mostra a tela de login
    }
});
```

O Firebase lembra sozinho qm entrou, msm fechando o app. O `onAuthStateChanged` avisa, ao abrir a página, se tem alguém logado.

- `pessoa` = qm tá logado. Se ninguém tá, vem `null` (nada), e aí cai no `else`

---

## TypeScript e Angular

O Angular usa **TypeScript** (arquivos `.ts`), q é o JavaScript c/ + regras. Por enquanto só vi o arquivo q liga as peças.

### O componente (app.ts)

```typescript
import { Component } from '@angular/core';   // traz o Component do Angular

@Component({
  selector: 'app-root',      // nome da tag q mostra esse componente
  templateUrl: './app.html', // qual HTML ele usa
  styleUrl: './app.css'      // qual CSS ele usa
})
export class App {           // export = deixa outros arquivos usarem
}
```

**Componente** = um pedaço da página c/ o HTML, o CSS e o TS dele juntos.

> Comentário no TypeScript/JavaScript é c/ `//` (1 linha) ou `/* */` (várias linhas).

### Criar um componente novo

```bash
ng generate component component/tag-listas
```

Cria a pasta `component/tag-listas` dentro do `src/app`, c/ 4 arquivos: `.html`, `.css`, `.ts` e `.spec.ts` (o de testes). Dá p/ escrever curto: `ng g c component/tag-listas`.

> O terminal tem q estar dentro da pasta do projeto. O componente novo já vem escrito "tag-listas works!" no HTML, é só p/ mostrar q funcionou.

### Usar o componente na página

1º no `app.ts`, importa o componente e coloca ele no `imports`:

```typescript
import { TagListas } from './component/tag-listas/tag-listas';   // traz o componente

@Component({
  imports: [RouterOutlet, TagListas],   // avisa q o app vai usar ele
  selector: 'app-root',
  ...
})
```

Dps no `app.html`, coloca a tag c/ o nome do `selector` dele:

```html
<app-tag-listas></app-tag-listas>
```

> O nome muda de jeito: a pasta é `tag-listas`, a classe no `.ts` é `TagListas` (junto e c/ letra grande) e a tag é `app-tag-listas`.

### Tipos de variável (TypeScript)

No TypeScript a gente diz o **tipo** da variável, o q ela pode guardar. Dentro da `class` ñ usa `let`.

```typescript
export class TagListas {
  nome: string = 'Ludnice';                        // texto, c/ aspas simples ou duplas
  numero: number = 42;                             // nº
  estudando: boolean = true;                       // true ou false
  arquivos: string[] = ['app.html', 'app.css'];    // array (lista) de textos
}
```

| Tipo | O q guarda |
| --- | --- |
| `string` | texto |
| `number` | nº |
| `boolean` | `true` (verdadeiro) ou `false` (falso) |
| `string[]` | lista de textos (o `[]` quer dizer lista) |

> Se tentar guardar um nº numa variável `string`, o VS Code já avisa o erro. É p/ isso q serve o TypeScript.

### constructor e this

```typescript
export class TagListas {
  nome: string = 'Ludnice';

  constructor() {
    console.log("minha variável: ", this.nome);
  }
}
```

- `constructor` = roda sozinho qdo o componente aparece na página
- `this.` = "deste componente". P/ usar uma variável da classe tem q colocar o `this.` antes
- No `console.log`, a `,` separa o texto da variável (mostra os 2 c/ espaço no meio)

### Array (o prédio)

Se a variável é 1 caixinha, o **array** é um **prédio**: guarda várias informações, uma em cada **andar**.

```typescript
numeros: number[] = [1, 2, 3, 1000];                      // prédio de números
localstrings: string[] = ["Marisa", "roberta", "carlos"]; // prédio de textos
```

- Os `[]` dps do tipo (`number[]`) dizem q é um prédio, ñ uma caixinha só.
- Os valores ficam entre `[ ]`, separados por vírgula.
- Pode começar vazio, `[]`, e colocar os dados dps.

### Índice (o andar)

Cada andar do prédio tem um nº, q se chama **índice**. E o 1º andar é o **0**, ñ o 1!

```typescript
console.log(this.numeros[0]);   // 1º andar: mostra o 1
console.log(this.numeros[3]);   // 4º andar: mostra o 1000
console.log(this.numeros[10]);  // andar q ñ existe: mostra undefined
```

| Andar (índice) | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Valor | 1 | 2 | 3 | 1000 |

> `undefined` quer dizer "ñ tem nada aqui". Aparece qdo pede um andar q o prédio ñ tem.

### length (qtos andares)

```typescript
console.log(this.numeros.length);   // mostra 4
```

O `.length` diz qtos andares o prédio tem. Como começa no 0, o último andar é sempre o `length - 1`.

### for c/ índice (subir andar por andar)

```typescript
for (let i: number = 0; i < this.numeros.length; i++) {
  console.log("andar:", i, "valor:", this.numeros[i]);
}
```

Dentro do `( )` tem 3 partes, separadas por `;`:

1. `let i: number = 0` = cria o `i` (o andar) e começa no 0
2. `i < this.numeros.length` = continua enquanto o andar for menor q o total de andares
3. `i++` = sobe 1 andar a cada volta (`i++` é o msm q `i = i + 1`)

Mostra no console:

```text
andar: 0 valor: 1
andar: 1 valor: 2
andar: 2 valor: 3
andar: 3 valor: 1000
```

> **Diferença p/ o `for...of`:** o `for...of` dá só o valor. O `for` c/ índice dá o andar (`i`) e o valor (`this.numeros[i]`). Usa ele qdo precisar saber o nº do andar.

### {{ }} (mostrar variável no HTML)

```html
<p>{{ numero }}</p>
```

As chaves duplas `{{ }}` pegam a variável do `.ts` e mostram o valor dela na página. Aqui aparece o `40`.

> No HTML ñ precisa do `this.`, o Angular já sabe q é a variável do componente.

### @for (repetir no HTML)

```html
<ul>
  @for (item of numeros; track $index) {
    <li>{{ item }}</li>
  }
</ul>
```

Lê assim: "p/ cada `item` do prédio `numeros`, cria um `li` c/ o valor dele". Aparece na página:

- 1
- 2
- 3
- 1000

- `item` = o nome q eu dou p/ cada andar. Pode ser qqr nome (tipo `n` ou `valor`).
- `track $index` = obrigatório no Angular. Ajuda ele a saber qual `li` é qual. O `$index` é o andar.
- O q tá dentro do `{ }` se repete 1 vez p/ cada andar.

> É igual ao `for...of`, mas no HTML. E ñ precisa do `createElement` nem do `appendChild`, o Angular faz sozinho.

### Várias páginas (rotas)

No `app.routes.ts` fica a lista de qual página aparece em cada endereço:

```typescript
export const routes: Routes = [
  { path: '', component: Materias },               // página inicial
  { path: 'calendario', component: Calendario },   // localhost:4200/calendario
  { path: 'professora', component: Professora },   // localhost:4200/professora
];
```

- `path` = o final do endereço. `''` (vazio) = a página inicial
- `component` = qual componente aparece ali

> Cada página é um componente, criado c/ `ng g c pages/calendario`. Lembra de importar ele lá em cima no `app.routes.ts`.

No `app.html`, o `<router-outlet />` é o "espaço" onde a página aparece:

```html
<header>...</header>   <!-- aparece em td página -->

<main>
  <router-outlet />    <!-- aqui o Angular troca as páginas -->
</main>

<footer>...</footer>   <!-- aparece em td página -->
```

### Menu q troca de página (routerLink)

```html
<nav class="menu">
  <a routerLink="/" routerLinkActive="ativo" [routerLinkActiveOptions]="{ exact: true }">Matérias</a>
  <a routerLink="/calendario" routerLinkActive="ativo">Calendário</a>
</nav>
```

- `routerLink` = no lugar do `href`. Troca de página sem recarregar o site
- `routerLinkActive="ativo"` = coloca a class `ativo` no link da página q tá aberta (p/ pintar de outra cor no CSS)
- `{ exact: true }` = só no link da página inicial. Sem ele, o "Matérias" fica sempre ativo, pq td endereço começa c/ `/`

> P/ funcionar, no `app.ts` tem q pôr `RouterLink` e `RouterLinkActive` no `imports`.

### Mudar de página pelo código (router.navigate)

```typescript
import { inject } from '@angular/core';
import { Router } from '@angular/router';

export class Login {
  private router = inject(Router);   // o Router é qm muda de página

  enviar() {
    this.router.navigate(['/cliente']);   // vai p/ página do cliente
  }
}
```

O `routerLink` é qdo a pessoa clica num link. O `router.navigate` é qdo o **código** decide ir p/ outra página, tipo dps de fazer o login.

- `inject(Router)` = traz o Router p/ dentro do componente
- `navigate(['/cliente'])` = vai p/ esse endereço. O endereço vai dentro de `[ ]`

### Endereço q ñ existe (**)

```typescript
export const routes: Routes = [
  { path: '', component: Login },
  { path: 'cliente', component: Cliente },
  { path: '**', redirectTo: '' },   // qqr outro endereço: volta p/ o início
];
```

- `**` = "qqr outro endereço", q ñ tá na lista
- `redirectTo: ''` = manda p/ página inicial

> Tem q ser sempre o **último** da lista. O Angular lê de cima p/ baixo e o `**` aceita td, então o q tiver embaixo dele nunca é lido.

### Clique no Angular: (click)

```html
<button (click)="alternar('Matemática')">Matemática</button>
```

```typescript
alternar(materia: string) {
  console.log("clicou em " + materia);
}
```

Qdo clica no botão, roda a função `alternar` q tá no `.ts`.

> No Angular ñ precisa de `getElementById` nem de `addEventListener`. É só colocar o `(click)` direto na tag. Aqui a função vai **c/** `()`.

### Mostrar ou ñ no HTML: @if

```html
@if (quantidade === 0) {
  <p>Nenhuma matéria escolhida ainda.</p>
} @else {
  <p>Vc escolheu {{ quantidade }} matérias.</p>
}
```

Igual ao `if` do JavaScript, mas no HTML: se for verdade, aparece o 1º `{ }`, se ñ, aparece o do `@else`.

> O `@else` ñ é obrigatório. Sem ele, se ñ for verdade, ñ aparece nada.

### Colocar class só às vezes: [class.]

```html
<button class="materia" [class.marcada]="estaSelecionada('Matemática')">Matemática</button>
```

```css
.materia.marcada {
  background: blue;   /* só fica azul qdo tem a class marcada */
  color: white;
}
```

- Se o q tá nas `" "` der `true`, o botão ganha a class `marcada`
- Se der `false`, a class sai

> É o msm q o `classList.toggle` do JavaScript, mas o Angular faz sozinho.

### Mudar o estilo direto: [style.]

```html
<span [style.color]="'red'">Oi</span>

<!-- c/ variável do .ts -->
<button [style.color]="materia.cor">{{ materia.nome }}</button>
```

`[style.color]` = muda a `color` da tag. Dá p/ usar qqr propriedade do CSS: `[style.background]`, `[style.font-size]`...

> Tudo q tá entre `[ ]` lê o q tá nas `" "` como código do `.ts`. Por isso um texto fixo vai c/ aspas simples dentro: `"'red'"`.

### signal (variável q avisa a página)

```typescript
import { Component, signal } from '@angular/core';   // traz o signal

export class Materias {
  titulo = signal('Reforço Escolar');   // cria c/ o valor dentro do ( )

  mudar() {
    this.titulo.set('Aulas de Reforço');   // troca o valor
  }
}
```

```html
<h1>{{ titulo() }}</h1>
```

- `signal` = uma variável q, qdo muda, a página muda sozinha
- P/ **ler** o valor, usa `()`: `titulo()`
- P/ **trocar** o valor, usa `.set()`

> **Por isso o `()`!** Td vez q aparecer `quantidade()` ou `titulo()`, é um signal.

### computed (valor q se calcula sozinho)

```typescript
import { Component, computed, signal } from '@angular/core';

export class Materias {
  selecionadas = signal(['Matemática', 'Português']);

  quantidade = computed(() => this.selecionadas().length);   // 2
}
```

`computed` = um valor q depende de outro signal. Qdo o `selecionadas` muda, o `quantidade` se calcula de novo sozinho.

> O `() =>` é um jeito curto de escrever uma função. Lê assim: "faz isso: conta qtas tem".

### Ligar o campo a uma variável: [(ngModel)]

```html
<input name="nome" type="text" [(ngModel)]="nome">
<p>Olá, {{ nome }}</p>
```

```typescript
import { FormsModule } from '@angular/forms';   // traz o ngModel

@Component({
  imports: [FormsModule],   // sem isso o ngModel ñ funciona
  ...
})
export class Login {
  nome = '';   // começa vazio
}
```

O q a pessoa escreve no campo vai direto p/ variável `nome`, sem precisar de `.value`. E se a variável mudar no `.ts`, o campo muda tb.

- O `[( )]` tem esse formato pq vai p/ os 2 lados: do campo p/ variável e da variável p/ o campo
- O `name` é obrigatório qdo o campo tá dentro de um `form`
- Funciona tb c/ `select` e `textarea`

> `type="password"` = o campo da senha, q mostra bolinhas em vez das letras.

### Enviar o formulário: (ngSubmit)

```html
<form (ngSubmit)="enviar()">
  <input name="nome" [(ngModel)]="nome" required>
  <button type="submit">Entrar</button>
</form>
```

Qdo clica no botão `submit`, roda a função `enviar()` do `.ts`.

> É o `"submit"` + `preventDefault()` do JavaScript, mas o Angular já ñ deixa a página recarregar sozinho.

### Service (dados q várias páginas usam)

Cada página (componente) tem as variáveis dela, e uma página ñ vê as da outra. Qdo 2 páginas precisam dos **msms dados**, eles ficam num **service**: um arquivo só p/ guardar os dados e as funções q mexem neles.

```bash
ng generate service services/agendamento
```

Cria o arquivo `services/agendamento.ts` dentro do `src/app`. Jeito curto: `ng g s services/agendamento`.

```typescript
import { Service, signal } from '@angular/core';

@Service()
export class Agendamento {
  materiasEscolhidas = signal<string[]>([]);   // lista de matérias, começa vazia

  marcar(materia: string) {
    this.materiasEscolhidas.update((lista) => [...lista, materia]);   // põe no final
  }
}
```

> Em projetos c/ Angular + antigo, em vez de `@Service()` aparece `@Injectable({ providedIn: 'root' })`. Os 2 fazem a msm coisa: existe **1 cópia só** do service, e td as páginas veem os msms dados.

> `signal<string[]>([])` = o `<string[]>` diz o tipo do q vai dentro do signal (lista de textos).

> `[...lista, materia]` = copia a lista td e põe a `materia` no final.

### Usar o service numa página (inject)

```typescript
import { Component, inject } from '@angular/core';
import { Agendamento } from '../../services/agendamento';   // traz o service

export class Materias {
  agendamento = inject(Agendamento);   // pega o service

  escolher() {
    this.agendamento.marcar('Matemática');   // usa a função dele
  }
}
```

`inject(Agendamento)` = traz o service p/ dentro da página. Se a página Matérias marca uma matéria, a página Calendário já vê, pq as 2 usam o msm service.

> É o msm `inject` do `inject(Router)`. O Router tb é um service, só q já vem pronto no Angular.

---

## Atalhos do VS Code

| Atalho | O que faz |
| --- | --- |
| `Ctrl + S` | Salvar |
| `Ctrl + Z` | Desfazer |
| `Ctrl + Y` | Refazer (desfaz o desfazer kkk) |
| `Ctrl + /` | Deixa a linha como comentário (ou tira) |
| `` Ctrl + ` `` (crase) | Abre/fecha o terminal no VS Code |
| `Ctrl + P` | Procura e abre arquivo pelo nome |
| `Ctrl + F` | Procura uma palavra no arquivo |
| `Alt + ↑` ou `Alt + ↓` | Sobe ou desce a linha |
| `Ctrl + Shift + V` | Ver o Markdown formatado |

> Dependendo do teclado, uns atalhos (tipo o do comentário e o do terminal) mudam. P/ ver os seus: `Ctrl + K` e dps `Ctrl + S`, abre a lista c/ td.

> **Observação sobre o VS Code**
>
> Quando aparece a letra **M** ao lado de um arquivo, significa **Modified (Modificado)**. Isso indica que o arquivo foi alterado e essas alterações ainda não foram registradas em um novo commit.
>
> Para visualizar como um arquivo `README.md` ficará formatado, use:
>
> ```text
> Ctrl + Shift + V
> ```
>
> Esse atalho abre a pré-visualização do Markdown no VS Code.

