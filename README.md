# CTRL — Site Institucional

Landing page da CTRL, agência de automação B2B brasileira.

## Stack

- HTML5 + Tailwind CSS (CDN)
- JavaScript vanilla
- Deploy: Vercel / Netlify (arquivo estático)

## Estrutura

```
site-ctrl/
├── index.html          # Arquivo principal — tudo aqui por enquanto
├── assets/
│   ├── logo.svg        # Logo para uso geral
│   ├── og-image.svg    # Fonte da OG image (exportar como PNG 1200×630)
│   └── og-image.png    # Gerado a partir do SVG — necessário para deploy
└── README.md
```

## Desenvolvimento

Abra `index.html` diretamente no browser ou use Live Server no VS Code.

```bash
# Com Live Server (VS Code extension)
# Clique com botão direito em index.html → Open with Live Server
```

## Config

Todas as variáveis de negócio ficam no topo do `<script>` em `index.html`:

```js
const CONFIG = {
  whatsapp: {
    number: '5519981037736',
    message: 'Olá, quero saber mais sobre a CTRL!'
  },
  company: {
    name: 'CTRL',
    email: ''
  }
};
```

Para mudar o número do WhatsApp ou a mensagem padrão, edite apenas o `CONFIG`.

## Antes do deploy

1. Exportar `assets/og-image.svg` → `assets/og-image.png` (1200×630px)
   - Usar Figma, Inkscape ou `sharp` / `svgexport` via CLI
2. Atualizar `og:image` com a URL pública após deploy
3. Validar preview: [opengraph.xyz](https://www.opengraph.xyz) ou [cards-dev.twitter.com](https://cards-dev.twitter.com/validator)

## Checklist pré-deploy

- [ ] Zero erros no console
- [ ] Testar em 360px, 768px e 1440px
- [ ] Todos os botões abrem WhatsApp corretamente
- [ ] Sem scroll horizontal em nenhuma resolução
- [ ] og-image.png gerado e acessível via URL pública
