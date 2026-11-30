# Signorge

Site oficial da **Signorge**, estúdio independente de desenvolvimento web. O site apresenta os serviços do estúdio, uma seleção de projetos e o portfólio de Wesley Henrique, desenvolvedor responsável pelo projeto. A Signorge cria landing pages, sites institucionais, experiências web e software sob medida para empresas.

**Em produção** · [signorge.com.br](https://signorge.com.br)

## English summary

This is the official website of Signorge, an independent web development studio. It presents the studio's services and selected work alongside the professional portfolio of its developer, Wesley Henrique.

![Página inicial da Signorge em desktop, com a apresentação do estúdio, botões de contato e projetos, e a ilustração de um site](./public/projects/sobre/print-signorge.png)

## Funcionalidades

- Apresentação dos serviços e do processo de trabalho do estúdio.
- Carrossel de projetos com visualização ampliada em diálogo e menu responsivo.
- Perfil profissional de Wesley Henrique e projetos em destaque na página [Sobre](https://signorge.com.br/sobre).
- Contato por WhatsApp e e-mail, política de privacidade e página 404 personalizada.

## Tecnologias e arquitetura

O site usa **Next.js 16 com App Router**, **React 19**, **TypeScript 5** e **Tailwind CSS 4**, com **Node.js 24** no build e no servidor. Os componentes de interface usam shadcn/ui e Base UI, com Motion nas animações, Swiper no carrossel e Lucide nos ícones. ESLint e Prettier apoiam a análise e a formatação do código.

As páginas são pré-renderizadas. Componentes cliente cuidam de interações como o menu móvel, o carrossel e as animações. O conteúdo é versionado no código, o que dispensa banco de dados e API própria.

| Diretório     | Responsabilidade                                       |
| ------------- | ------------------------------------------------------ |
| `app/`        | Rotas, layout global, estilos e metadados              |
| `components/` | Seções de página, componentes de interface e ícones    |
| `data/`       | Dados de projetos, perfil, contato e metadados do site |
| `public/`     | Imagens, logotipos e outros recursos estáticos         |

O projeto usa `next/image` para imagens e `next/font` para servir Inter e Sora. A interface inclui indicadores de foco e adapta animações à preferência por movimento reduzido. O SEO técnico inclui URLs canônicas, metadados de compartilhamento por rota, dados estruturados em JSON-LD, `sitemap.xml` e `robots.txt`.

## Desempenho

Resultados do PageSpeed Insights no site em produção, em **30/11/2026**. As duas medições foram feitas em laboratório com Lighthouse 13.6.0, Moto G Power emulado e conexão 4G lenta. A seção de experiência dos usuários do PageSpeed estava sem dados de campo nas duas capturas.

| Métrica               | Inicial (`/`) | Sobre (`/sobre`) |
| --------------------- | ------------: | ---------------: |
| Desempenho            |           100 |               93 |
| Acessibilidade        |           100 |              100 |
| Práticas recomendadas |           100 |              100 |
| SEO                   |           100 |              100 |
| LCP                   |         1,0 s |            3,2 s |

A nota de acessibilidade resulta da auditoria automatizada do Lighthouse.

[Relatório móvel da página inicial (PNG)](./docs/page-speed/signorge-mobile.png) · [Relatório móvel da página Sobre (PNG)](./docs/page-speed/signorge-sobre-mobile.png)

## Execução local

Use **Node.js 24** e **npm**. As instruções se destinam a pessoas autorizadas nos termos da [licença](./LICENSE.md). A aplicação dispensa credenciais e arquivo `.env` para execução local. A instalação de dependências e a obtenção das fontes Inter e Sora durante a compilação precisam de acesso à internet.

Na raiz do repositório, instale as dependências e inicie o servidor de desenvolvimento.

```sh
npm ci
npm run dev
```

Abra [localhost:3000](http://localhost:3000).

Para executar o build de produção localmente, encerre o servidor de desenvolvimento e rode os comandos abaixo.

```sh
npm run build
npm start
```

O script `postbuild` copia `public/` e `.next/static/` para `.next/standalone/`. O comando `npm start` executa o servidor gerado nesse diretório, também acessível em `http://localhost:3000` por padrão. Use `npm run lint` para verificar o código com ESLint.

## Produção e CI/CD

**Visitante → Cloudflare → Nginx → Next.js standalone**

A aplicação roda em uma VPS da Oracle Cloud Infrastructure com Ubuntu em ARM64. O Nginx atua como proxy reverso em um container separado e acessa a aplicação pela rede interna do Docker. O Dockerfile usa build multi-stage com Docker Hardened Images e executa a saída standalone com um usuário sem privilégios de root. O Compose do repositório conecta o serviço a uma rede Docker externa ao Compose e depende do proxy para fornecer acesso web. [Dockerfile](./Dockerfile) · [Compose](./compose.yaml)

Em pushes para `main`, o GitHub Actions faz o build nativo em ARM64, publica a imagem no GitHub Container Registry (GHCR) com as tags `production` e o SHA do commit e aciona o deploy na VPS via SSH com chave dedicada e execução restrita. [Workflow de deploy](./.github/workflows/deploy.yml)

## Segurança, monitoramento e privacidade

A Cloudflare fornece DNS com DNSSEC, CDN, proxy e proteção do tráfego. O HTTPS até a origem usa Cloudflare Origin CA com SSL/TLS Full (strict). O tráfego web na origem é restrito aos endereços IP da Cloudflare, com atualização automática da lista. A aplicação define a Content Security Policy (CSP), e o ambiente de produção aplica HSTS.

O Cloudflare Web Analytics acompanha acesso e desempenho com medições de usuários reais (RUM). Os serviços envolvidos e o tratamento de dados são descritos na [Política de Privacidade](https://signorge.com.br/politica-de-privacidade).

## Licença e direitos autorais / License & Copyright

**Português · © 2026 Signorge. Todos os direitos reservados.**

Este repositório contém o código-fonte, o design e os materiais proprietários do site oficial da Signorge. O uso, a cópia, a modificação, a distribuição, o sublicenciamento, a venda, a implantação e a criação de obras derivadas exigem autorização prévia por escrito do titular, para o projeto no todo ou em parte, observados os direitos assegurados pela legislação aplicável. A visualização e o fork pelo GitHub seguem os Termos de Serviço da plataforma. Componentes e dependências de terceiros seguem suas próprias licenças. Para solicitar autorização, entre em contato pelos canais oficiais da Signorge. [Licença integral](./LICENSE.md)

**English · © 2026 Signorge. All rights reserved.**

This repository contains the proprietary source code, design, and materials for the official Signorge website. Use, copying, modification, distribution, sublicensing, sale, deployment, and creation of derivative works based on the project, in whole or in part, require prior written permission from the copyright holder, subject to rights protected by applicable law. Viewing and forking on GitHub are subject to GitHub's Terms of Service. Third-party components and dependencies remain subject to their own licenses. For permission requests, contact Signorge through its official channels. [Full license](./LICENSE.md)
