# Zenberry — site estático

Site pronto (HTML/CSS/JS puro, sem build) replicando o design do Figma, com animações de scroll-reveal, hover states e transições.

## Estrutura
```
zenberry-vercel/
├── index.html      ← página inteira
└── assets/         ← todas as imagens exportadas do Figma
```

## Como colocar no ar (Vercel)

**Opção 1 — CLI (mais rápido)**
```bash
cd zenberry-vercel
npx vercel          # primeira vez: vai pedir login e nome do projeto
npx vercel --prod   # publica em produção
```

**Opção 2 — Dashboard**
1. Suba esta pasta para um repositório no GitHub (ou arraste a pasta direto em [vercel.com/new](https://vercel.com/new))
2. Import Project → selecione o repositório
3. Framework Preset: **Other** (site estático, sem build command necessário)
4. Deploy

Não precisa configurar build command nem output directory — é um `index.html` estático servindo direto.

## O que foi implementado
- Layout 1:1 com o Figma: Hero, faixa divisória, selos de confiança, vitrine de 3 categorias, produto em destaque, "Shop by Need", coleções (Balance/Social/Calm) e CTA final — todos com as imagens reais exportadas
- Animações de entrada ao rolar a página (fade + slide-up, com atraso escalonado nos grids de cards)
- Hover states: elevação e zoom sutil nas imagens dos cards, sublinhado animado no menu, sombra no header ao rolar
- Totalmente responsivo (testado em desktop e mobile)
