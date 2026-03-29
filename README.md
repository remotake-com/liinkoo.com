# Remotake site content pack

This package was prepared to help organize the website and blog workflow.

## Structure

- `.github/copilot-instructions.md` -> main Copilot instructions for the repo
- `agents/bluecamel.agent.md` -> technical AI agent
- `agents/blog-writer.agent.md` -> transforms raw notes into blog posts
- `agents/site-editor.agent.md` -> incremental website editor
- `agents/pt-en-localizer.agent.md` -> localization helper
- `content/blog/` -> markdown posts
- `assets/images/blog/` -> screenshots used by blog posts

## Suggested flow

1. sync this pack into the repository
2. review `.github/copilot-instructions.md`
3. keep blog posts in `content/blog/`
4. keep screenshots in `assets/images/blog/`
5. use Blue Camel for technical reasoning and Blog Writer for post conversion

## Suggested rsync from Windows to WSL

Example:

```bash
rsync -avh "/mnt/c/Users/SEU_USUARIO/Downloads/remotake_site_pack/" ~/projects/netblue/
```

If you copy the pack inside the repo directly from WSL:

```bash
rsync -avh /mnt/data/remotake_site_pack/ ~/projects/netblue/
```
