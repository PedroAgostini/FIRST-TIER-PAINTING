<div align="center">

<img src="android-chrome-192x192.png" alt="First Tier Painting" width="96">

# First Tier Painting

**Site institucional one page para uma empresa de pintura em Worcester, Massachusetts (EUA).**
Feito para converter tráfego pago em pedidos de orçamento por texto, ligação ou formulário.

[![Site](https://img.shields.io/badge/site-firsttierpainting.com-3363AC?style=for-the-badge)](https://firsttierpainting.com)
![HTML5](https://img.shields.io/badge/HTML5-121E30?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-121E30?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-121E30?style=for-the-badge&logo=javascript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-121E30?style=for-the-badge&logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-121E30?style=for-the-badge&logo=greensock&logoColor=white)

<br>

<img src="docs/preview-desktop.jpeg" alt="Hero do site no desktop" width="100%">

</div>

---

## Sobre o projeto

A First Tier Painting é uma empresa de pintura **operada pelos próprios donos**, com base em Worcester, MA, atendendo Central Massachusetts. O site foi construído para o público que chega pelo Meta Ads no celular: em uma tela, o visitante entende o problema (clima de New England estragando a pintura), vê o processo e já consegue pedir o orçamento.

O conceito visual nasce da **logo**: o pincel em forma de "F" nas cores navy e azul royal. Toda a página é tratada como um **leque de amostras de tinta**, com faixas de cor sólidas, bandas de rótulo com códigos como `FT-500 Tier Blue` e um furo de rebite, igual a uma cartela de cores de verdade.

<table>
  <tr>
    <td width="68%"><img src="docs/preview-3d.jpeg" alt="Seção 3D com a casa sendo repintada"></td>
    <td width="32%"><img src="docs/preview-mobile.jpeg" alt="Versão mobile"></td>
  </tr>
  <tr>
    <td align="center"><sub>Casa 3D repintada conforme o scroll</sub></td>
    <td align="center"><sub>Mobile com barra fixa de contato</sub></td>
  </tr>
</table>

## Destaques

| | Recurso | Como funciona |
|---|---|---|
| 🏠 | **Casa 3D (Three.js)** | Uma casa colonial de New England passa por quatro estados conforme o scroll: desgastada com neve, lavada, com primer e pintada. O visitante troca a cor da fachada nas amostras. |
| 🖌️ | **Pincel no scroll** | Na seção "How It Works", um pincel pinta os três passos com borda de cerdas. Tudo fica pintado quando a faixa chega ao meio da tela. |
| 📝 | **Orçamento em 3 passos** | Formulário com serviço, ZIP, prazo e contato preferido. O formulário rápido do hero já preenche o serviço e o ZIP. |
| 💬 | **Texto em primeiro lugar** | O cliente prefere SMS, então a barra fixa do mobile coloca **Text Us** como ação principal. |
| 🛡️ | **Antispam** | Campo oculto, tempo mínimo na página, interação real, bloqueio de links e espera de 1 minuto entre envios, mais o filtro do Web3Forms. |
| 🖼️ | **Galeria com zoom** | Mosaico de fotos reais com visualização em tela cheia, navegável pelo teclado. |
| 📱 | **Responsivo revisado** | Testado em 375, 390, 768, 1024, 1366 e 1920 px, além de celular deitado. |
| ♿ | **Acessibilidade** | Contraste WCAG AA, áreas de toque de 44 px, foco visível e versão sem animação para `prefers-reduced-motion`. |

## Identidade visual

<table>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20-121E30?style=flat-square" alt=""><br><b>Worcester Navy</b><br><code>#121E30</code></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20-1A3360?style=flat-square" alt=""><br><b>Elm Park</b><br><code>#1A3360</code></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20-3363AC?style=flat-square" alt=""><br><b>Tier Blue</b><br><code>#3363AC</code></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20-8FAAD6?style=flat-square" alt=""><br><b>Shore</b><br><code>#8FAAD6</code></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20-C9D7EC?style=flat-square" alt=""><br><b>Harbor Mist</b><br><code>#C9D7EC</code></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20-EAF0F8?style=flat-square" alt=""><br><b>Frost</b><br><code>#EAF0F8</code></td>
  </tr>
</table>

- **Tipografia:** [Lexend](https://fonts.google.com/specimen/Lexend) para títulos e textos, e [Lexend Zetta](https://fonts.google.com/specimen/Lexend+Zetta) para os códigos de cor, ecoando a tagline espaçada da logo.
- **Nomes de cor:** inspirados em lugares de Worcester (Elm Park, Lake Quinsigamond).
- **Textura:** grão fino de rolo de tinta nas seções e marca d'água do pincel em About, Reviews, FAQ e rodapé.

## Estrutura

```
FIRST-TIER-PAINTING/
├── index.html              # Página principal (/)
├── redirect.html           # Cartão de visitas digital (/redirect)
├── privacy-policy.html     # Política de privacidade (/privacy-policy)
├── terms-of-use.html       # Termos de uso (/terms-of-use)
├── 404.html                # Página de erro (/404)
├── clean-cache.php         # Limpa o cache do navegador (/clean-cache)
├── .htaccess               # URLs limpas, HTTPS, cache, segurança e antispam
├── robots.txt · sitemap.xml · llms.txt · humans.txt
├── site.webmanifest        # PWA: nome, cores e ícones
├── favicon.ico · *.png     # Favicons gerados a partir da logo
├── assets/
│   ├── css/styles.css      # Sistema visual da página principal
│   ├── css/pages.css       # Estilos de /404, /redirect e páginas legais
│   ├── js/main.js          # Menu, formulário, galeria e animações (GSAP)
│   ├── js/house3d.js       # Cena 3D da casa (Three.js, carregada sob demanda)
│   ├── js/antispam.js      # Proteção do formulário
│   ├── logo/               # Logos e ícones da marca
│   └── fotos/              # Fotos reais dos projetos do cliente
└── docs/                   # Imagens deste README
```

## Rodando localmente

Não há build. Qualquer servidor estático funciona:

```bash
# com Node
npx serve .

# ou com Python
python -m http.server 5500
```

Depois abra `http://localhost:5500`.

> As regras do `.htaccess` (URLs sem `.html`, página 404, cache) só funcionam em servidor **Apache**. O `clean-cache.php` precisa de PHP.

## Publicação

1. Envie todos os arquivos da raiz para a pasta pública do domínio (`public_html`).
2. Confirme que o HTTPS está ativo; o `.htaccess` redireciona tudo para `https://` e remove o `www`.
3. Depois de cada atualização, abra **`/clean-cache`** para ver a versão nova. Ao alterar CSS ou JS, troque o `?v=20261105` nas páginas para que todos os visitantes recebam os arquivos novos.

### Páginas e URLs limpas

Nenhuma URL do site mostra `.html`.

| Página | URL | Atalhos que redirecionam para ela |
|---|---|---|
| Principal | `/` | `/index`, `/index.html` |
| Cartão de visitas | `/redirect` | `/card`, `/links`, `/contact`, `/redirect.html` |
| Política de privacidade | `/privacy-policy` | `/privacy`, `/privacy-policy.html` |
| Termos de uso | `/terms-of-use` | `/terms`, `/terms-of-service`, `/terms-and-conditions` |
| Erro | `/404` | qualquer endereço inexistente mostra essa página com status 404 |

O `/redirect` é pensado para QR code no cartão de visitas, na van e na bio do Instagram: reúne site, Instagram, Facebook, telefone (com botão de SMS) e email.

## Configuração pendente

- [x] **Formulário:** `form01` envia para o **Web3Forms** (alerta por email) e para o **webhook** de leads ao mesmo tempo, com página de origem e UTMs dos anúncios. Chave e webhook ficam nos atributos `data-web3forms-key` e `data-webhook` do formulário no `index.html`.
- [x] **Reviews:** três depoimentos reais de clientes (Mark S., Sarah L. e Robert M.). Quando o Google Business Profile estiver ativo, vale linkar a página de avaliações.
- [ ] **Licença e seguro:** só usar "Licensed & Insured" depois que os documentos forem emitidos.
- [ ] **Facebook:** confirmar a URL da página (hoje `facebook.com/firsttierpainting`) no `index.html` e no `redirect.html` assim que ela for criada.
- [ ] **HSTS:** ativar a linha `Strict-Transport-Security` no `.htaccess` quando o HTTPS do domínio estiver confirmado.
- [ ] **Páginas legais:** os textos de Privacy Policy e Terms of Use são um modelo sólido para pequenas empresas nos EUA, mas não substituem a revisão de um advogado.

### Domínio

O site está configurado para **https://firsttierpainting.com** (canonical, Open Graph, dados estruturados, sitemap, robots e llms). O antigo host de teste `first.escolats.com.br` continua recebendo `X-Robots-Tag: noindex` pelo `.htaccess`, para não competir com o domínio oficial no Google.

## Contato do cliente

**First Tier Painting**: Worcester, MA 01607
📱 [(407) 305-1727](tel:+14073051727) · ✉️ [firsttierpainting.com@firsttierpainting.com](mailto:firsttierpainting.com@firsttierpainting.com) · 📷 [@firsttierpainting](https://www.instagram.com/firsttierpainting/)

---

<div align="center">

Desenvolvido por **[Eu Sou TS](https://eusouts.com.br/)**

</div>
