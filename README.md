# meu-primeiro-repo

# Projeto Viva Sua Profissão — Direito Penal

Portal educativo sobre a carreira em **Direito Penal**, desenvolvido na disciplina **Administração de Websites** (Curso Técnico em Desenvolvimento de Sistemas).

O site apresenta o que faz o profissional da área, as habilidades e a formação necessárias, o mercado de trabalho e materiais de apoio, como banner e proposta de e-book.

## Estrutura de Pastas

```text
├── index.html               # Página inicial do portal
├── css/
│   └── style.css            # Estilos globais e variáveis de cores
├── img/                     # Pasta para banner e imagens do grupo
└── pages/
    ├── habilidades.html     # Habilidades, formação e mercado
    ├── materiais.html       # Banner, proposta de e-book e esboço de landing page
    └── sobre.html           # Mapa do site e justificativa técnica
```

## SEO On-Page Aplicado (Aula 2 — Parte 1)

- Cada página possui `<title>` e `<meta name="description">` únicos, com a palavra-chave "Direito Penal".
- Apenas um `<h1>` por página, seguido de `<h2>` e `<h3>` sem pular níveis.
- Conteúdo organizado com tags semânticas (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- Links com textos âncora descritivos, sem "clique aqui" ou "saiba mais".

## Como publicar no GitHub Pages (Aula 2)

1. Crie um repositório público no GitHub (ex.: `viva-sua-profissao`).
2. Envie todos os arquivos mantendo exatamente esta estrutura de pastas.
3. No repositório, acesse **Settings > Pages**.
4. Em **Source**, selecione `Deploy from a branch`, escolha a branch `main` e a pasta `/ (root)` e clique em **Save**.
5. Aguarde cerca de 1 minuto e acesse o link gerado (`https://seu-usuario.github.io/viva-sua-profissao/`).

Para atualizar o site depois de editar os arquivos:

```bash
git add .
git commit -m "Aplica SEO on-page nas paginas"
git push
```

Depois, abra o link público e pressione `Ctrl + Shift + R` para confirmar as mudanças.

## Regras de Ouro para Não Quebrar o Site

- **Nunca** use barra `/` no início de links ou imagens (use `css/style.css` e não `/css/style.css`).
- Nomeie imagens e arquivos sempre em **letras minúsculas, sem espaços e sem acentos** (ex.: `banner-principal.png`).

## Créditos

Desenvolvido pelo Grupo: [Nome 1], [Nome 2], [Nome 3]