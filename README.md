# Site Mafra Acabamentos

Site estático, pronto para subir. Não tem build, não tem dependências para instalar.

## Estrutura (manter exatamente assim)

```
index.html          ← o site inteiro (HTML, CSS e JavaScript com todas as animações)
obras/              ← fotos usadas pelo site (precisa ficar ao lado do index.html)
  apartamento-completo.jpg
  churrasqueira-drywall.jpg
  forro-drywall.jpg
  forro-parede-drywall.jpg
  parede-drywall-loja.jpg
  piso-vinilico.jpg
  sol-drywall.jpg
  sol-forro.jpg
  sol-pisos.jpg
  sol-rebaixamento.jpg
  sol-reparos.jpg
```

## Instrução para o Claude Code

Publique esta pasta como site estático, **sem alterar nenhum arquivo**:

- Não reescrever, minificar, "otimizar" nem converter o `index.html` para framework.
  Todo o CSS e o JavaScript estão dentro dele (obra montando ao rolar, comparador
  antes e depois, carrosséis com destaque no centro, filtros, formulário de orçamento).
- Manter a pasta `obras/` com os mesmos nomes de arquivo, no mesmo nível do `index.html`.
- Qualquer hospedagem estática serve: Vercel, Netlify, Cloudflare Pages, GitHub Pages,
  Hostinger. Diretório de publicação: a raiz desta pasta. Comando de build: nenhum.

Testar antes de subir: abrir com um servidor local, por exemplo
`npx serve .` ou `python3 -m http.server 8080`, e acessar http://localhost:8080.

## Dados que estão no código

- WhatsApp: (43) 3339-5705. Os links usam `wa.me/554333395705`
  (constante `WA` no script e nos links `href` dos botões).
- Região: Londrina e região.
- E-mail no rodapé: contato@mafraacabamentos.com.br (confirmar se é o e-mail real).
- Fontes: Montserrat, Barlow e Barlow Condensed, carregadas do Google Fonts (precisa de internet).
