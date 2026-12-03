# 💻 Portfólio Pessoal | Samuel.dev

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Portfólio pessoal bilíngue (**PT / EN**) desenvolvido para apresentar minha trajetória acadêmica em **Ciência da Computação**, experiência prática em **Suporte de TI**, certificações técnicas e projetos desenvolvidos nas áreas de **Desenvolvimento Web, Mobile e IoT**.

🔗 **Acesse o projeto online:** [https://carvalh0-samuel.github.io/Portfolio/](https://carvalh0-samuel.github.io/Portfolio/)

---

## 📷 Captura de Tela

![Prévia do Portfólio Samuel.dev](assets/portfolio.png)

---

## ✨ Funcionalidades

- **Suporte Bilíngue (`PT / EN`):** Seletor dinâmico de idioma no cabeçalho com persistência via `localStorage`, traduzindo em tempo real toda a interface, navegação, seções, cards de projetos, modal, formulários, atributos ARIA e notificações.
- **Tema Claro e Escuro (Dark Mode):** Alternância dinâmica entre temas com detecção automática da preferência do sistema operacional, persistência via `localStorage` e carregamento síncrono no `<head>` para evitar *flash* de tela branca (*FOUC*).
- **Identidade Visual & Responsividade:** Paleta em tons de roxo, violeta e fúcsia, layout adaptado para dispositivos móveis, tablets e desktops (incluindo menu mobile e *ScrollSpy* na navegação) e estilos otimizados para impressão (`@media print`).
- **Acessibilidade (a11y):** Link de atalho para o conteúdo principal, navegação completa por teclado (`focus-visible`), *focus trap* no modal, atributos semânticos e ARIA (`role="dialog"`, `aria-modal`, `aria-expanded`, `aria-pressed`, `aria-live`), fechamento pela tecla `Esc` e bloqueio de rolagem do fundo enquanto o modal está ativo.
- **Download Direto do Currículo:** Botão de acesso rápido na seção inicial para baixar o currículo atualizado em PDF (no idioma selecionado) com *fallback* para impressão otimizada.
- **Vitrine Interativa de Projetos:**
  - Filtro dinâmico por categoria (**Todos**, **Mobile**, **Web** e **IoT / Hardware**).
  - Modal detalhado com descrição completa, tecnologias utilizadas e link direto para o repositório no GitHub.
  - Ilustrações vetoriais (`SVG`) como *fallback* automático caso alguma imagem não seja carregada.
- **Contato Seguro & Anti-Spam:**
  - Formulário assíncrono integrado à **FormSubmit API** (sem necessidade de back-end) com validação visual de campos, proteção *honeypot*, *timeout* via `AbortController` e redirecionamento automático para o Gmail Web em ambientes locais.
  - Proteção de dados contra *scrapers* (telefone parcialmente oculto com exibição sob demanda e montagem dinâmica de e-mail e WhatsApp em tempo de execução).
  - Cópia rápida de e-mail via `Clipboard API` com notificação *toast*.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 Semântico & SEO** (metatags descritivas, Open Graph, Twitter Cards, dados estruturados `Schema.org JSON-LD` e favicon SVG customizado)
- **Tailwind CSS** (via CDN com configuração estendida de fonte e modo escuro por classe)
- **JavaScript (ES6+)** (arquitetura modular encapsulada via `IIFE`, manipulação segura do DOM, delegação de eventos, `IntersectionObserver`, internacionalização `i18n`, `Clipboard API`, `AbortController` e requisições `fetch`)
- **Lucide Icons & SVGs Customizados**
- **Google Fonts** (`Inter`)
- **FormSubmit API** (envio assíncrono de mensagens do formulário de contato)

---

## 📬 Contato

- **LinkedIn:** [linkedin.com/in/carvalho-samuel](https://linkedin.com/in/carvalho-samuel)
- **GitHub:** [github.com/carvalh0-samuel](https://github.com/carvalh0-samuel)
- **E-mail:** samuelcarvalho1976@gmail.com
- **Localização:** Distrito Federal, Brasil

---

Desenvolvido por **Samuel Marinho de Carvalho**.
