<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ateliê do Martelinho | Funilaria e Pintura Automotiva em Presidente Prudente – SP</title>
  <meta name="description" content="Funilaria e pintura automotiva em Presidente Prudente – SP. Recuperação de amassados, riscos, para-choques e retoques de pintura com precisão e acabamento impecável no Ateliê do Martelinho." />
  <meta name="keywords" content="Funilaria em Presidente Prudente, Pintura automotiva em Presidente Prudente, Funilaria e pintura em Presidente Prudente, Recuperação de amassados em Presidente Prudente, Ateliê do Martelinho" />
  <meta name="robots" content="index, follow" />
  <meta name="theme-color" content="#09090B" />

  <!-- Open Graph / Compartilhamento -->
  <meta property="og:type" content="website" />
  <meta property="og:locale" content="pt_BR" />
  <meta property="og:title" content="Ateliê do Martelinho | Funilaria e Pintura Automotiva em Presidente Prudente" />
  <meta property="og:description" content="Cuidado em cada detalhe, precisão no acabamento e atenção ao seu veículo. Solicite sua avaliação pelo WhatsApp." />
  <meta property="og:image" content="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=1200&q=80" />

  <!-- Google Fonts: Barlow Condensed (Editorial Display) + Manrope (UI & Corpo) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,500;0,600;0,700;0,800;1,500&family=Manrope:wght@300;400;500;600;700&display=swap" rel="stylesheet" />

  <!-- FontAwesome 6 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" crossorigin="anonymous" referrerpolicy="no-referrer" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            graphite: '#18181B',
            deep: '#09090B',
            gold: '#EAB308',
            goldHover: '#CA8A04',
            softwhite: '#FAFAFA',
            metallic: '#A1A1AA',
          },
          fontFamily: {
            display: ['"Barlow Condensed"', 'sans-serif'],
            sans: ['"Manrope"', 'sans-serif'],
          },
          letterSpacing: {
            editorial: '0.18em',
            tightest: '-0.03em',
          }
        }
      }
    };
  </script>

  <!-- Dados Estruturados JSON-LD (Negócio Local Automotivo) -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "AutoBodyShop",
    "name": "Ateliê do Martelinho",
    "description": "Especialista em funilaria e pintura automotiva, recuperação de amassados, riscos, arranhões, para-choques e retoques de pintura em Presidente Prudente – SP.",
    "telephone": "+55-18-99691-7311",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Rua Dário Machado Campos, 116",
      "addressLocality": "Presidente Prudente",
      "addressRegion": "SP",
      "addressCountry": "BR"
    },
    "areaServed": {
      "@type": "City",
      "name": "Presidente Prudente"
    },
    "priceRange": "Sob consulta",
    "knowsAbout": [
      "Funilaria automotiva",
      "Pintura automotiva",
      "Recuperação de amassados",
      "Recuperação de riscos e arranhões",
      "Recuperação de para-choques",
      "Retoques de pintura"
    ]
  }
  </script>

  <style>
    /* ==========================================================================
       DESIGN SYSTEM & ESTILOS AUTORAIS — ATELIÊ DO MARTELINHO
       ========================================================================== */
    :root {
      --bg-deep: #09090B;
      --bg-graphite: #18181B;
      --accent-gold: #EAB308;
      --text-light: #FAFAFA;
      --text-muted: #A1A1AA;
    }

    * {
      box-sizing: border-box;
    }

    html {
      background-color: var(--bg-deep);
      color: var(--text-light);
      font-family: 'Manrope', sans-serif;
      scroll-behavior: smooth;
    }

    body {
      overflow-x: hidden;
      background-color: var(--bg-deep);
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    /* Seleção de texto personalizada */
    ::selection {
      background-color: #EAB308;
      color: #09090B;
    }

    /* Linhas arquitetônicas sutis inspiradas em vincos de carroceria */
    .bodyline-grid {
      background-image: linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
      background-size: 25% 100%;
    }

    .bodyline-grid-light {
      background-image: linear-gradient(to right, rgba(9, 9, 11, 0.04) 1px, transparent 1px);
      background-size: 25% 100%;
    }

    /* Corte angular automotivo sutil em elementos de destaque */
    .chamfer-tr {
      clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 0 100%);
    }

    /* Cabeçalho transição sólida ao rolar */
    .header-transparent {
      background-color: transparent;
      border-bottom: 1px solid rgba(250, 250, 250, 0.12);
    }

    .header-scrolled {
      background-color: rgba(9, 9, 11, 0.96);
      border-bottom: 1px solid rgba(250, 250, 250, 0.08);
      backdrop-filter: blur(8px);
    }

    /* Microinteração de sublinhado editorial no menu */
    .nav-link {
      position: relative;
      padding-bottom: 4px;
    }

    .nav-link::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0%;
      height: 1.5px;
      background-color: #EAB308;
      transition: width 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .nav-link:hover::after,
    .nav-link.active::after {
      width: 100%;
    }

    .nav-link.active {
      color: #FAFAFA;
    }

    /* Animação discreta em imagens */
    .photo-frame {
      overflow: hidden;
    }

    .photo-frame img {
      transition: transform 0.85s cubic-bezier(0.16, 1, 0.3, 1), filter 0.6s ease;
    }

    .photo-frame:hover img {
      transform: scale(1.035);
    }

    /* Revelação progressiva ao rolar */
    .reveal {
      opacity: 0;
      transform: translateY(22px);
      transition: opacity 0.75s cubic-bezier(0.16, 1, 0.3, 1), transform 0.75s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Comparador Antes & Depois */
    .ba-container {
      position: relative;
      user-select: none;
      touch-action: pan-y;
      overflow: hidden;
    }

    .ba-before-layer {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      clip-path: inset(0 50% 0 0);
      will-change: clip-path;
    }

    .ba-divider {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 50%;
      width: 2px;
      background-color: #EAB308;
      transform: translateX(-50%);
      pointer-events: none;
      z-index: 20;
    }

    .ba-handle {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 48px;
      height: 48px;
      background-color: #09090B;
      border: 2px solid #EAB308;
      color: #FAFAFA;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: ew-resize;
      z-index: 30;
      transition: background-color 0.2s ease, transform 0.2s ease;
    }

    .ba-container:hover .ba-handle,
    .ba-container.dragging .ba-handle {
      background-color: #EAB308;
      color: #09090B;
    }

    /* Accordion FAQ */
    .faq-answer {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .faq-item[aria-expanded="true"] .faq-answer {
      grid-template-rows: 1fr;
    }

    .faq-answer-inner {
      overflow: hidden;
    }

    .faq-icon {
      transition: transform 0.3s ease;
    }

    .faq-item[aria-expanded="true"] .faq-icon {
      transform: rotate(45deg);
      color: #EAB308;
    }

    /* Respeito à preferência de movimento reduzido */
    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
      .reveal {
        opacity: 1 !important;
        transform: none !important;
        transition: none !important;
      }
      .photo-frame img,
      .nav-link::after,
      .faq-answer,
      .faq-icon {
        transition: none !important;
      }
    }
  </style>
</head>
<body class="bg-deep text-softwhite selection:bg-gold selection:text-deep pb-16 md:pb-0">

  <!-- ==========================================================================
       CONFIGURAÇÃO CENTRALIZADA DE DADOS COMERCIAIS E CONTEÚDO
       Edite este bloco para atualizar dados, imagens, horário ou avaliações.
       ========================================================================== -->
  <script>
    const ATELIE_CONFIG = {
      empresa: "Ateliê do Martelinho",
      segmento: "Funilaria e pintura automotiva",
      cidade: "Presidente Prudente – SP",
      endereco: "Rua Dário Machado Campos, 116",
      whatsappNumero: "5518996917311",
      whatsappExibicao: "(18) 99691-7311",
      mensagemPadrao: "Olá! Acessei o site do Ateliê do Martelinho e gostaria de solicitar um orçamento para meu veículo.",
      googleMapsQuery: "https://www.google.com/maps/search/?api=1&query=Rua+D%C3%A1rio+Machado+Campos,+116,+Presidente+Prudente+-+SP",
      googleMapsEmbed: "https://maps.google.com/maps?q=Rua%20D%C3%A1rio%20Machado%20Campos,%20116,%20Presidente%20Prudente%20-%20SP&t=&z=16&ie=UTF8&iwloc=&output=embed",

      // Horário de funcionamento: deixe vazio ("") até confirmar, ou preencha ex: "Segunda a Sexta, das 08h às 18h"
      horarioFuncionamento: "",

      // Redes sociais: adicione URLs reais quando disponíveis; deixe vazio para manter oculto
      redesSociais: {
        instagram: "",
        facebook: ""
      },

      // Link oficial do perfil no Google para avaliações (deixe vazio até inserir o link real)
      googleReviewsUrl: "",

      // Avaliações reais do Google: insira objetos reais no array abaixo para ativar a exibição pública.
      // Enquanto estiver vazio ([]), nenhum depoimento fictício será exibido.
      avaliacoesReais: [
        /* Exemplo de estrutura quando houver avaliações reais do Google:
        {
          autor: "Nome Real do Cliente",
          estrelas: 5,
          comentario: "Texto real publicado no Google.",
          data: "Mês/Ano"
        }
        */
      ],

      // Serviços especializados
      servicos: [
        {
          numero: "01",
          titulo: "Funilaria automotiva",
          descricao: "Recuperação de partes danificadas da carroceria, buscando preservar as características originais do veículo.",
          condicao: "Orçamento sob consulta",
          imagem: "https://images.unsplash.com/photo-1619642751034-765dfdf7c58e?auto=format&fit=crop&w=1000&q=80",
          alt: "Imagem ilustrativa de trabalho técnico em carroceria automotiva",
          legendaImagem: "Imagem ilustrativa — substitua por foto real da oficina"
        },
        {
          numero: "02",
          titulo: "Pintura automotiva",
          descricao: "Renovação da pintura com atenção à tonalidade, ao brilho e à uniformidade do acabamento.",
          condicao: "Solicite uma avaliação",
          imagem: "https://images.unsplash.com/photo-1607860108855-64acf2078ed9?auto=format&fit=crop&w=1000&q=80",
          alt: "Imagem ilustrativa de acabamento em pintura automotiva de alto brilho",
          legendaImagem: "Imagem ilustrativa — substitua por foto real da oficina"
        },
        {
          numero: "03",
          titulo: "Recuperação de amassados",
          descricao: "Correção de deformações na carroceria, conforme avaliação das condições do veículo.",
          condicao: "Orçamento sob consulta",
          imagem: "https://images.unsplash.com/photo-1580273916550-e323be2ae537?auto=format&fit=crop&w=1000&q=80",
          alt: "Imagem ilustrativa de painel lateral de veículo com alinhamento preservado",
          legendaImagem: "Imagem ilustrativa — substitua por foto real da oficina"
        },
        {
          numero: "04",
          titulo: "Recuperação de riscos e arranhões",
          descricao: "Tratamento de danos estéticos que comprometem a aparência do veículo.",
          condicao: "Solicite uma avaliação",
          imagem: "https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1000&q=80",
          alt: "Imagem ilustrativa de superfície automotiva preta com reflexo nítido",
          legendaImagem: "Imagem ilustrativa — substitua por foto real da oficina"
        },
        {
          numero: "05",
          titulo: "Recuperação de para-choques",
          descricao: "Reparação de danos estéticos em para-choques, conforme avaliação técnica.",
          condicao: "Orçamento sob consulta",
          imagem: "https://images.unsplash.com/photo-1542362567-b07e54358753?auto=format&fit=crop&w=1000&q=80",
          alt: "Imagem ilustrativa de dianteira e para-choque automotivo restaurado",
          legendaImagem: "Imagem ilustrativa — substitua por foto real da oficina"
        },
        {
          numero: "06",
          titulo: "Retoques de pintura",
          descricao: "Correção localizada de imperfeições, buscando preservar a harmonia visual do veículo.",
          condicao: "Solicite uma avaliação",
          imagem: "https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=1000&q=80",
          alt: "Imagem ilustrativa de detalhamento e nivelamento de pintura automotiva",
          legendaImagem: "Imagem ilustrativa — substitua por foto real da oficina"
        }
      ],

      // Galeria de trabalhos (espaços preparados para fotografias reais do Ateliê do Martelinho)
      galeria: [
        {
          src: "https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=1200&q=85",
          titulo: "Alinhamento e reflexo de carroceria",
          categoria: "Referência visual — espaço reservado para registro real",
          proporcao: "md:col-span-7 md:row-span-2 aspect-[4/3] md:aspect-auto md:h-[540px]"
        },
        {
          src: "https://images.unsplash.com/photo-1605559424843-9e4c228bf1c2?auto=format&fit=crop&w=900&q=85",
          titulo: "Acabamento de superfície e verniz",
          categoria: "Referência visual — espaço reservado para registro real",
          proporcao: "md:col-span-5 aspect-[4/3] md:h-[258px]"
        },
        {
          src: "https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=900&q=85",
          titulo: "Detalhamento de vincos laterais",
          categoria: "Referência visual — espaço reservado para registro real",
          proporcao: "md:col-span-5 aspect-[4/3] md:h-[258px]"
        },
        {
          src: "https://images.unsplash.com/photo-1544636331-e26879cd4d9b?auto=format&fit=crop&w=900&q=85",
          titulo: "Uniformidade de tonalidade em pintura",
          categoria: "Referência visual — espaço reservado para registro real",
          proporcao: "md:col-span-4 aspect-[4/3] md:h-[300px]"
        },
        {
          src: "https://images.unsplash.com/photo-1502877338535-766e1452684a?auto=format&fit=crop&w=1100&q=85",
          titulo: "Recuperação estética frontal",
          categoria: "Referência visual — espaço reservado para registro real",
          proporcao: "md:col-span-8 aspect-[16/10] md:h-[300px]"
        }
      ],

      // Perguntas Frequentes (FAQ)
      faq: [
        {
          pergunta: "Como posso solicitar um orçamento?",
          resposta: "Você pode clicar em qualquer botão de orçamento aqui no site ou preencher o formulário rápido na seção de contato. Seus dados são direcionados diretamente para o nosso WhatsApp (18) 99691-7311 para iniciarmos o atendimento."
        },
        {
          pergunta: "Posso enviar fotos do veículo pelo WhatsApp?",
          resposta: "Sim. O envio de fotos nítidas e de diferentes ângulos da área afetada facilita a pré-análise inicial pela nossa equipe e agiliza o atendimento."
        },
        {
          pergunta: "Quanto custa um serviço de funilaria e pintura?",
          resposta: "Cada veículo possui características próprias e cada dano exige uma intervenção específica. Por isso, trabalhamos com orçamento sob consulta, definido após avaliação individual das condições do veículo."
        },
        {
          pergunta: "Qual é o prazo para realização do serviço?",
          resposta: "O prazo varia de acordo com a extensão dos danos, a necessidade de funilaria, preparação e pintura. Após avaliar o veículo, informamos a previsão de entrega com transparência."
        },
        {
          pergunta: "É possível recuperar pequenos amassados?",
          resposta: "Sim. Realizamos avaliação técnica para identificar a melhor abordagem na recuperação de amassados, riscos, arranhões e imperfeições localizadas na lataria ou nos para-choques."
        },
        {
          pergunta: "Onde está localizado o Ateliê do Martelinho?",
          resposta: "Estamos localizados na Rua Dário Machado Campos, 116, em Presidente Prudente – SP. Você pode traçar a rota diretamente pelo mapa disponível na seção de localização."
        }
      ]
    };

    function buildWhatsAppLink(customMessage) {
      const text = encodeURIComponent(customMessage || ATELIE_CONFIG.mensagemPadrao);
      return `https://wa.me/${ATELIE_CONFIG.whatsappNumero}?text=${text}`;
    }
  </script>

  <!-- ==========================================================================
       4.1. HEADER PREMIUM (INTEGRADO À HERO & SÓLIDO AO ROLAR)
       ========================================================================== -->
  <header id="main-header" class="fixed top-0 left-0 right-0 z-50 header-transparent transition-all duration-300">
    <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 h-20 lg:h-24 flex items-center justify-between">
      <!-- Logotipo Conceitual Exclusivo (SVG inspiração linhas de carroceria) -->
      <a href="#inicio" class="flex items-center gap-3.5 group focus:outline-none" aria-label="Ateliê do Martelinho - Início">
        <div class="w-10 h-10 border border-softwhite/20 bg-graphite/80 flex items-center justify-center group-hover:border-gold transition-colors">
          <svg width="24" height="24" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <!-- Silhueta arquitetônica de vinco automotivo -->
            <path d="M3 21C7.5 14.5 14 11 29 10" stroke="#FAFAFA" stroke-width="2" stroke-linecap="square"/>
            <path d="M6 24.5C11.5 20.5 18 18.5 28 18" stroke="#EAB308" stroke-width="2" stroke-linecap="square"/>
            <path d="M12 7L17 12" stroke="#EAB308" stroke-width="1.75" stroke-linecap="square"/>
          </svg>
        </div>
        <div class="flex flex-col leading-none">
          <span class="font-display font-bold text-xl sm:text-2xl tracking-wider uppercase text-softwhite">
            Ateliê do <span class="text-gold">Martelinho</span>
          </span>
          <span class="text-[10px] uppercase tracking-[0.22em] text-metallic mt-1">
            Funilaria &amp; Pintura
          </span>
        </div>
      </a>

      <!-- Navegação Desktop -->
      <nav class="hidden lg:flex items-center gap-9" aria-label="Navegação principal">
        <a href="#inicio" data-nav="inicio" class="nav-link active text-xs uppercase tracking-[0.16em] font-medium text-metallic hover:text-softwhite transition-colors">Início</a>
        <a href="#servicos" data-nav="servicos" class="nav-link text-xs uppercase tracking-[0.16em] font-medium text-metallic hover:text-softwhite transition-colors">Serviços</a>
        <a href="#sobre" data-nav="sobre" class="nav-link text-xs uppercase tracking-[0.16em] font-medium text-metallic hover:text-softwhite transition-colors">Sobre</a>
        <a href="#galeria" data-nav="galeria" class="nav-link text-xs uppercase tracking-[0.16em] font-medium text-metallic hover:text-softwhite transition-colors">Galeria</a>
        <a href="#contato" data-nav="contato" class="nav-link text-xs uppercase tracking-[0.16em] font-medium text-metallic hover:text-softwhite transition-colors">Contato</a>
      </nav>

      <!-- CTA Header + Botão Menu Mobile -->
      <div class="flex items-center gap-4">
        <a href="#orcamento" class="hidden sm:inline-flex items-center gap-2.5 bg-gold hover:bg-goldHover text-deep font-semibold text-xs uppercase tracking-[0.14em] px-5 py-3 chamfer-tr transition-colors">
          <span>Solicitar orçamento</span>
          <i class="fa-solid fa-arrow-up-right-from-square text-[10px]" aria-hidden="true"></i>
        </a>

        <button id="mobile-menu-btn" type="button" class="lg:hidden w-11 h-11 border border-softwhite/20 flex items-center justify-center text-softwhite hover:border-gold hover:text-gold transition-colors" aria-label="Abrir menu" aria-expanded="false" aria-controls="mobile-menu">
          <i id="mobile-menu-icon" class="fa-solid fa-bars text-lg" aria-hidden="true"></i>
        </button>
      </div>
    </div>

    <!-- Menu Mobile Funcional -->
    <div id="mobile-menu" class="hidden lg:hidden bg-deep border-b border-softwhite/10 px-5 pt-4 pb-8">
      <nav class="flex flex-col divide-y divide-softwhite/10" aria-label="Navegação mobile">
        <a href="#inicio" class="mobile-nav-link py-3.5 text-sm uppercase tracking-[0.16em] text-softwhite hover:text-gold transition-colors">Início</a>
        <a href="#servicos" class="mobile-nav-link py-3.5 text-sm uppercase tracking-[0.16em] text-softwhite hover:text-gold transition-colors">Serviços</a>
        <a href="#sobre" class="mobile-nav-link py-3.5 text-sm uppercase tracking-[0.16em] text-softwhite hover:text-gold transition-colors">Sobre</a>
        <a href="#galeria" class="mobile-nav-link py-3.5 text-sm uppercase tracking-[0.16em] text-softwhite hover:text-gold transition-colors">Galeria</a>
        <a href="#contato" class="mobile-nav-link py-3.5 text-sm uppercase tracking-[0.16em] text-softwhite hover:text-gold transition-colors">Contato</a>
      </nav>
      <div class="mt-6 pt-5 border-t border-softwhite/10 flex flex-col gap-3">
        <a href="#orcamento" class="mobile-nav-link w-full text-center bg-gold text-deep font-bold text-xs uppercase tracking-[0.15em] py-3.5 chamfer-tr">
          Solicitar orçamento
        </a>
        <p class="text-xs text-metallic text-center">
          Rua Dário Machado Campos, 116 • Presidente Prudente – SP
        </p>
      </div>
    </div>
  </header>

  <main>
    <!-- ==========================================================================
         4.2. HERO SECTION CINEMATOGRÁFICA
         ========================================================================== -->
    <section id="inicio" class="relative min-h-[92vh] lg:min-h-screen flex items-center pt-24 pb-16 overflow-hidden bg-deep">
      <!-- Fotografia automotiva de fundo com tratamento editorial escuro -->
      <div class="absolute inset-0 z-0">
        <img
          src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=2000&q=85"
          alt="Veículo com acabamento de pintura automotiva impecável em ambiente controlado"
          width="2000"
          height="1333"
          fetchpriority="high"
          class="w-full h-full object-cover object-center opacity-55"
        />
        <!-- Camadas de contraste editorial para legibilidade absoluta à esquerda -->
        <div class="absolute inset-0 bg-gradient-to-r from-deep via-deep/85 to-deep/30"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-deep via-transparent to-deep/60"></div>
      </div>

      <!-- Linhas verticais sutis de referência arquitetônica -->
      <div class="absolute inset-0 bodyline-grid pointer-events-none z-0"></div>

      <!-- Conteúdo Editorial Alinhado à Esquerda -->
      <div class="relative z-10 max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 w-full">
        <div class="max-w-2xl">
          <div class="inline-flex items-center gap-3 mb-6">
            <span class="w-8 h-[2px] bg-gold"></span>
            <span class="text-xs uppercase tracking-[0.22em] text-metallic font-medium">
              Presidente Prudente – SP
            </span>
          </div>

          <h1 class="font-display font-bold text-5xl sm:text-6xl lg:text-7xl xl:text-[5.25rem] uppercase leading-[0.96] tracking-tight text-softwhite">
            Seu carro merece voltar à melhor forma.
          </h1>

          <p class="mt-6 text-base sm:text-lg text-metallic leading-relaxed max-w-xl font-normal">
            Funilaria e pintura automotiva em Presidente Prudente. Cuidado em cada detalhe, precisão no acabamento e atenção ao seu veículo.
          </p>

          <div class="mt-9 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
            <a href="#orcamento" class="inline-flex items-center justify-center gap-3 bg-gold hover:bg-goldHover text-deep font-bold text-xs sm:text-sm uppercase tracking-[0.14em] px-8 py-4 chamfer-tr transition-colors">
              <span>Solicitar orçamento</span>
              <i class="fa-solid fa-arrow-right text-xs" aria-hidden="true"></i>
            </a>
            <a href="#servicos" class="inline-flex items-center justify-center gap-3 border border-softwhite/25 hover:border-gold text-softwhite hover:text-gold font-medium text-xs sm:text-sm uppercase tracking-[0.14em] px-7 py-4 transition-colors">
              <span>Conhecer nossos serviços</span>
            </a>
          </div>
        </div>
      </div>

      <!-- Indicador Elegante de Rolagem -->
      <a href="#credibilidade" aria-label="Rolar para conhecer mais" class="hidden md:flex absolute bottom-8 left-1/2 -translate-x-1/2 z-10 flex-col items-center gap-2 text-metallic hover:text-gold transition-colors group">
        <span class="text-[10px] uppercase tracking-[0.24em]">Explorar</span>
        <span class="w-[1px] h-8 bg-softwhite/25 relative overflow-hidden">
          <span class="block w-full h-1/2 bg-gold"></span>
        </span>
      </a>
    </section>

    <!-- ==========================================================================
         4.3. FAIXA DE CREDIBILIDADE (HORIZONTAL MINIMALISTA)
         ========================================================================== -->
    <section id="credibilidade" class="bg-graphite border-y border-softwhite/10">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 divide-y sm:divide-y-0 sm:divide-x divide-softwhite/10">
          <div class="py-6 sm:px-6 first:pl-0 flex items-center gap-3.5">
            <i class="fa-solid fa-user-check text-gold text-sm" aria-hidden="true"></i>
            <span class="text-xs sm:text-sm uppercase tracking-[0.12em] font-medium text-softwhite">Atendimento personalizado</span>
          </div>
          <div class="py-6 sm:px-6 flex items-center gap-3.5">
            <i class="fa-solid fa-crosshairs text-gold text-sm" aria-hidden="true"></i>
            <span class="text-xs sm:text-sm uppercase tracking-[0.12em] font-medium text-softwhite">Cuidado em cada detalhe</span>
          </div>
          <div class="py-6 sm:px-6 flex items-center gap-3.5">
            <i class="fa-solid fa-layer-group text-gold text-sm" aria-hidden="true"></i>
            <span class="text-xs sm:text-sm uppercase tracking-[0.12em] font-medium text-softwhite">Qualidade no acabamento</span>
          </div>
          <div class="py-6 sm:px-6 last:pr-0 flex items-center gap-3.5">
            <i class="fa-solid fa-file-signature text-gold text-sm" aria-hidden="true"></i>
            <span class="text-xs sm:text-sm uppercase tracking-[0.12em] font-medium text-softwhite">Orçamento sob consulta</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ==========================================================================
         4.4. SERVIÇOS ESPECIALIZADOS (EDITORIAL, NUMERAÇÃO E FOTOGRAFIAS)
         ========================================================================== -->
    <section id="servicos" class="py-20 lg:py-28 bg-deep relative bodyline-grid">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <!-- Cabeçalho da Seção -->
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 pb-12 border-b border-softwhite/10 reveal">
          <div>
            <div class="flex items-center gap-3 mb-3">
              <span class="w-6 h-[2px] bg-gold"></span>
              <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Especialidades</span>
            </div>
            <h2 class="font-display font-bold text-4xl sm:text-5xl lg:text-6xl uppercase tracking-tight text-softwhite">
              Cuidado e precisão em cada detalhe.
            </h2>
          </div>
          <p class="text-sm text-metallic max-w-md leading-relaxed">
            Soluções dedicadas exclusivamente à estética e à integridade visual da carroceria do seu veículo. Valores definidos mediante avaliação técnica individual.
          </p>
        </div>

        <!-- Lista Editorial de Serviços (Injetada via JS a partir de ATELIE_CONFIG) -->
        <div id="servicos-container" class="divide-y divide-softwhite/10"></div>
      </div>
    </section>

    <!-- ==========================================================================
         4.5. COMPARADOR INTERATIVO DE ANTES E DEPOIS
         ========================================================================== -->
    <section id="comparador" class="py-20 lg:py-28 bg-graphite border-t border-softwhite/10">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
          <!-- Coluna Editorial Esquerda -->
          <div class="lg:col-span-4 reveal">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-6 h-[2px] bg-gold"></span>
              <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Resultado Visual</span>
            </div>
            <h2 class="font-display font-bold text-4xl sm:text-5xl uppercase tracking-tight text-softwhite leading-[1.02]">
              A diferença está nos detalhes.
            </h2>
            <p class="mt-5 text-sm sm:text-base text-metallic leading-relaxed">
              Arraste o controle sobre a imagem para visualizar o contraste entre uma superfície com desgaste visual e o acabamento nivelado após o processo de recuperação estética e pintura.
            </p>
            <div class="mt-6 p-4 border-l-2 border-gold bg-deep/60">
              <p class="text-xs text-metallic leading-relaxed">
                <strong class="text-softwhite uppercase tracking-wider block mb-1">Nota de demonstração</strong>
                Imagens ilustrativas utilizadas para demonstrar a funcionalidade interativa. Espaço preparado para inserir fotografias reais de antes e depois do Ateliê do Martelinho.
              </p>
            </div>
          </div>

          <!-- Comparador Interativo Direita -->
          <div class="lg:col-span-8 reveal">
            <div
              id="ba-slider"
              class="ba-container aspect-[16/10] w-full border border-softwhite/15 bg-deep"
              role="slider"
              tabindex="0"
              aria-label="Comparador interativo de antes e depois"
              aria-valuemin="0"
              aria-valuemax="100"
              aria-valuenow="50"
            >
              <!-- Camada DEPOIS (Base 100%) -->
              <img
                src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=1400&q=85"
                alt="Exemplo demonstrativo: veículo após recuperação estética e acabamento de pintura"
                width="1400"
                height="875"
                loading="lazy"
                class="w-full h-full object-cover object-center block pointer-events-none"
              />

              <!-- Camada ANTES (Recortada via clip-path sincronizado) -->
              <div id="ba-before" class="ba-before-layer">
                <img
                  src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=1400&q=85"
                  alt="Exemplo demonstrativo: superfície antes da recuperação estética"
                  width="1400"
                  height="875"
                  loading="lazy"
                  style="filter: grayscale(85%) contrast(78%) brightness(72%) sepia(14%);"
                  class="w-full h-full object-cover object-center block pointer-events-none"
                />
                <!-- Textura sutil simulando opacidade/desgaste antes do tratamento -->
                <div class="absolute inset-0 bg-deep/25 pointer-events-none"></div>
              </div>

              <!-- Identificadores Antes e Depois -->
              <span class="absolute top-4 left-4 z-10 bg-deep/90 border border-softwhite/20 px-3.5 py-1.5 text-[11px] font-semibold uppercase tracking-[0.18em] text-metallic pointer-events-none">
                Antes (Demonstrativo)
              </span>
              <span class="absolute top-4 right-4 z-10 bg-deep/90 border border-gold/60 px-3.5 py-1.5 text-[11px] font-semibold uppercase tracking-[0.18em] text-gold pointer-events-none">
                Depois (Demonstrativo)
              </span>

              <!-- Linha Divisória e Controle Deslizante -->
              <div id="ba-divider" class="ba-divider">
                <div class="ba-handle" aria-hidden="true">
                  <i class="fa-solid fa-arrows-left-right text-sm"></i>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==========================================================================
         4.6. SOBRE A EMPRESA (CONTRASTE CLARO EDITORIAL & COMPOSIÇÃO ASSIMÉTRICA)
         ========================================================================== -->
    <section id="sobre" class="py-20 lg:py-28 bg-softwhite text-deep relative bodyline-grid-light">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          <!-- Fotografia Assimétrica Esquerda -->
          <div class="lg:col-span-6 reveal">
            <div class="relative">
              <div class="photo-frame bg-graphite aspect-[4/3]">
                <img
                  src="https://images.unsplash.com/photo-1607860108855-64acf2078ed9?auto=format&fit=crop&w=1200&q=85"
                  alt="Imagem ilustrativa de acabamento minucioso em pintura automotiva"
                  width="1200"
                  height="900"
                  loading="lazy"
                  class="w-full h-full object-cover"
                />
              </div>
              <!-- Detalhe gráfico arquitetônico em dourado -->
              <div class="hidden sm:block absolute -bottom-4 -right-4 w-32 h-32 border-r-2 border-b-2 border-gold pointer-events-none"></div>
              <p class="mt-2.5 text-[11px] uppercase tracking-[0.14em] text-zinc-500">
                Imagem ilustrativa — espaço reservado para foto institucional do Ateliê do Martelinho
              </p>
            </div>
          </div>

          <!-- Conteúdo Institucional Direita -->
          <div class="lg:col-span-6 reveal">
            <div class="flex items-center gap-3 mb-4">
              <span class="w-8 h-[2px] bg-gold"></span>
              <span class="text-xs uppercase tracking-[0.2em] text-zinc-600 font-semibold">Sobre o Ateliê</span>
            </div>

            <h2 class="font-display font-bold text-4xl sm:text-5xl lg:text-6xl uppercase tracking-tight text-deep leading-[1.02]">
              Mais do que reparar. Cuidar.
            </h2>

            <div class="mt-6 space-y-5 text-base sm:text-lg text-zinc-700 leading-relaxed">
              <p>
                No Ateliê do Martelinho, cada veículo recebe uma atenção especial. Trabalhamos com funilaria e pintura automotiva, buscando recuperar a estética do seu carro com cuidado, precisão e respeito aos detalhes.
              </p>
              <p>
                Nosso propósito é oferecer um atendimento próximo, transparente e comprometido com a qualidade de cada serviço.
              </p>
            </div>

            <div class="mt-9 pt-8 border-t border-zinc-200 flex flex-wrap items-center justify-between gap-4">
              <div>
                <span class="block text-xs uppercase tracking-[0.16em] text-zinc-500">Atendimento local</span>
                <span class="font-display font-bold text-xl uppercase text-deep">Presidente Prudente – SP</span>
              </div>
              <a href="#orcamento" class="inline-flex items-center gap-3 bg-deep hover:bg-graphite text-softwhite font-semibold text-xs uppercase tracking-[0.15em] px-6 py-3.5 chamfer-tr transition-colors">
                <span>Falar com a equipe</span>
                <i class="fa-solid fa-arrow-right text-gold text-xs" aria-hidden="true"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==========================================================================
         4.7. COMO FUNCIONA O ATENDIMENTO (LINHA HORIZONTAL DESKTOP / VERTICAL MOBILE)
         ========================================================================== -->
    <section id="como-funciona" class="py-20 lg:py-28 bg-deep border-t border-softwhite/10">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="max-w-2xl mb-14 reveal">
          <div class="flex items-center gap-3 mb-3">
            <span class="w-6 h-[2px] bg-gold"></span>
            <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Jornada de Atendimento</span>
          </div>
          <h2 class="font-display font-bold text-4xl sm:text-5xl uppercase tracking-tight text-softwhite">
            Simples, direto e transparente.
          </h2>
        </div>

        <!-- Linha do tempo responsiva -->
        <div class="relative">
          <!-- Linha Horizontal Desktop -->
          <div class="hidden lg:block absolute top-6 left-0 right-0 h-[1px] bg-softwhite/15" aria-hidden="true"></div>

          <div class="grid grid-cols-1 lg:grid-cols-4 gap-10 lg:gap-8">
            <!-- Passo 01 -->
            <div class="relative pl-10 lg:pl-0 border-l lg:border-l-0 border-softwhite/15 reveal">
              <div class="w-3 h-3 bg-gold absolute -left-[6.5px] top-1.5 lg:static lg:w-12 lg:h-12 lg:bg-graphite lg:border lg:border-gold lg:flex lg:items-center lg:justify-center lg:mb-6">
                <span class="hidden lg:inline font-display font-bold text-base text-gold">01</span>
              </div>
              <span class="lg:hidden font-display font-bold text-sm text-gold uppercase tracking-wider block mb-1">01.</span>
              <h3 class="font-display font-bold text-2xl uppercase tracking-wide text-softwhite">
                01. Entre em contato
              </h3>
              <p class="mt-2.5 text-sm text-metallic leading-relaxed">
                Envie uma mensagem pelo WhatsApp.
              </p>
            </div>

            <!-- Passo 02 -->
            <div class="relative pl-10 lg:pl-0 border-l lg:border-l-0 border-softwhite/15 reveal">
              <div class="w-3 h-3 bg-gold absolute -left-[6.5px] top-1.5 lg:static lg:w-12 lg:h-12 lg:bg-graphite lg:border lg:border-softwhite/25 lg:flex lg:items-center lg:justify-center lg:mb-6">
                <span class="hidden lg:inline font-display font-bold text-base text-softwhite">02</span>
              </div>
              <span class="lg:hidden font-display font-bold text-sm text-gold uppercase tracking-wider block mb-1">02.</span>
              <h3 class="font-display font-bold text-2xl uppercase tracking-wide text-softwhite">
                02. Apresente seu veículo
              </h3>
              <p class="mt-2.5 text-sm text-metallic leading-relaxed">
                Compartilhe fotos e informações sobre os danos.
              </p>
            </div>

            <!-- Passo 03 -->
            <div class="relative pl-10 lg:pl-0 border-l lg:border-l-0 border-softwhite/15 reveal">
              <div class="w-3 h-3 bg-gold absolute -left-[6.5px] top-1.5 lg:static lg:w-12 lg:h-12 lg:bg-graphite lg:border lg:border-softwhite/25 lg:flex lg:items-center lg:justify-center lg:mb-6">
                <span class="hidden lg:inline font-display font-bold text-base text-softwhite">03</span>
              </div>
              <span class="lg:hidden font-display font-bold text-sm text-gold uppercase tracking-wider block mb-1">03.</span>
              <h3 class="font-display font-bold text-2xl uppercase tracking-wide text-softwhite">
                03. Receba uma avaliação
              </h3>
              <p class="mt-2.5 text-sm text-metallic leading-relaxed">
                A empresa analisa a situação e orienta sobre o serviço necessário.
              </p>
            </div>

            <!-- Passo 04 -->
            <div class="relative pl-10 lg:pl-0 border-l lg:border-l-0 border-softwhite/15 reveal">
              <div class="w-3 h-3 bg-gold absolute -left-[6.5px] top-1.5 lg:static lg:w-12 lg:h-12 lg:bg-graphite lg:border lg:border-softwhite/25 lg:flex lg:items-center lg:justify-center lg:mb-6">
                <span class="hidden lg:inline font-display font-bold text-base text-softwhite">04</span>
              </div>
              <span class="lg:hidden font-display font-bold text-sm text-gold uppercase tracking-wider block mb-1">04.</span>
              <h3 class="font-display font-bold text-2xl uppercase tracking-wide text-softwhite">
                04. Realize o serviço
              </h3>
              <p class="mt-2.5 text-sm text-metallic leading-relaxed">
                Combine diretamente com a equipe os detalhes do atendimento.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==========================================================================
         4.8. GALERIA DE TRABALHOS (GRID ASSIMÉTRICO + LIGHTBOX FUNCIONAL)
         ========================================================================== -->
    <section id="galeria" class="py-20 lg:py-28 bg-graphite border-t border-softwhite/10">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-12 reveal">
          <div>
            <div class="flex items-center gap-3 mb-3">
              <span class="w-6 h-[2px] bg-gold"></span>
              <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Portfólio Visual</span>
            </div>
            <h2 class="font-display font-bold text-4xl sm:text-5xl uppercase tracking-tight text-softwhite">
              Acabamento e estética automotiva.
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-metallic max-w-md leading-relaxed">
            Clique em qualquer fotografia para ampliar. As imagens exibidas atualmente são referências ilustrativas e estão preparadas para substituição pelos registros reais do Ateliê do Martelinho.
          </p>
        </div>

        <!-- Grid Assimétrico Masonry -->
        <div id="galeria-grid" class="grid grid-cols-1 md:grid-cols-12 gap-5 reveal"></div>
      </div>
    </section>

    <!-- ==========================================================================
         4.9. AVALIAÇÕES DE CLIENTES (ESTRUTURA PREPARADA PARA GOOGLE REVIEWS REAIS)
         Permanece oculta até que avaliacoesReais possua registros verdadeiros.
         ========================================================================== -->
    <section id="avaliacoes" class="hidden py-20 lg:py-24 bg-deep border-t border-softwhite/10" aria-label="Avaliações de clientes">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-6 mb-12">
          <div>
            <div class="flex items-center gap-3 mb-3">
              <span class="w-6 h-[2px] bg-gold"></span>
              <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Avaliações no Google</span>
            </div>
            <h2 class="font-display font-bold text-4xl sm:text-5xl uppercase tracking-tight text-softwhite">
              Experiência de quem confia no nosso trabalho.
            </h2>
          </div>
          <a id="google-reviews-link" href="#" target="_blank" rel="noopener noreferrer" class="hidden inline-flex items-center gap-2.5 border border-softwhite/20 hover:border-gold px-5 py-3 text-xs uppercase tracking-[0.15em] text-softwhite hover:text-gold transition-colors">
            <i class="fa-brands fa-google text-gold" aria-hidden="true"></i>
            <span>Ver avaliações no Google</span>
          </a>
        </div>
        <div id="avaliacoes-grid" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
      </div>
    </section>

    <!-- ==========================================================================
         4.10. PERGUNTAS FREQUENTES (FAQ ACCORDION MINIMALISTA)
         ========================================================================== -->
    <section id="faq" class="py-20 lg:py-28 bg-deep border-t border-softwhite/10">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
          <div class="lg:col-span-4 reveal">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-6 h-[2px] bg-gold"></span>
              <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Dúvidas Frequentes</span>
            </div>
            <h2 class="font-display font-bold text-4xl sm:text-5xl uppercase tracking-tight text-softwhite leading-[1.04]">
              Informações claras antes do atendimento.
            </h2>
            <p class="mt-4 text-sm text-metallic leading-relaxed">
              Caso tenha alguma dúvida específica sobre o estado do seu veículo, nossa equipe está à disposição pelo WhatsApp.
            </p>
          </div>

          <div id="faq-container" class="lg:col-span-8 divide-y divide-softwhite/10 border-y border-softwhite/10 reveal"></div>
        </div>
      </div>
    </section>

    <!-- ==========================================================================
         4.11. CONTATO, FORMULÁRIO DE ORÇAMENTO E LOCALIZAÇÃO (GOOGLE MAPS)
         ========================================================================== -->
    <section id="contato" class="py-20 lg:py-28 bg-graphite border-t border-softwhite/10">
      <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-14">
          <!-- Coluna Esquerda: Informações Comerciais + Mapa -->
          <div class="lg:col-span-6 flex flex-col justify-between reveal">
            <div>
              <div class="flex items-center gap-3 mb-3">
                <span class="w-6 h-[2px] bg-gold"></span>
                <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Localização e Contato</span>
              </div>
              <h2 class="font-display font-bold text-4xl sm:text-5xl uppercase tracking-tight text-softwhite">
                Ateliê do Martelinho
              </h2>

              <div class="mt-7 space-y-5 text-sm sm:text-base">
                <div class="flex items-start gap-4">
                  <i class="fa-solid fa-location-dot text-gold mt-1" aria-hidden="true"></i>
                  <div>
                    <span class="block text-xs uppercase tracking-[0.16em] text-metallic">Endereço</span>
                    <p class="text-softwhite font-medium mt-0.5">Rua Dário Machado Campos, 116</p>
                    <p class="text-metallic">Presidente Prudente – SP</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <i class="fa-brands fa-whatsapp text-gold mt-1" aria-hidden="true"></i>
                  <div>
                    <span class="block text-xs uppercase tracking-[0.16em] text-metallic">WhatsApp Oficial</span>
                    <p class="text-softwhite font-medium mt-0.5">(18) 99691-7311</p>
                  </div>
                </div>

                <!-- Área preparada para horário de funcionamento (sem inventar horários) -->
                <div class="flex items-start gap-4">
                  <i class="fa-regular fa-clock text-gold mt-1" aria-hidden="true"></i>
                  <div>
                    <span class="block text-xs uppercase tracking-[0.16em] text-metallic">Horário de atendimento</span>
                    <p id="horario-texto" class="text-metallic mt-0.5">
                      Consulte a disponibilidade de atendimento diretamente pelo WhatsApp.
                    </p>
                  </div>
                </div>
              </div>

              <!-- Botões de Ação Direta -->
              <div class="mt-8 flex flex-wrap gap-3.5">
                <a id="btn-contato-whatsapp" href="#" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2.5 bg-gold hover:bg-goldHover text-deep font-bold text-xs uppercase tracking-[0.14em] px-6 py-3.5 chamfer-tr transition-colors">
                  <i class="fa-brands fa-whatsapp text-sm" aria-hidden="true"></i>
                  <span>Conversar pelo WhatsApp</span>
                </a>
                <a id="btn-como-chegar" href="#" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2.5 border border-softwhite/25 hover:border-gold text-softwhite hover:text-gold font-medium text-xs uppercase tracking-[0.14em] px-6 py-3.5 transition-colors">
                  <i class="fa-solid fa-diamond-turn-right text-xs" aria-hidden="true"></i>
                  <span>Como chegar</span>
                </a>
              </div>
            </div>

            <!-- Mapa Integrado do Google Maps -->
            <div class="mt-9 border border-softwhite/15 bg-deep h-64 sm:h-72 w-full overflow-hidden">
              <iframe
                id="google-map-iframe"
                title="Mapa de localização do Ateliê do Martelinho em Presidente Prudente - SP"
                src="https://maps.google.com/maps?q=Rua%20D%C3%A1rio%20Machado%20Campos,%20116,%20Presidente%20Prudente%20-%20SP&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0; filter: grayscale(35%) invert(90%) contrast(92%);"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Coluna Direita: Formulário Simplificado de Solicitação de Orçamento -->
          <div id="orcamento" class="lg:col-span-6 scroll-mt-28 reveal">
            <div class="bg-deep border border-softwhite/12 p-7 sm:p-10">
              <div class="flex items-center gap-3 mb-3">
                <span class="w-6 h-[2px] bg-gold"></span>
                <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Orçamento Direto</span>
              </div>
              <h3 class="font-display font-bold text-3xl sm:text-4xl uppercase tracking-tight text-softwhite">
                Solicitar avaliação pelo WhatsApp
              </h3>
              <p class="mt-2.5 text-sm text-metallic leading-relaxed">
                Preencha os campos abaixo para iniciar uma conversa com as informações do seu veículo já organizadas.
              </p>

              <form id="quote-form" class="mt-7 space-y-5" novalidate>
                <!-- Campo Nome -->
                <div>
                  <label for="cliente-nome" class="block text-xs uppercase tracking-[0.14em] text-metallic mb-2">
                    Seu nome <span class="text-gold">*</span>
                  </label>
                  <input
                    type="text"
                    id="cliente-nome"
                    name="nome"
                    required
                    placeholder="Ex: Carlos Eduardo"
                    class="w-full bg-graphite border border-softwhite/15 focus:border-gold focus:outline-none px-4 py-3.5 text-sm text-softwhite placeholder:text-zinc-500 transition-colors"
                  />
                  <p id="erro-nome" class="hidden mt-1.5 text-xs text-gold">Por favor, informe seu nome.</p>
                </div>

                <!-- Campo Modelo do Veículo -->
                <div>
                  <label for="cliente-veiculo" class="block text-xs uppercase tracking-[0.14em] text-metallic mb-2">
                    Modelo e ano do veículo <span class="text-gold">*</span>
                  </label>
                  <input
                    type="text"
                    id="cliente-veiculo"
                    name="veiculo"
                    required
                    placeholder="Ex: Honda Civic 2021"
                    class="w-full bg-graphite border border-softwhite/15 focus:border-gold focus:outline-none px-4 py-3.5 text-sm text-softwhite placeholder:text-zinc-500 transition-colors"
                  />
                  <p id="erro-veiculo" class="hidden mt-1.5 text-xs text-gold">Por favor, informe o modelo do veículo.</p>
                </div>

                <!-- Seleção do Tipo de Serviço -->
                <div>
                  <label for="cliente-servico" class="block text-xs uppercase tracking-[0.14em] text-metallic mb-2">
                    Serviço desejado <span class="text-gold">*</span>
                  </label>
                  <div class="relative">
                    <select
                      id="cliente-servico"
                      name="servico"
                      required
                      class="w-full appearance-none bg-graphite border border-softwhite/15 focus:border-gold focus:outline-none px-4 py-3.5 pr-10 text-sm text-softwhite transition-colors"
                    >
                      <option value="">Selecione um serviço</option>
                      <option value="Funilaria automotiva">01 — Funilaria automotiva</option>
                      <option value="Pintura automotiva">02 — Pintura automotiva</option>
                      <option value="Recuperação de amassados">03 — Recuperação de amassados</option>
                      <option value="Recuperação de riscos e arranhões">04 — Recuperação de riscos e arranhões</option>
                      <option value="Recuperação de para-choques">05 — Recuperação de para-choques</option>
                      <option value="Retoques de pintura">06 — Retoques de pintura</option>
                      <option value="Avaliação geral estética">Avaliação geral estética</option>
                    </select>
                    <i class="fa-solid fa-chevron-down text-xs text-metallic absolute right-4 top-1/2 -translate-y-1/2 pointer-events-none" aria-hidden="true"></i>
                  </div>
                  <p id="erro-servico" class="hidden mt-1.5 text-xs text-gold">Selecione o tipo de serviço desejado.</p>
                </div>

                <!-- Campo Descrição do Dano -->
                <div>
                  <label for="cliente-descricao" class="block text-xs uppercase tracking-[0.14em] text-metallic mb-2">
                    Descrição do dano <span class="text-gold">*</span>
                  </label>
                  <textarea
                    id="cliente-descricao"
                    name="descricao"
                    rows="3"
                    required
                    placeholder="Descreva brevemente onde está o dano (ex: amassado na porta dianteira direita ou risco no para-choque traseiro)."
                    class="w-full bg-graphite border border-softwhite/15 focus:border-gold focus:outline-none px-4 py-3.5 text-sm text-softwhite placeholder:text-zinc-500 transition-colors resize-y"
                  ></textarea>
                  <p id="erro-descricao" class="hidden mt-1.5 text-xs text-gold">Descreva brevemente o dano no veículo.</p>
                </div>

                <button
                  type="submit"
                  class="w-full inline-flex items-center justify-center gap-3 bg-gold hover:bg-goldHover text-deep font-bold text-xs sm:text-sm uppercase tracking-[0.15em] py-4 px-6 chamfer-tr transition-colors cursor-pointer"
                >
                  <i class="fa-brands fa-whatsapp text-base" aria-hidden="true"></i>
                  <span>Solicitar orçamento no WhatsApp</span>
                </button>

                <p class="text-[11px] text-metallic text-center leading-relaxed">
                  Ao clicar, você será redirecionado para o WhatsApp oficial do Ateliê do Martelinho. Você também poderá anexar fotos do veículo diretamente na conversa.
                </p>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==========================================================================
         4.12. CTA FINAL MARCANTE
         ========================================================================== -->
    <section class="relative py-24 lg:py-32 bg-deep overflow-hidden border-t border-softwhite/10">
      <div class="absolute inset-0 z-0">
        <img
          src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1800&q=80"
          alt="Veículo esportivo escuro com brilho de pintura automotiva"
          width="1800"
          height="1100"
          loading="lazy"
          class="w-full h-full object-cover object-center opacity-35"
        />
        <div class="absolute inset-0 bg-gradient-to-t from-deep via-deep/85 to-deep/75"></div>
      </div>

      <div class="relative z-10 max-w-4xl mx-auto px-5 sm:px-8 text-center reveal">
        <span class="inline-block w-10 h-[2px] bg-gold mb-6"></span>
        <h2 class="font-display font-bold text-4xl sm:text-6xl lg:text-7xl uppercase tracking-tight text-softwhite leading-[0.98]">
          Seu carro merece esse cuidado.
        </h2>
        <p class="mt-5 text-base sm:text-lg text-metallic max-w-xl mx-auto leading-relaxed">
          Entre em contato, envie fotos do seu veículo e solicite uma avaliação.
        </p>
        <div class="mt-9">
          <a id="btn-cta-final" href="#" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-3 bg-gold hover:bg-goldHover text-deep font-bold text-xs sm:text-sm uppercase tracking-[0.15em] px-9 py-4 chamfer-tr transition-colors">
            <i class="fa-brands fa-whatsapp text-base" aria-hidden="true"></i>
            <span>Solicitar meu orçamento</span>
          </a>
        </div>
      </div>
    </section>
  </main>

  <!-- ==========================================================================
       4.13. RODAPÉ ELEGANTE E ORGANIZADO
       ========================================================================== -->
  <footer class="bg-deep border-t border-softwhite/10 pt-16 pb-12">
    <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-10 pb-12 border-b border-softwhite/10">
        <!-- Identidade Visual -->
        <div class="md:col-span-5">
          <a href="#inicio" class="inline-flex items-center gap-3.5">
            <div class="w-9 h-9 border border-softwhite/20 bg-graphite flex items-center justify-center">
              <svg width="20" height="20" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <path d="M3 21C7.5 14.5 14 11 29 10" stroke="#FAFAFA" stroke-width="2" stroke-linecap="square"/>
                <path d="M6 24.5C11.5 20.5 18 18.5 28 18" stroke="#EAB308" stroke-width="2" stroke-linecap="square"/>
                <path d="M12 7L17 12" stroke="#EAB308" stroke-width="1.75" stroke-linecap="square"/>
              </svg>
            </div>
            <div class="flex flex-col leading-none">
              <span class="font-display font-bold text-xl tracking-wider uppercase text-softwhite">
                Ateliê do <span class="text-gold">Martelinho</span>
              </span>
              <span class="text-[10px] uppercase tracking-[0.22em] text-metallic mt-1">
                Funilaria &amp; Pintura Automotiva
              </span>
            </div>
          </a>
          <p class="mt-4 text-sm text-metallic max-w-sm leading-relaxed">
            Funilaria e pintura automotiva em Presidente Prudente – SP. Atenção aos detalhes e compromisso com o acabamento estético do seu veículo.
          </p>
          <!-- Redes sociais (renderizadas apenas se preenchidas na configuração) -->
          <div id="footer-social" class="hidden mt-5 flex items-center gap-3"></div>
        </div>

        <!-- Links de Navegação -->
        <div class="md:col-span-3">
          <h4 class="text-xs uppercase tracking-[0.18em] text-softwhite font-semibold mb-4">Navegação</h4>
          <ul class="space-y-2.5 text-sm text-metallic">
            <li><a href="#inicio" class="hover:text-gold transition-colors">Início</a></li>
            <li><a href="#servicos" class="hover:text-gold transition-colors">Serviços</a></li>
            <li><a href="#sobre" class="hover:text-gold transition-colors">Sobre</a></li>
            <li><a href="#galeria" class="hover:text-gold transition-colors">Galeria</a></li>
            <li><a href="#faq" class="hover:text-gold transition-colors">Perguntas frequentes</a></li>
            <li><a href="#contato" class="hover:text-gold transition-colors">Contato</a></li>
          </ul>
        </div>

        <!-- Endereço e Contato -->
        <div class="md:col-span-4">
          <h4 class="text-xs uppercase tracking-[0.18em] text-softwhite font-semibold mb-4">Contato</h4>
          <ul class="space-y-3 text-sm text-metallic">
            <li class="flex items-start gap-3">
              <i class="fa-solid fa-location-dot text-gold mt-1" aria-hidden="true"></i>
              <span>Rua Dário Machado Campos, 116<br />Presidente Prudente – SP</span>
            </li>
            <li class="flex items-center gap-3">
              <i class="fa-brands fa-whatsapp text-gold" aria-hidden="true"></i>
              <a id="footer-whatsapp-link" href="#" target="_blank" rel="noopener noreferrer" class="text-softwhite hover:text-gold transition-colors">
                (18) 99691-7311
              </a>
            </li>
          </ul>
        </div>
      </div>

      <!-- Barra Inferior: Copyright + Política de Privacidade -->
      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-metallic">
        <p>
          &copy; <span id="current-year">2026</span> Ateliê do Martelinho. Todos os direitos reservados.
        </p>
        <div class="flex items-center gap-6">
          <button type="button" id="open-privacy-btn" class="hover:text-gold transition-colors underline underline-offset-4 cursor-pointer">
            Política de Privacidade
          </button>
        </div>
      </div>
    </div>
  </footer>

  <!-- ==========================================================================
       5. COMPONENTES FLUTUANTES DE CONVERSÃO & UTILIDADE
       ========================================================================== -->
  <!-- Botão Discreto Voltar ao Topo -->
  <button
    id="back-to-top"
    type="button"
    aria-label="Voltar ao topo"
    class="fixed bottom-20 md:bottom-24 right-5 z-40 w-11 h-11 bg-graphite/95 border border-softwhite/20 hover:border-gold text-softwhite hover:text-gold flex items-center justify-center opacity-0 pointer-events-none transition-all duration-300 cursor-pointer"
  >
    <i class="fa-solid fa-arrow-up text-xs" aria-hidden="true"></i>
  </button>

  <!-- Botão Flutuante de WhatsApp (Desktop e Tablet) -->
  <a
    id="floating-whatsapp"
    href="#"
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Falar pelo WhatsApp com o Ateliê do Martelinho"
    class="hidden md:inline-flex fixed bottom-6 right-5 z-40 items-center gap-3 bg-graphite hover:bg-deep border border-gold/70 hover:border-gold text-softwhite px-4 py-3 shadow-2xl transition-all duration-300 group"
  >
    <span class="w-8 h-8 bg-gold text-deep flex items-center justify-center">
      <i class="fa-brands fa-whatsapp text-base" aria-hidden="true"></i>
    </span>
    <span class="text-xs font-semibold uppercase tracking-[0.14em] pr-1 group-hover:text-gold transition-colors">
      Orçamento WhatsApp
    </span>
  </a>

  <!-- Barra Fixa Inferior no Mobile (Conversão sem bloquear conteúdos) -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-deep/95 backdrop-blur-md border-t border-softwhite/15 px-4 py-2.5 flex items-center justify-between gap-3">
    <a href="#orcamento" class="flex-1 text-center border border-softwhite/20 text-softwhite font-semibold text-[11px] uppercase tracking-[0.13em] py-3">
      Preencher dados
    </a>
    <a id="mobile-bar-whatsapp" href="#" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 bg-gold text-deep font-bold text-[11px] uppercase tracking-[0.13em] py-3 chamfer-tr">
      <i class="fa-brands fa-whatsapp text-sm" aria-hidden="true"></i>
      <span>Solicitar orçamento</span>
    </a>
  </div>

  <!-- ==========================================================================
       LIGHTBOX MODAL DA GALERIA
       ========================================================================== -->
  <div id="lightbox-modal" class="hidden fixed inset-0 z-50 bg-deep/95 backdrop-blur-sm flex items-center justify-center p-4 sm:p-8" role="dialog" aria-modal="true" aria-label="Visualização ampliada da galeria">
    <button id="lightbox-close" type="button" aria-label="Fechar visualização" class="absolute top-5 right-5 z-20 w-11 h-11 border border-softwhite/25 hover:border-gold text-softwhite hover:text-gold flex items-center justify-center transition-colors cursor-pointer">
      <i class="fa-solid fa-xmark text-lg" aria-hidden="true"></i>
    </button>

    <button id="lightbox-prev" type="button" aria-label="Imagem anterior" class="absolute left-4 sm:left-8 top-1/2 -translate-y-1/2 z-20 w-11 h-11 bg-deep/80 border border-softwhite/25 hover:border-gold text-softwhite hover:text-gold flex items-center justify-center transition-colors cursor-pointer">
      <i class="fa-solid fa-chevron-left text-sm" aria-hidden="true"></i>
    </button>

    <button id="lightbox-next" type="button" aria-label="Próxima imagem" class="absolute right-4 sm:right-8 top-1/2 -translate-y-1/2 z-20 w-11 h-11 bg-deep/80 border border-softwhite/25 hover:border-gold text-softwhite hover:text-gold flex items-center justify-center transition-colors cursor-pointer">
      <i class="fa-solid fa-chevron-right text-sm" aria-hidden="true"></i>
    </button>

    <div class="max-w-5xl w-full flex flex-col items-center">
      <img id="lightbox-img" src="" alt="" class="max-h-[75vh] w-auto object-contain border border-softwhite/15" />
      <div class="mt-4 text-center">
        <p id="lightbox-title" class="font-display font-bold text-xl uppercase tracking-wide text-softwhite"></p>
        <p id="lightbox-caption" class="text-xs text-metallic mt-1"></p>
      </div>
    </div>
  </div>

  <!-- ==========================================================================
       MODAL POLÍTICA DE PRIVACIDADE
       ========================================================================== -->
  <div id="privacy-modal" class="hidden fixed inset-0 z-50 bg-deep/90 backdrop-blur-sm flex items-center justify-center p-4 sm:p-6" role="dialog" aria-modal="true" aria-labelledby="privacy-title">
    <div class="bg-graphite border border-softwhite/20 max-w-2xl w-full max-h-[85vh] overflow-y-auto p-6 sm:p-9 relative">
      <button id="close-privacy-btn" type="button" aria-label="Fechar Política de Privacidade" class="absolute top-5 right-5 w-9 h-9 border border-softwhite/20 hover:border-gold text-softwhite hover:text-gold flex items-center justify-center cursor-pointer">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
      <span class="text-xs uppercase tracking-[0.2em] text-gold font-semibold">Transparência e Dados</span>
      <h3 id="privacy-title" class="font-display font-bold text-3xl uppercase text-softwhite mt-1">
        Política de Privacidade
      </h3>
      <div class="mt-5 space-y-4 text-sm text-metallic leading-relaxed">
        <p>
          O <strong class="text-softwhite">Ateliê do Martelinho</strong> respeita a privacidade dos visitantes deste site e atua em conformidade com a Lei Geral de Proteção de Dados (LGPD – Lei nº 13.709/2018).
        </p>
        <p>
          <strong class="text-softwhite block mb-1">1. Coleta e uso de informações</strong>
          Este site não armazena dados pessoais em bancos de dados externos. As informações inseridas no formulário de orçamento (nome, modelo do veículo, serviço desejado e descrição do dano) são utilizadas exclusivamente para compor a mensagem encaminhada diretamente por você ao nosso WhatsApp oficial: (18) 99691-7311.
        </p>
        <p>
          <strong class="text-softwhite block mb-1">2. Finalidade do atendimento</strong>
          Os dados compartilhados via WhatsApp são empregados unicamente para análise preliminar, elaboração de orçamento e comunicação sobre serviços de funilaria e pintura automotiva.
        </p>
        <p>
          <strong class="text-softwhite block mb-1">3. Recursos de terceiros</strong>
          Utilizamos integração de mapa do Google Maps para facilitar a localização de nosso endereço na Rua Dário Machado Campos, 116, Presidente Prudente – SP.
        </p>
      </div>
    </div>
  </div>

  <!-- ==========================================================================
       JAVASCRIPT PURO — INTERATIVIDADE, CONVERSÃO E CONTROLES
       ========================================================================== -->
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      // 1. Atualização automática do ano no rodapé
      const yearEl = document.getElementById('current-year');
      if (yearEl) yearEl.textContent = new Date().getFullYear();

      // 2. Configuração dos links oficiais de WhatsApp e Maps
      const defaultWaUrl = buildWhatsAppLink(ATELIE_CONFIG.mensagemPadrao);
      const waElements = [
        'btn-contato-whatsapp',
        'btn-cta-final',
        'footer-whatsapp-link',
        'floating-whatsapp',
        'mobile-bar-whatsapp'
      ];
      waElements.forEach(id => {
        const el = document.getElementById(id);
        if (el) el.href = defaultWaUrl;
      });

      const mapsBtn = document.getElementById('btn-como-chegar');
      if (mapsBtn) mapsBtn.href = ATELIE_CONFIG.googleMapsQuery;

      const mapIframe = document.getElementById('google-map-iframe');
      if (mapIframe) mapIframe.src = ATELIE_CONFIG.googleMapsEmbed;

      // Horário de funcionamento (se preenchido na config)
      if (ATELIE_CONFIG.horarioFuncionamento && ATELIE_CONFIG.horarioFuncionamento.trim() !== '') {
        const horarioEl = document.getElementById('horario-texto');
        if (horarioEl) {
          horarioEl.textContent = ATELIE_CONFIG.horarioFuncionamento;
          horarioEl.classList.remove('text-metallic');
          horarioEl.classList.add('text-softwhite', 'font-medium');
        }
      }

      // Redes sociais no rodapé (exibidas somente quando informadas)
      const socialContainer = document.getElementById('footer-social');
      if (socialContainer) {
        const links = [];
        if (ATELIE_CONFIG.redesSociais.instagram) {
          links.push(`<a href="${ATELIE_CONFIG.redesSociais.instagram}" target="_blank" rel="noopener noreferrer" aria-label="Instagram" class="w-9 h-9 border border-softwhite/20 hover:border-gold flex items-center justify-center text-softwhite hover:text-gold transition-colors"><i class="fa-brands fa-instagram"></i></a>`);
        }
        if (ATELIE_CONFIG.redesSociais.facebook) {
          links.push(`<a href="${ATELIE_CONFIG.redesSociais.facebook}" target="_blank" rel="noopener noreferrer" aria-label="Facebook" class="w-9 h-9 border border-softwhite/20 hover:border-gold flex items-center justify-center text-softwhite hover:text-gold transition-colors"><i class="fa-brands fa-facebook-f"></i></a>`);
        }
        if (links.length > 0) {
          socialContainer.innerHTML = links.join('');
          socialContainer.classList.remove('hidden');
        }
      }

      // 3. Renderização Editorial dos Serviços Especializados
      const servicosContainer = document.getElementById('servicos-container');
      if (servicosContainer) {
        servicosContainer.innerHTML = ATELIE_CONFIG.servicos.map((srv, idx) => {
          const msgServico = `Olá! Acessei o site do Ateliê do Martelinho e gostaria de solicitar uma avaliação para: ${srv.titulo}.`;
          const waHref = buildWhatsAppLink(msgServico);
          const isEven = idx % 2 === 1;

          return `
            <article class="py-12 lg:py-16 grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center reveal">
              <!-- Fotografia Grande -->
              <div class="lg:col-span-6 ${isEven ? 'lg:order-2' : ''}">
                <div class="photo-frame bg-graphite border border-softwhite/10 aspect-[16/10] relative">
                  <img
                    src="${srv.imagem}"
                    alt="${srv.alt}"
                    width="1000"
                    height="625"
                    loading="lazy"
                    class="w-full h-full object-cover"
                  />
                  <span class="absolute bottom-3 left-3 bg-deep/85 px-2.5 py-1 text-[10px] uppercase tracking-wider text-metallic">
                    ${srv.legendaImagem}
                  </span>
                </div>
              </div>

              <!-- Conteúdo Editorial -->
              <div class="lg:col-span-6 ${isEven ? 'lg:order-1' : ''}">
                <div class="flex items-baseline gap-4">
                  <span class="font-display font-bold text-4xl sm:text-5xl text-gold leading-none">${srv.numero}</span>
                  <span class="h-[1px] flex-1 bg-softwhite/15"></span>
                  <span class="text-[11px] uppercase tracking-[0.16em] text-metallic">${srv.condicao}</span>
                </div>

                <h3 class="mt-4 font-display font-bold text-3xl sm:text-4xl uppercase tracking-tight text-softwhite">
                  ${srv.titulo}
                </h3>

                <p class="mt-3.5 text-sm sm:text-base text-metallic leading-relaxed max-w-xl">
                  ${srv.descricao}
                </p>

                <div class="mt-7 flex flex-wrap items-center gap-4">
                  <a
                    href="${waHref}"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2.5 border border-softwhite/25 hover:border-gold hover:bg-gold hover:text-deep text-softwhite text-xs font-semibold uppercase tracking-[0.14em] px-5 py-3 transition-colors"
                  >
                    <i class="fa-brands fa-whatsapp text-sm" aria-hidden="true"></i>
                    <span>Solicitar orçamento</span>
                  </a>
                </div>
              </div>
            </article>
          `;
        }).join('');
      }

      // 4. Renderização da Galeria Assimétrica + Lightbox
      const galeriaGrid = document.getElementById('galeria-grid');
      if (galeriaGrid) {
        galeriaGrid.innerHTML = ATELIE_CONFIG.galeria.map((item, idx) => `
          <button
            type="button"
            data-gallery-index="${idx}"
            class="gallery-item group relative overflow-hidden border border-softwhite/10 bg-deep text-left cursor-pointer focus:outline-none focus:border-gold ${item.proporcao}"
          >
            <img
              src="${item.src}"
              alt="${item.titulo}"
              width="1000"
              height="700"
              loading="lazy"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-deep/90 via-deep/20 to-transparent opacity-80 group-hover:opacity-95 transition-opacity"></div>
            <div class="absolute bottom-0 left-0 right-0 p-5 flex items-end justify-between gap-4">
              <div>
                <p class="font-display font-bold text-xl uppercase tracking-wide text-softwhite group-hover:text-gold transition-colors">
                  ${item.titulo}
                </p>
                <p class="text-[11px] text-metallic mt-0.5">${item.categoria}</p>
              </div>
              <span class="w-9 h-9 border border-softwhite/25 group-hover:border-gold group-hover:bg-gold group-hover:text-deep flex items-center justify-center text-softwhite shrink-0 transition-colors">
                <i class="fa-solid fa-expand text-xs" aria-hidden="true"></i>
              </span>
            </div>
          </button>
        `).join('');
      }

      // Lógica do Lightbox
      const lightboxModal = document.getElementById('lightbox-modal');
      const lightboxImg = document.getElementById('lightbox-img');
      const lightboxTitle = document.getElementById('lightbox-title');
      const lightboxCaption = document.getElementById('lightbox-caption');
      let currentGalleryIndex = 0;

      function openLightbox(index) {
        currentGalleryIndex = (index + ATELIE_CONFIG.galeria.length) % ATELIE_CONFIG.galeria.length;
        const item = ATELIE_CONFIG.galeria[currentGalleryIndex];
        lightboxImg.src = item.src;
        lightboxImg.alt = item.titulo;
        lightboxTitle.textContent = item.titulo;
        lightboxCaption.textContent = item.categoria;
        lightboxModal.classList.remove('hidden');
        document.body.style.overflow = 'hidden';
      }

      function closeLightbox() {
        lightboxModal.classList.add('hidden');
        document.body.style.overflow = '';
      }

      document.querySelectorAll('.gallery-item').forEach(btn => {
        btn.addEventListener('click', () => {
          openLightbox(parseInt(btn.dataset.galleryIndex, 10));
        });
      });

      document.getElementById('lightbox-close')?.addEventListener('click', closeLightbox);
      document.getElementById('lightbox-prev')?.addEventListener('click', () => openLightbox(currentGalleryIndex - 1));
      document.getElementById('lightbox-next')?.addEventListener('click', () => openLightbox(currentGalleryIndex + 1));

      lightboxModal?.addEventListener('click', (e) => {
        if (e.target === lightboxModal) closeLightbox();
      });

      // 5. Avaliações Reais do Google (exibidas somente quando houver dados reais na config)
      const avaliacoesSection = document.getElementById('avaliacoes');
      const avaliacoesGrid = document.getElementById('avaliacoes-grid');
      if (avaliacoesSection && avaliacoesGrid && Array.isArray(ATELIE_CONFIG.avaliacoesReais) && ATELIE_CONFIG.avaliacoesReais.length > 0) {
        avaliacoesGrid.innerHTML = ATELIE_CONFIG.avaliacoesReais.map(av => {
          const stars = Array.from({ length: Math.min(5, Math.max(1, av.estrelas || 5)) })
            .map(() => '<i class="fa-solid fa-star text-gold text-xs" aria-hidden="true"></i>')
            .join('');
          return `
            <article class="bg-graphite border border-softwhite/10 p-7 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-1 mb-4">${stars}</div>
                <p class="text-sm text-softwhite leading-relaxed">"${av.comentario}"</p>
              </div>
              <div class="mt-6 pt-4 border-t border-softwhite/10 flex items-center justify-between text-xs">
                <strong class="text-softwhite uppercase tracking-wider">${av.autor}</strong>
                <span class="text-metallic">${av.data}</span>
              </div>
            </article>
          `;
        }).join('');

        if (ATELIE_CONFIG.googleReviewsUrl) {
          const gLink = document.getElementById('google-reviews-link');
          if (gLink) {
            gLink.href = ATELIE_CONFIG.googleReviewsUrl;
            gLink.classList.remove('hidden');
          }
        }
        avaliacoesSection.classList.remove('hidden');
      }

      // 6. Renderização e Interatividade do FAQ Accordion
      const faqContainer = document.getElementById('faq-container');
      if (faqContainer) {
        faqContainer.innerHTML = ATELIE_CONFIG.faq.map((item, idx) => `
          <div class="faq-item py-5" aria-expanded="${idx === 0 ? 'true' : 'false'}">
            <button type="button" class="faq-trigger w-full flex items-center justify-between gap-4 text-left py-1 cursor-pointer focus:outline-none group">
              <span class="font-display font-semibold text-xl sm:text-2xl uppercase tracking-wide text-softwhite group-hover:text-gold transition-colors">
                ${item.pergunta}
              </span>
              <span class="faq-icon w-8 h-8 border border-softwhite/20 flex items-center justify-center text-softwhite shrink-0">
                <i class="fa-solid fa-plus text-xs" aria-hidden="true"></i>
              </span>
            </button>
            <div class="faq-answer">
              <div class="faq-answer-inner">
                <p class="pt-3.5 pb-1 text-sm sm:text-base text-metallic leading-relaxed max-w-2xl">
                  ${item.resposta}
                </p>
              </div>
            </div>
          </div>
        `).join('');

        faqContainer.querySelectorAll('.faq-trigger').forEach(trigger => {
          trigger.addEventListener('click', () => {
            const parent = trigger.closest('.faq-item');
            const isOpen = parent.getAttribute('aria-expanded') === 'true';
            faqContainer.querySelectorAll('.faq-item').forEach(el => el.setAttribute('aria-expanded', 'false'));
            if (!isOpen) parent.setAttribute('aria-expanded', 'true');
          });
        });
      }

      // 7. Comparador Interativo de Antes e Depois (Mouse, Touch e Teclado)
      const slider = document.getElementById('ba-slider');
      const beforeLayer = document.getElementById('ba-before');
      const divider = document.getElementById('ba-divider');

      if (slider && beforeLayer && divider) {
        let isDragging = false;
        let currentPercent = 50;

        function setSliderPosition(percent) {
          currentPercent = Math.max(0, Math.min(100, percent));
          beforeLayer.style.clipPath = `inset(0 ${100 - currentPercent}% 0 0)`;
          divider.style.left = `${currentPercent}%`;
          slider.setAttribute('aria-valuenow', Math.round(currentPercent));
        }

        function updateFromClientX(clientX) {
          const rect = slider.getBoundingClientRect();
          const x = clientX - rect.left;
          const pct = (x / rect.width) * 100;
          setSliderPosition(pct);
        }

        slider.addEventListener('mousedown', (e) => {
          isDragging = true;
          slider.classList.add('dragging');
          updateFromClientX(e.clientX);
        });

        window.addEventListener('mousemove', (e) => {
          if (!isDragging) return;
          updateFromClientX(e.clientX);
        });

        window.addEventListener('mouseup', () => {
          if (isDragging) {
            isDragging = false;
            slider.classList.remove('dragging');
          }
        });

        slider.addEventListener('touchstart', (e) => {
          isDragging = true;
          slider.classList.add('dragging');
          if (e.touches[0]) updateFromClientX(e.touches[0].clientX);
        }, { passive: true });

        slider.addEventListener('touchmove', (e) => {
          if (!isDragging || !e.touches[0]) return;
          updateFromClientX(e.touches[0].clientX);
        }, { passive: true });

        slider.addEventListener('touchend', () => {
          isDragging = false;
          slider.classList.remove('dragging');
        });

        slider.addEventListener('keydown', (e) => {
          if (e.key === 'ArrowLeft') {
            e.preventDefault();
            setSliderPosition(currentPercent - 4);
          } else if (e.key === 'ArrowRight') {
            e.preventDefault();
            setSliderPosition(currentPercent + 4);
          }
        });
      }

      // 8. Formulário de Orçamento com Validação e Envio Real para WhatsApp
      const quoteForm = document.getElementById('quote-form');
      if (quoteForm) {
        quoteForm.addEventListener('submit', (e) => {
          e.preventDefault();

          const nomeInput = document.getElementById('cliente-nome');
          const veiculoInput = document.getElementById('cliente-veiculo');
          const servicoInput = document.getElementById('cliente-servico');
          const descricaoInput = document.getElementById('cliente-descricao');

          const erroNome = document.getElementById('erro-nome');
          const erroVeiculo = document.getElementById('erro-veiculo');
          const erroServico = document.getElementById('erro-servico');
          const erroDescricao = document.getElementById('erro-descricao');

          let valido = true;

          if (!nomeInput.value.trim()) {
            erroNome.classList.remove('hidden');
            nomeInput.classList.add('border-gold');
            valido = false;
          } else {
            erroNome.classList.add('hidden');
            nomeInput.classList.remove('border-gold');
          }

          if (!veiculoInput.value.trim()) {
            erroVeiculo.classList.remove('hidden');
            veiculoInput.classList.add('border-gold');
            valido = false;
          } else {
            erroVeiculo.classList.add('hidden');
            veiculoInput.classList.remove('border-gold');
          }

          if (!servicoInput.value.trim()) {
            erroServico.classList.remove('hidden');
            servicoInput.classList.add('border-gold');
            valido = false;
          } else {
            erroServico.classList.add('hidden');
            servicoInput.classList.remove('border-gold');
          }

          if (!descricaoInput.value.trim()) {
            erroDescricao.classList.remove('hidden');
            descricaoInput.classList.add('border-gold');
            valido = false;
          } else {
            erroDescricao.classList.add('hidden');
            descricaoInput.classList.remove('border-gold');
          }

          if (!valido) return;

          const mensagemCompleta =
            `Olá! Acessei o site do Ateliê do Martelinho e gostaria de solicitar um orçamento para meu veículo.\n\n` +
            `*Nome:* ${nomeInput.value.trim()}\n` +
            `*Veículo:* ${veiculoInput.value.trim()}\n` +
            `*Serviço desejado:* ${servicoInput.value.trim()}\n` +
            `*Descrição do dano:* ${descricaoInput.value.trim()}`;

          window.open(buildWhatsAppLink(mensagemCompleta), '_blank', 'noopener,noreferrer');
        });
      }

      // 9. Menu Mobile Funcional
      const mobileMenuBtn = document.getElementById('mobile-menu-btn');
      const mobileMenu = document.getElementById('mobile-menu');
      const mobileMenuIcon = document.getElementById('mobile-menu-icon');

      function toggleMobileMenu(forceClose = false) {
        const isCurrentlyHidden = mobileMenu.classList.contains('hidden');
        const shouldOpen = forceClose ? false : isCurrentlyHidden;

        if (shouldOpen) {
          mobileMenu.classList.remove('hidden');
          mobileMenuBtn.setAttribute('aria-expanded', 'true');
          mobileMenuIcon.classList.remove('fa-bars');
          mobileMenuIcon.classList.add('fa-xmark');
        } else {
          mobileMenu.classList.add('hidden');
          mobileMenuBtn.setAttribute('aria-expanded', 'false');
          mobileMenuIcon.classList.remove('fa-xmark');
          mobileMenuIcon.classList.add('fa-bars');
        }
      }

      mobileMenuBtn?.addEventListener('click', () => toggleMobileMenu(false));
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', () => toggleMobileMenu(true));
      });

      // 10. Modal Política de Privacidade
      const privacyModal = document.getElementById('privacy-modal');
      document.getElementById('open-privacy-btn')?.addEventListener('click', () => {
        privacyModal.classList.remove('hidden');
        document.body.style.overflow = 'hidden';
      });
      document.getElementById('close-privacy-btn')?.addEventListener('click', () => {
        privacyModal.classList.add('hidden');
        document.body.style.overflow = '';
      });
      privacyModal?.addEventListener('click', (e) => {
        if (e.target === privacyModal) {
          privacyModal.classList.add('hidden');
          document.body.style.overflow = '';
        }
      });

      // Tecla ESC fecha modais abertos
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          if (!lightboxModal.classList.contains('hidden')) closeLightbox();
          if (!privacyModal.classList.contains('hidden')) {
            privacyModal.classList.add('hidden');
            document.body.style.overflow = '';
          }
          if (!mobileMenu.classList.contains('hidden')) toggleMobileMenu(true);
        } else if (!lightboxModal.classList.contains('hidden')) {
          if (e.key === 'ArrowLeft') openLightbox(currentGalleryIndex - 1);
          if (e.key === 'ArrowRight') openLightbox(currentGalleryIndex + 1);
        }
      });

      // 11. Estado do Header ao Rolar, Indicador de Seção Ativa & Botão Voltar ao Topo
      const header = document.getElementById('main-header');
      const backToTopBtn = document.getElementById('back-to-top');
      const sections = ['inicio', 'servicos', 'sobre', 'galeria', 'contato'];
      const navLinks = document.querySelectorAll('[data-nav]');

      function handleScroll() {
        const scrollY = window.scrollY;

        if (scrollY > 40) {
          header.classList.remove('header-transparent');
          header.classList.add('header-scrolled');
        } else {
          header.classList.add('header-transparent');
          header.classList.remove('header-scrolled');
        }

        if (scrollY > 500) {
          backToTopBtn.classList.remove('opacity-0', 'pointer-events-none');
          backToTopBtn.classList.add('opacity-100');
        } else {
          backToTopBtn.classList.add('opacity-0', 'pointer-events-none');
          backToTopBtn.classList.remove('opacity-100');
        }

        // Indicador de seção ativa no menu
        let activeId = 'inicio';
        sections.forEach(secId => {
          const el = document.getElementById(secId);
          if (el) {
            const top = el.offsetTop - 160;
            if (scrollY >= top) activeId = secId;
          }
        });

        navLinks.forEach(link => {
          if (link.dataset.nav === activeId) {
            link.classList.add('active');
          } else {
            link.classList.remove('active');
          }
        });
      }

      window.addEventListener('scroll', handleScroll, { passive: true });
      handleScroll();

      backToTopBtn?.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });

      // 12. Revelação Progressiva ao Rolar (IntersectionObserver)
      const revealEls = document.querySelectorAll('.reveal');
      if ('IntersectionObserver' in window) {
        const observer = new IntersectionObserver((entries, obs) => {
          entries.forEach(entry => {
            if (entry.isIntersecting) {
              entry.target.classList.add('visible');
              obs.unobserve(entry.target);
            }
          });
        }, { threshold: 0.12 });

        revealEls.forEach(el => observer.observe(el));
      } else {
        revealEls.forEach(el => el.classList.add('visible'));
      }
    });
  </script>
</body>
</html>
