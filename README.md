# Auto-retrato do Guilherme

Site de página única com meu auto-retrato pessoal.

## O que tem nesta pasta

- `index.html` — a página pronta (já funciona, é só abrir no navegador)
- `assets/foto_rosto.jpg` — minha foto (usada no topo)
- `dados.txt` — todo o conteúdo em texto (identidade, gostos, valores, próximos passos e preferências de design)
- `README.md` — este arquivo

## Como publicar no GitHub Pages

1. Criar um repositório novo no GitHub (ex: `auto-retrato`).
2. Subir todos os arquivos desta pasta mantendo a estrutura (o `index.html` na raiz e a foto dentro de `assets/`).
3. Em `Settings > Pages`, escolher a branch `main` e a pasta `/ (root)`.
4. O site fica no ar em `https://guibarbocan.github.io/auto-retrato/` (ajustar o nome do repositório).

## Prompt pronto pra usar no Claude Code

Se eu quiser reconstruir ou evoluir a página do zero, colar isto no Claude Code
dentro da pasta:

> Leia o arquivo `dados.txt`. Ele tem todo o conteúdo e as preferências de design
> do meu auto-retrato pessoal. Crie um `index.html` de página única, responsivo e
> pronto pra GitHub Pages, seguindo à risca as preferências de design descritas na
> seção 9 (base branco/cinza + preto, laranja como destaque, rosa discreto, fontes
> Bricolage Grotesque / Inter / Space Mono, texto prático e direto, e o detalhe do
> laranja "acendendo" só palavras-chave). Use a foto em `assets/foto_rosto.jpg` num
> círculo com aro laranja no topo. A página deve funcionar bem no celular e imprimir
> bem. Não use frases inspiracionais nem muito adjetivadas.
