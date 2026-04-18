# CTRL — Site Institucional · TODO

## Estrutura de arquivos
- [x] Renomear `ctrl-v3.html` → `index.html`
- [x] Criar pasta `assets/`
- [x] Criar `assets/logo.svg` (logo CTRL)
- [x] Criar `assets/og-image.svg` (fonte SVG da OG image)
- [x] Exportar `assets/og-image.png` (1200×630px gerado via qlmanage + sips)
- [x] Criar `README.md` com instruções do projeto

## CONFIG
- [x] `const CONFIG` centralizado no topo do `<script>`
- [x] `CONFIG.whatsapp.number` → `5519981037736`
- [x] `CONFIG.whatsapp.message` configurado
- [x] `CONFIG.company.name` configurado
- [ ] Preencher `CONFIG.company.email` quando definido

## WhatsApp
- [x] Botão flutuante fixo canto inferior direito com ícone WhatsApp
- [x] `target="_blank" rel="noopener noreferrer"` no botão flutuante
- [x] CTA nav desktop → abre WhatsApp via CONFIG
- [x] CTA nav mobile → abre WhatsApp via CONFIG
- [x] CTA hero "Automatizar agora →" → abre WhatsApp via CONFIG
- [x] CTA seção final "Quero meu diagnóstico gratuito →" → abre WhatsApp via CONFIG
- [x] CTA cases "Quero ser um case →" → abre WhatsApp via CONFIG
- [ ] Definir destino do botão "Ver cases" no hero — scroll `#cases` ou WhatsApp?

## Arquitetura JS
- [x] Seção `// ── CONFIG ──`
- [x] Seção `// ── WhatsApp ──`
- [x] Seção `// ── Navigation ──`
- [x] Seção `// ── UI Effects ──`
- [x] Seção `// ── Animations ──`
- [x] Todos event listeners verificam existência do elemento antes de adicionar
- [x] Funções declaradas antes de serem chamadas
- [x] Zero `fetch()` ou chamadas de API
- [x] Zero `localStorage` / `sessionStorage`
- [x] Zero jQuery

## SEO / Meta
- [x] `<meta name="description">` adicionado
- [x] Open Graph (`og:title`, `og:description`, `og:image`, `og:type`)
- [x] Twitter Card (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`)
- [ ] Atualizar `og:image` e `twitter:image` com URL pública após deploy

## Qualidade de código
- [x] Zero IDs duplicados no DOM
- [x] Sem conflitos CSS
- [x] Revisão estática do JS — zero erros identificados em código
- [x] Revisão estática do CSS — zero conflitos identificados
- [ ] Validar no DevTools do browser (teste manual obrigatório antes do deploy)

## Acessibilidade
- [x] `aria-label` no botão flutuante WhatsApp
- [x] `aria-label` no hamburger
- [x] `aria-label` nos CTAs nav desktop e mobile
- [x] `aria-label` nos CTAs hero, cases e seção final
- [x] Links externos com `rel="noopener noreferrer"`
- [x] Contraste WCAG AA — textos de corpo elevados de #555 para #777 (ratio 4.56:1 ✓)
- [x] Navegação por teclado — `focus-visible` com outline verde neon adicionado

## Responsividade
- [x] `overflow-x: hidden` no body
- [x] `min-width: 320px` no body
- [x] Escala do teclado ajustada por breakpoint (0.85 / 0.72 / 0.62)
- [x] Grid responsivo em todas as seções (`grid-cols-1` → expansão por breakpoint)
- [x] Revisão estática do CSS — sem overflow horizontal identificado em código
- [ ] Teste visual em 320px — validar no browser (manual)
- [ ] Teste visual em 360px — validar no browser (manual)
- [ ] Teste visual em 480px — validar no browser (manual)
- [ ] Teste visual em 768px — validar no browser (manual)
- [ ] Teste visual em 1024px — validar no browser (manual)
- [ ] Teste visual em 1440px — validar no browser (manual)
- [ ] Teste visual em 2560px — validar no browser (manual)

## Conteúdo / copy
- [ ] Confirmar números das stats (80%, 3×, 0 erros) com dados reais
- [ ] Confirmar dados do terminal (14 processos, 40h/sem, 3×) com dados reais
- [x] Copy dos cards de serviço revisado — aprovado
- [x] Seção Cases adicionada (placeholder "Em breve" com CTA para WhatsApp)
- [x] Logo definitivo — `assets/logo.svg` criado e disponível

## Deploy
- [ ] Atualizar `og:image` e `twitter:image` com URL pública do domínio
- [ ] Configurar domínio no Vercel ou Netlify
- [ ] Fazer deploy e testar live
- [ ] Validar preview OG em opengraph.xyz
