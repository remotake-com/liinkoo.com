# Liinkoo Site Update

## Estrutura recomendada
Copie o conteúdo deste ZIP para a raiz do site/repositório.

## Idiomas
- Inglês padrão: `/index.html`, `/framework.html`, `/projects.html`, `/about.html`
- Português: `/pt-br/index.html`, `/pt-br/framework.html`, `/pt-br/projects.html`, `/pt-br/about.html`

## Imagens e nomes esperados
Coloque/mantenha estes arquivos em `assets/img/`:
- `liinkoo-logo.jpg` — logo principal no menu e seções
- `liinkoo-cover.png` — capa/hero do Framework
- `liinkoo-mandala-en.png` — mandala 8 Sigma em inglês
- `mandala-ptbr.jpg` — mandala 8 Sigma em português
- `infinite-sales-funnel-en.png` — funil infinito em inglês
- `funil-infinito-ptbr.jpg` — funil infinito em português
- `liinkoo-ampersand.png` — evolução visual com &
- `lia-character.png` — personagem LIA

## PDFs
Coloque/mantenha estes arquivos em `docs/`:
- `Liinkoo-Framework-8-Sigma-EN.pdf`
- `Liinkoo-Framework-8-Sigma-PTBR.pdf`

## Observação
As páginas são estáticas e usam somente `assets/css/liinkoo.css`, sem dependência de Bootstrap.


## Update v2 - Ecosystem additions

Added:
- Blue Camel as Sigma 6 / Execution & RPA Engine
- LIA as Sigma 7-8 / Intelligent Automation & Intelligence layer
- CadePJ as Business Discovery & Enrichment Platform
- Liinkoo Intelligence Engine for global commercial intelligence positioning
- Light Remotake mention as broader ecosystem, without making Remotake the focus of liinkoo.com

New image files expected in `assets/img/`:
- `blue-camel-icon.png`
- `cadepj-logo.png`
- `remotake-logo.png`
- `liinkoo-ampersand-wordmark.png`

Recommended apply command from repository root:

```bash
rsync -av --exclude='*.Zone.Identifier' ../liinkoo_site_update_v2/ ./
find . -name '*:Zone.Identifier' -delete
git status
git diff --stat
python3 -m http.server 8080
```


## V3 update

This package adds the Contact page in English and Portuguese, including:

- contact@liinkoo.com / contato@liinkoo.com
- framework@liinkoo.com
- lia@liinkoo.com
- support@liinkoo.com
- WhatsApp: +55 11 95021-4890

Recommended deployment from WSL:

```bash
cd /home/epexe/projects/sites/liinkoo.com
git checkout -b site-framework-contact-v3
rsync -av --exclude='.git' --exclude='*.Zone.Identifier' ../liinkoo_site_update_v3/ ./
find . -name "*:Zone.Identifier" -delete
git status
git diff --stat
python3 -m http.server 8080
# test: /, /contact.html, /pt-br/, /pt-br/contact.html
git add .
git commit -m "Add Liinkoo contact pages and update ecosystem v3"
git push -u origin site-framework-contact-v3
```
