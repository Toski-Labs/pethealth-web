# Pawta — site

Site do Pawta, o app da Toski Labs para cuidar da saúde do pet (vacinas, remédios, consultas, peso e lembretes): apresentação do app, suporte e política de privacidade, em português e inglês.

No ar em **https://pawta.toski-labs.com.br**

O app se chamava PetHealthTracker. O endereço antigo, `pethealth.toski-labs.com.br`, responde 301 para a mesma página no novo.

## Stack

- [Astro 7](https://astro.build) + TypeScript (strict), site 100% estático
- Tailwind CSS 4 (via `@tailwindcss/vite`)
- [Toski DS](https://toski-labs.github.io/toski-ds/) (`@toski-labs/ds`, tema `pawta`): tokens, ícones e componentes React renderizados só no build, sem JavaScript no navegador
- Fonte Outfit servida pelo próprio site (`@fontsource-variable/outfit`)
- Firebase Hosting, projeto `toski-labs`: site `pawta-toskilabs` (target `pawta`, o site) e `pethealth-toskilabs` (target `pethealth`, só os 301 do endereço antigo, pasta `redirect/`)
- Firebase Remote Config só para as datas especiais (Halloween, Natal), baixado depois da página carregar e no máximo a cada 12 h

Sem cookies e sem analytics.

## Rodando

Precisa de Node 22.12 ou mais novo.

| Comando                   | O que faz                                                    |
| :------------------------ | :----------------------------------------------------------- |
| `npm install`             | Instala as dependências                                      |
| `npm run dev`             | Servidor local em `localhost:4321`                           |
| `npm run build`           | Gera o site em `dist/` (antes, gera ícones e cards OG do DS) |
| `npm run preview`         | Abre o `dist/` localmente, igual ao publicado                |
| `npm run ci`              | Todas as checagens que precisam passar antes de um PR        |
| `npm run deploy`          | Gera o site e publica o site `pawta`                         |
| `npm run deploy:redirect` | Publica os 301 do endereço antigo (site `pethealth`)         |

`npm run ci` roda `astro check`, build, `check:csp` (sem `style=` inline, hashes da CSP), `check:datas`, `check:seo` (inclui o sitemap: exatamente as 6 páginas), `check:links`, `check:redirects` (os 301 do `firebase.json`), `check:cache`, `check:jsonld`, axe e Lighthouse CI. Na primeira vez: `npx playwright install chromium`.

## Publicando

O deploy é manual; o CI do GitHub só roda as checagens no PR.

```sh
npm run deploy           # npm run build && firebase deploy --only hosting:pawta
npm run deploy:redirect  # firebase deploy --only hosting:pethealth
```

A primeira vez: `npm install -g firebase-tools` e `firebase login`. Os targets ficam no `.firebaserc`; cache, URLs limpas e os 301 ficam no `firebase.json`.

## Páginas

Português:

- https://pawta.toski-labs.com.br
- https://pawta.toski-labs.com.br/suporte
- https://pawta.toski-labs.com.br/privacidade

Inglês:

- https://pawta.toski-labs.com.br/en
- https://pawta.toski-labs.com.br/en/support
- https://pawta.toski-labs.com.br/en/privacy

A 404 é bilíngue e fica fora do sitemap. O `pawta-toskilabs.web.app` continua respondendo, mas o endereço oficial é o `pawta.toski-labs.com.br`.

## App Store

Os endereços cadastrados no App Store Connect. Não mudar estas rotas.

| Campo                   | Português                                   | Inglês                                     |
| :---------------------- | :------------------------------------------ | :----------------------------------------- |
| Política de privacidade | https://pawta.toski-labs.com.br/privacidade | https://pawta.toski-labs.com.br/en/privacy |
| Suporte                 | https://pawta.toski-labs.com.br/suporte     | https://pawta.toski-labs.com.br/en/support |

## Sites da Toski Labs

- Toski Labs: https://toski-labs.com.br
- Pawta: https://pawta.toski-labs.com.br
- Koti: https://koti.toski-labs.com.br

Plano, decisões e pendências do site: [`docs/PLANO.md`](docs/PLANO.md).
