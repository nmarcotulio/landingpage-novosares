# Landing Page — Novos Ares

Projeto de desenvolvimento de landing page para a **Novos Ares**, empresa de ar condicionado e climatização sediada em Brasília/DF.

## Sobre o Projeto

O objetivo é criar uma landing page profissional que reflita a identidade visual da marca e converta visitantes em clientes. O projeto é organizado em fases de mockup, onde múltiplos conceitos visuais são explorados antes da implementação final.

## Identidade Visual da Marca

| Elemento | Detalhe |
|---|---|
| **Nome** | NOVOS ARES |
| **Subtítulo** | AR CONDICIONADO E CLIMATIZAÇÃO |
| **Cor primária** | `#214099` — azul marinho profundo |
| **Cor secundária** | `#37C0D9` — ciano vibrante |
| **Cor neutra** | `#D0D0CE` — cinza suave |
| **Fontes** | Barlow Condensed (headlines) · Inter (corpo) |

## Serviços Representados

1. Instalação
2. Manutenção Preventiva
3. Limpeza e Higienização
4. Projetos de Arquitetura de Ar Condicionado
5. Vendas sob Demanda
6. Atendimento Técnico 24h

---

## Estrutura do Projeto

```
projeto-novosares/
├── ac-mockups/               # Mockups HTML estáticos
│   ├── index.html            # Índice de navegação entre mockups
│   │
│   ├── mockup-j-institucional.html   ← Direção principal escolhida
│   ├── mockup-k-blue-night.html
│   ├── mockup-l-brisa.html
│   │
│   └── (mockups anteriores — iterações descartadas)
│
├── identidade visual/        # Assets da marca
│   ├── ID VISUAL NOVOS ARES (editavel).pdf
│   └── IMG_7764.jpg.jpeg
│
├── exemplos de sites/        # Referências visuais
│   ├── exemplo knot.png
│   ├── links de exemplos ficticios.txt
│   └── links de exemplos reais.txt
│
└── README.md
```

---

## Mockups

### Direção Principal — Mockup J: Azul Institucional
**Arquivo:** `ac-mockups/mockup-j-institucional.html`

O mockup escolhido como direção de desenvolvimento. Dark mode permanente, voltado para o mercado corporativo e comercial.

**Características:**
- Dark mode fixo com paleta azul marinho profundo (`#0b1828`)
- Ar condicionado renderizado em CSS puro com animação de fluxo de ar frio
- Controle remoto interativo: liga/desliga, modos, temperatura, velocidade do fan, swing
- Display digital com 5 modos de operação (COMFORT, COOL, PURIFY, TURBO, NIGHT)
- Responsivo: 4 breakpoints (1200px / 900px / 768px / 480px)
- Seções: Nav · Hero · Trust Bar · Serviços · Por que Novos Ares · Depoimentos · CTA · Footer

### Mockup K: Blue Night
**Arquivo:** `ac-mockups/mockup-k-blue-night.html`

Conceito dark mode premium, editorial. Headlines enormes, foco em projetos de alto padrão.

### Mockup L: Brisa
**Arquivo:** `ac-mockups/mockup-l-brisa.html`

Conceito light mode amigável. Tons de azul-céu suaves, foco no público residencial.

---

## Tecnologias

- **HTML5 + CSS3 + JavaScript** — sem frameworks ou dependências
- **CSS Grid e Flexbox** para layout responsivo
- **`oklch()`** para gradientes perceptuais no AC renderizado em CSS
- **`clamp()`** para tipografia fluida
- **Intersection Observer API** para animações de entrada (fade-up)
- **Google Fonts:** Barlow Condensed · Inter · JetBrains Mono

## Como Visualizar

Abra qualquer arquivo `.html` diretamente no navegador. Não há servidor necessário — todos os assets são inline ou via CDN.

Para navegar entre os mockups, abra `ac-mockups/index.html`.

---

## Status

> **Em desenvolvimento** — Mockup J (Azul Institucional) selecionado como direção principal. Próximas etapas: refinamento visual, integração com formulário de contato e número real do WhatsApp.
