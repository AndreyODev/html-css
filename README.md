# HTML e CSS

Repositório de estudos de HTML e CSS: exercícios de um curso, organizados do básico (HTML) ao intermediário/avançado (CSS3, Flexbox e Grid). São páginas estáticas independentes; não há JavaScript, dependências nem build.

## Conteúdo

### HTML (raiz)

Páginas de exercício sobre os fundamentos da linguagem:

| Assunto | Arquivos |
|---|---|
| Estrutura e texto | `index.html`, `cabecalhos.html`, `paragrafos.html`, `formataco_textos.html` |
| Listas, links e imagens | `listas.html`, `links.html`, `imagens.html` (imagens em [`imagens/`](imagens)) |
| Tabelas e formulários | `tabelas.html`, `formulario.html`, `contato.html` |
| Exercícios | `produtos.html`, `mercado-livre.html`, `exer.html` |

### [`css-conteudo/`](css-conteudo)

Introdução ao CSS: estilo em linha, classes e ids, `div` e `span`, fontes e cores, tamanhos e estilos de texto, bordas, cor e imagem de fundo, modelo de caixa, elementos flutuantes e `inline-block`, posicionamento, sobreposição de elementos e links.

### [`css3-intermediario-avancado/`](css3-intermediario-avancado)

CSS3 em nível intermediário e avançado:

- Seletores, herança, arredondamento de bordas, estilização de tabelas e layout fixo
- Barras de navegação (horizontal, vertical e em abas) e tela de login
- Posicionamento e `float`
- [`flexbox-grid/`](css3-intermediario-avancado/flexbox-grid): exemplos de Flexbox (`display: flex`, alinhamento, `flex-grow`, `flex-shrink`, `order`, `align-self`) e de CSS Grid (colunas, linhas e gap, áreas, mesclagem de células, alinhamento), além de uma recriação de página do Zoom (`zoom/`)
- [`tecblog/`](css3-intermediario-avancado/tecblog): página de blog de tecnologia
- [`img/css3/`](css3-intermediario-avancado/img/css3): exercícios de CSS3 (unidades `em`, `rem`, `vw`, `vh`, porcentagem e pixel, pseudo-classes e pseudo-elementos, `overflow`, fontes customizadas, especificidade e páginas de exemplo como Americanas e Magalu), com fontes e imagens de apoio

## Como visualizar

Abra o arquivo `.html` desejado no navegador, ou sirva o repositório com um servidor estático:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
