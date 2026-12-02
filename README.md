# Projeto Simples sobre a História do Mascote do Android

Meu primeiro projeto em HTML e CSS oficialmente na internet: uma página de artigo, no estilo de um site de curiosidades de tecnologia, que conta a história do mascote do Android, do primeiro rascunho (os Dandroids) até o Bugdroid, e termina com a lista das versões do sistema nomeadas em homenagem a doces.

Inspirado pelo **Desafio 10, do Módulo 2, do Curso de HTML e CSS**, criado por **Gustavo Guanabara** ([CursoemVideo](https://www.youtube.com/@cursoemvideo)).

🔗 **Demonstração:** https://danielfprocha.github.io/projeto-android/

## O que a página contém

- **Cabeçalho** com título e subtítulo do site
- **Menu fixo** no topo da página, que acompanha a rolagem
- **Artigo** dividido em seções: a primeira versão do mascote (Dandroids), o novo mascote criado por Irina Blok (Bugdroid) e a inspiração do desenho
- **Imagens ilustrativas** com versões menores para telas pequenas
- **Bloco lateral** ("Quer aprender mais?") com a lista das versões do Android e seus doces, com a tradução de cada nome ao passar o mouse
- **Links externos** para as fontes citadas no texto
- **Rodapé** com os créditos do projeto original

## O que este projeto pratica

- **HTML semântico:** `header`, `nav`, `main`, `article`, `aside` e `footer`
- **Imagens responsivas** com `<picture>` e `<source>`, que carregam uma versão menor em telas de até 600 px
- **Texto com significado:** `<strong>`, `<abbr>` com `title`, listas e links com `rel="external"`
- **Fontes personalizadas** com `@font-face` (IDroid e Orbitron)
- **Variáveis CSS** (custom properties) para a paleta de cores verdes do Android e para as fontes
- **Menu fixo** com `position: sticky`
- **Efeitos de hover** nos links e no menu, com transição suave
- **Estilização de lista** com marcador personalizado

## Tecnologias

- **HTML5**
- **CSS3**
- **Fontes:** IDroid (títulos do artigo) e Orbitron (cabeçalho e menu)
- Hospedagem no **GitHub Pages**

## Estrutura do projeto

```
projeto-android/
├── index.html
├── style/
│   └── style.css
├── images/           # imagens do artigo (versões normal e reduzida) e favicon
├── fonts/            # fontes usadas na página
├── LICENSE
└── README.md
```

## Créditos

- Projeto original e conteúdo: **Gustavo Guanabara** — [CursoemVideo](https://www.youtube.com/@cursoemvideo) (adaptado)
- Fonte **Orbitron:** Google Fonts, licença SIL Open Font License
- Fonte **IDroid:** Pixel Sagas (Neale Davidson), distribuída como freeware

## Autor

**Daniel** ([@danielfprocha](https://github.com/danielfprocha))
