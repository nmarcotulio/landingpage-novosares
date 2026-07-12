<h1 align="center">Novos Ares — Landing Page</h1>

<p align="center">
  Landing page profissional para a <strong>Novos Ares Ar Condicionado e Climatização</strong>, empresa sediada em Brasília/DF.
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black">
  <img alt="Status" src="https://img.shields.io/badge/status-em%20desenvolvimento-orange">
</p>

---

## Sobre o Projeto

Landing page desenvolvida para converter visitantes em clientes da Novos Ares, empresa especializada em ar condicionado e climatização em Brasília/DF. O projeto é organizado em fases de mockup — múltiplos conceitos visuais explorados antes da implementação final.

---

## Identidade Visual

| Elemento | Detalhe |
|---|---|
| **Nome** | NOVOS ARES |
| **Subtítulo** | AR CONDICIONADO E CLIMATIZAÇÃO |
| **Cor primária** | `#214099` — azul marinho profundo |
| **Cor secundária** | `#37C0D9` — ciano vibrante |
| **Cor neutra** | `#D0D0CE` — cinza suave |
| **Fontes** | Barlow Condensed (headlines) · Inter (corpo) |

---

## Serviços

1. Instalação
2. Manutenção Preventiva
3. Limpeza e Higienização
4. Projetos de Arquitetura de Ar Condicionado
5. Vendas sob Demanda
6. Atendimento Técnico 24h

---

## Estrutura do Projeto

```
landingpage-novosares/
├── ac-mockups/
│   ├── index.html                      # Índice de navegação entre mockups
│   ├── mockup-j-institucional.html     ← Direção principal escolhida
│   ├── mockup-k-blue-night.html
│   └── mockup-l-brisa.html
├── identidade visual/                  # Assets da marca
└── README.md
```

---

## Mockups

### Mockup J — Azul Institucional *(direção selecionada)*
Dark mode permanente com paleta azul marinho. Foco no mercado corporativo e comercial.

**Destaques técnicos:**
- Ar condicionado renderizado em **CSS puro** com animação de fluxo de ar
- Controle remoto interativo (liga/desliga, modos, temperatura, fan speed)
- Display digital com 5 modos: COMFORT · COOL · PURIFY · TURBO · NIGHT
- Responsivo com 4 breakpoints (1200px / 900px / 768px / 480px)
- Animações de entrada com **Intersection Observer API**

### Mockup K — Blue Night
Conceito dark mode premium, editorial. Headlines grandes, foco em projetos de alto padrão.

### Mockup L — Brisa
Conceito light mode, tons de azul-céu. Foco no público residencial.

---

## Tecnologias

- **HTML5 + CSS3 + JavaScript** — sem frameworks ou dependências externas
- **CSS Grid e Flexbox** — layout responsivo
- **`oklch()`** — gradientes perceptuais no AC renderizado em CSS
- **`clamp()`** — tipografia fluida
- **Intersection Observer API** — animações de entrada
- **Google Fonts** — Barlow Condensed · Inter · JetBrains Mono

---

## Como Visualizar

```bash
git clone https://github.com/nmarcotulio/landingpage-novosares
```

Abra `ac-mockups/index.html` no navegador para navegar entre os mockups. Não requer servidor ou dependências.

---

## Status

> **Em desenvolvimento** — Mockup J selecionado como direção principal. Próximas etapas: refinamento visual, integração com formulário de contato e WhatsApp.

---

Projeto desenvolvido por **Marco Túlio Nogueira** para cliente real em Brasília/DF.
