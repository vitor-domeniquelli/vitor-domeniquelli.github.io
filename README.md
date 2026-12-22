# vitor-domeniquelli.github.io

Portfólio de Vitor Domeniquelli Chagas, em inglês e português.
Site em https://vitor-domeniquelli.github.io

Feito com o template [Academic Pages](https://github.com/academicpages/academicpages.github.io) (Jekyll) e o plugin [jekyll-polyglot](https://github.com/untra/polyglot) para os dois idiomas.
O GitHub Actions monta e publica o site a cada push na branch `main` (`.github/workflows/jekyll.yml`).

## Onde editar

| O quê | Onde |
|---|---|
| Nome, e-mail, links, idiomas | `_config.yml` |
| Página inicial | `_pages/about.md` (inglês) e `_pages/about.pt-BR.md` (português) |
| Habilidades e voluntariado da página inicial | `_data/home.yml` |
| Menu | `_data/navigation.yml` |
| Projetos | `_portfolio/` (um arquivo por idioma: `nome.md` e `nome.pt-BR.md`, com o mesmo `permalink`) |
| Publicações | `_publications/` |
| Ensino | `_teaching/` (`category: courses` ou `category: online`) |
| Currículo | `_pages/cv.md` e `_pages/cv.pt-BR.md` |
| Imagens e vídeos | `images/` e `files/videos/` |

## Projeto em destaque

No arquivo do projeto, em `_portfolio/`, use `featured: true`, `kicker`, `points` e `tags_list`.
Para um vídeo, `video_file: /files/videos/nome.mp4`.
Vídeos e imagens de exemplo ficam escondidos enquanto `show_examples: false` em `_config.yml`.

## Rodar no computador (opcional)

Precisa de Ruby e Bundler:

```
bundle install
bundle exec jekyll serve
```
