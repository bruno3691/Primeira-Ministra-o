# Primeira Ministração

[![HTML5](https://img.shields.io/badge/HTML5-static%20site-E34F26)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-responsive-1572B6)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Live demo](https://img.shields.io/badge/demo-Vercel-black)](https://primeiraministracao.vercel.app/)

A lightweight, responsive website in Brazilian Portuguese that introduces a digital Bible-based public speaking preparation kit. The repository also serves as a practical example of a static landing page built with semantic HTML and CSS, without a frontend framework or build pipeline.

**Live website:** https://primeiraministracao.vercel.app/

## Features

- Responsive layouts for mobile and desktop screens.
- Semantic HTML, keyboard focus indicators, image alternative text and a skip-to-content link.
- Native HTML FAQ disclosure elements and support for reduced-motion preferences.
- WebP images for the product cover and sample preview.
- Static architecture suitable for simple hosting and local development.
- Product information and an external checkout link in the source code.

## Getting started

Clone the repository:

```bash
git clone https://github.com/bruno3691/PrimeiraMinistracao.git
cd PrimeiraMinistracao
```

Open `index.html` in your browser, or run a local HTTP server if Python 3 is installed:

```bash
python3 -m http.server 8000
```

Visit http://localhost:8000. No package installation, API keys or build step is required to render the static page. The external checkout is a separate service; do not make real purchases when testing.

## Project structure

```text
PrimeiraMinistracao/
├── assets/          # Image assets referenced by the page
├── amostra.webp     # Sample image in the repository root
├── capa.webp        # Cover image in the repository root
├── index.html       # Page structure and content
└── styles.css      # Layout, typography and responsive styles
```

## Contributing

Feedback and proposed improvements are welcome. Please open a GitHub issue to report a bug or discuss a change. For code contributions:

1. Fork the repository and create a descriptive branch.
2. Make a focused change and explain its purpose.
3. Check the page on mobile and desktop, including keyboard navigation.
4. Open a pull request with a summary and screenshots when relevant.

Do not include credentials, personal customer information or unauthorized third-party content in contributions.

## Proposed roadmap

- Add automated HTML validation and broken-link checks.
- Review accessibility and performance with browser auditing tools.
- Separate reusable page components from product-specific content and assets.
- Document deployment and customization for future maintainers.
- Clarify licensing for the source code and product assets separately.

These are proposed improvements, not completed features.

## License and content

The repository is publicly visible, but no open-source license has been identified for the current source code. Public visibility alone does not grant permission to reuse, redistribute or modify the code or product assets outside the permissions provided by applicable law and GitHub's terms. The paid digital kit is separate from this repository.

## Maintainer

Bruno Alves Santos — [@bruno3691](https://github.com/bruno3691)

## Sobre o projeto (PT-BR)

O Primeira Ministração é um site estático e responsivo que apresenta um material digital de apoio à preparação de mensagens bíblicas. O repositório reúne a estrutura HTML, os estilos CSS e imagens da página. Sugestões de melhoria podem ser apresentadas pelas Issues do GitHub.
