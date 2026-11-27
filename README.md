# Primeira Classe — página de links

Página "link na bio" no estilo Beacons, feita apenas com **HTML, CSS e JavaScript**.
Usa a paleta e o tema do PDF da marca, com as logos da pasta `img/`.

## Como abrir

Não precisa instalar nada. Dê um duplo clique em `index.html` ou abra com o VS Code + extensão Live Server.

> As fontes Sora e Inter vêm do Google Fonts. Sem internet, o site usa as fontes do sistema e continua funcionando normalmente.

## Estrutura

```
index.html            → conteúdo (perfil, links, equipe, CTA, rodapé)
css/style.css         → cores, layout, tema claro/escuro e animações
js/app.js             → tema, compartilhar, toast e animação de entrada
img/logo-icone.png    → logo só do ícone (avatar e cabeçalho)
img/logo-horizontal.png
img/logo-wordmark.png
img/portfolio-thumb.svg → miniatura do card de portfólio
img/equipe/*.jpg      → fotos da equipe
```

---

## Adicionar um novo link

No `index.html`, dentro de `<div class="links__list">`, copie um dos modelos que estão comentados no final da lista e cole onde quiser.

### Link simples

```html
<a class="link-card" href="https://SEU-LINK" target="_blank" rel="noopener">
  <span class="link-card__icon" aria-hidden="true">
    <svg class="icon"><use href="#i-globe"></use></svg>
  </span>
  <span class="link-card__text">
    <span class="link-card__title">Título do link</span>
    <span class="link-card__desc">Legenda opcional</span>
  </span>
  <span class="link-card__arrow" aria-hidden="true">
    <svg class="icon"><use href="#i-arrow"></use></svg>
  </span>
</a>
```

### Link com foto

```html
<a class="link-card link-card--media" href="https://SEU-LINK" target="_blank" rel="noopener">
  <img class="link-card__photo" src="img/SUA-FOTO.jpg" alt="Descrição da foto" width="64" height="64" loading="lazy">
  <span class="link-card__text">
    <span class="link-card__title">Título do link</span>
    <span class="link-card__desc">Legenda opcional</span>
  </span>
  <span class="link-card__arrow" aria-hidden="true">
    <svg class="icon"><use href="#i-arrow"></use></svg>
  </span>
</a>
```

### Ícones disponíveis

| Código | Ícone |
|---|---|
| `#i-whatsapp` | WhatsApp |
| `#i-code` | Sistemas / código |
| `#i-globe` | Sites |
| `#i-phone` | Aplicativos |
| `#i-zap` | APIs / performance |
| `#i-mail` | E-mail |
| `#i-instagram` | Instagram |
| `#i-github` | GitHub |
| `#i-linkedin` | LinkedIn |

Para deixar um link em destaque (fundo teal), adicione `link-card--featured` na classe:

```html
<a class="link-card link-card--featured" href="...">
```

---

## Trocar o número do WhatsApp

O número de exemplo é **5586999999999**. Ele aparece em vários links.

No VS Code, use `Ctrl + Shift + F` e busque por:

```
5586999999999
```

Troque todas as ocorrências pelo seu número (só dígitos, com `55` + DDD).

A mensagem automática fica depois de `?text=`, codificada para URL. Você pode gerar a sua em [wa.link](https://wa.link) ou manter as atuais.

## Trocar nome, bio e status

No topo do `index.html`, dentro de `<section class="profile">`:

- `profile__name` → nome exibido
- `profile__handle` → @usuário
- `profile__bio` → texto de apresentação
- `status` → "Disponível para novos projetos"

O avatar é a imagem `img/logo-icone.png`. Para usar uma foto, substitua o arquivo mantendo o mesmo nome (ou troque o `src`).

## Trocar as redes sociais

Busque por `SEU_USUARIO` no `index.html` e troque pelos seus perfis:

- Instagram
- GitHub
- LinkedIn

O WhatsApp das redes sociais usa o mesmo número do item anterior.

## Editar a equipe

Na seção `id="equipe"`:

1. Troque a foto em `img/equipe/` (mantenha o nome ou altere o `src`).
2. Edite cargo (`team-card__role`), nome (`team-card__name`) e descrição (`team-card__bio`).
3. Atualize os links de LinkedIn e GitHub de cada pessoa.

Para adicionar outra pessoa, copie um bloco `<article class="team-card reveal"> ... </article>` inteiro.

## Tema claro / escuro

O site abre no tema escuro. O botão de sol/lua no topo alterna e salva a preferência no navegador.

As cores ficam no início do `css/style.css`, nos blocos `html[data-theme="dark"]` e `html[data-theme="light"]`.

## Trocar a miniatura do portfólio

Substitua `img/portfolio-thumb.svg` por um print real do seu projeto (JPG/PNG) e atualize o `src` do card.

Recomendação: imagem quadrada, pelo menos 200 × 200 px.

## Publicar

O site é 100% estático. Algumas opções gratuitas:

- **GitHub Pages**: suba a pasta em um repositório e ative Pages.
- **Netlify**: arraste a pasta do projeto no painel.
- **Vercel**: importe o repositório.

Depois de publicar, atualize a meta `og:image` com a URL completa da logo para o compartilhamento ficar bonito nas redes sociais.

## Acessibilidade

- Navegação por teclado com foco visível.
- Textos alternativos nas imagens.
- Respeito à opção "reduzir movimento" do sistema.
- Contraste pensado para leitura confortável nos dois temas.
