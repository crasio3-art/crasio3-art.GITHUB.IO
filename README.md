[escuela_de_m_sica_y_arte_esparta_landing_page.html](https://github.com/user-attachments/files/36577932/escuela_de_m_sica_y_arte_esparta_landing_page.html)
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Escuela de Música y Arte Esparta | Arequipa, Perú</title>

  <!-- =========================================================================
       GUÍA RÁPIDA DE EDICIÓN PERSONAL (ESCUELA DE MÚSICA Y ARTE ESPARTA)
       1. NÚMERO DE WHATSAPP: Busca "51957976765" al final de este archivo en la
          sección <script> (variable DEFAULT_WHATSAPP_NUMBER) para cambiarlo.
       2. PRECIOS Y PLANES: Busca la sección id="planes" para editar montos en S/.
       3. FOTOS PROPIAS: Busca "<!-- REEMPLAZA AQUÍ CON TU FOTO REAL -->" en la
          sección id="galeria" y cambia el atributo src="..." por tu foto local.
       4. TESTIMONIOS: Busca la sección id="testimonios" para editar nombres y reseñas.
       ========================================================================= -->

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700;800&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            obsidian: '#0B0B0D',
            charcoal: '#131317',
            surface: '#19191F',
            gold: {
              light: '#F3D97E',
              DEFAULT: '#D4AF37',
              dark: '#9E7B1C',
              bronze: '#7A5C12'
            }
          },
          fontFamily: {
            serif: ['Cinzel', 'Georgia', 'serif'],
            sans: ['Plus Jakarta Sans', 'system-ui', 'sans-serif']
          },
          boxShadow: {
            'gold-glow': '0 0 35px rgba(212, 175, 55, 0.22)',
            'gold-card': '0 18px 45px -12px rgba(0, 0, 0, 0.85), 0 0 24px rgba(212, 175, 55, 0.14)'
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #0B0B0D;
      color: #F4F1EA;
      overflow-x: hidden;
    }

    /* Gradiente metálico dorado para textos y acentos */
    .text-gold-metallic {
      background: linear-gradient(135deg, #F3D97E 0%, #D4AF37 45%, #AA821A 75%, #F3D97E 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .bg-gold-metallic {
      background: linear-gradient(135deg, #F3D97E 0%, #D4AF37 50%, #B38B22 100%);
    }

    .bg-gold-metallic:hover {
      background: linear-gradient(135deg, #FFF0B3 0%, #E2BE46 50%, #C69C2B 100%);
    }

    .hero-backdrop {
      background-image:
        radial-gradient(circle at 75% 32%, rgba(212, 175, 55, 0.14) 0%, rgba(11, 11, 13, 0) 52%),
        radial-gradient(circle at 20% 75%, rgba(212, 175, 55, 0.08) 0%, rgba(11, 11, 13, 0) 45%);
    }

    .gold-border-subtle {
      border: 1px solid rgba(212, 175, 55, 0.24);
    }

    .gold-border-strong {
      border: 1px solid rgba(212, 175, 55, 0.65);
    }

    @keyframes slowRotate {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }

    .ring-orbit {
      animation: slowRotate 45s linear infinite;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-gold selection:text-obsidian">

  <!-- Barra de notificación superior con acceso rápido a WhatsApp y configuración -->
  <div class="bg-charcoal border-b border-gold/20 text-xs py-2 px-4">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2 text-stone-300">
      <div class="flex items-center gap-2">
        <span class="inline-block w-2 h-2 rounded-full bg-gold animate-pulse"></span>
        <span>Arequipa, Perú — Clases Presenciales y Virtuales en Vivo (Sesiones 1 a 1 de 50 min)</span>
      </div>
      <button onclick="openConfigModal()" class="inline-flex items-center gap-1.5 text-gold-light hover:text-gold transition font-medium underline underline-offset-4">
        <i class="fa-solid fa-gear text-[11px]"></i>
        <span>WhatsApp Oficial: <span id="topPhoneDisplay">+51 957 976 765</span></span>
      </button>
    </div>
  </div>

  <!-- Navegación Principal -->
  <header class="sticky top-0 z-40 bg-obsidian/90 backdrop-blur-md border-b border-gold/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
      <!-- Marca y Logotipo -->
      <a href="#inicio" class="flex items-center gap-3.5 group">
        <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-full overflow-hidden border border-gold/60 shadow-gold-glow flex-shrink-0 bg-obsidian">
          <img
            src="Gemini_Generated_Image_7ae5f40bcb9ec119.jpeg"
            alt="Logotipo Escuela de Música y Arte Esparta"
            class="w-full h-full object-cover scale-105 group-hover:scale-110 transition duration-500"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
          >
          <!-- Respaldo SVG fiel al emblema Esparta en caso de carga sin archivo local -->
          <div style="display:none;" class="w-full h-full items-center justify-center bg-obsidian text-gold">
            <svg viewBox="0 0 100 100" class="w-11 h-11">
              <circle cx="50" cy="50" r="46" fill="none" stroke="#D4AF37" stroke-width="3" stroke-dasharray="4 2"/>
              <circle cx="50" cy="50" r="39" fill="none" stroke="#F3D97E" stroke-width="1.5"/>
              <path d="M36 68 L41 44 C41 33 50 27 60 30 L67 43 L62 67 L55 57 L53 68 Z" fill="#D4AF37"/>
              <path d="M31 46 C29 31 40 20 56 21 L63 27 C49 26 39 33 37 48 Z" fill="#F3D97E"/>
            </svg>
          </div>
        </div>
        <div>
          <span class="block font-serif text-lg sm:text-xl font-bold tracking-[0.18em] text-gold-metallic leading-none">
            ESPARTA
          </span>
          <span class="block text-[10px] sm:text-[11px] uppercase tracking-[0.22em] text-stone-400 mt-1">
            Escuela de Música y Arte
          </span>
        </div>
      </a>

      <!-- Enlaces Desktop -->
      <nav class="hidden lg:flex items-center gap-7 text-sm font-medium text-stone-300">
        <a href="#metodologia" class="hover:text-gold transition">Metodología</a>
        <a href="#programas" class="hover:text-gold transition">Especialidades</a>
        <a href="#galeria" class="hover:text-gold transition">Estudio y Fotos</a>
        <a href="#testimonios" class="hover:text-gold transition">Testimonios</a>
        <a href="#planes" class="hover:text-gold transition">Planes y Precios</a>
      </nav>

      <!-- CTA Directo WhatsApp + Menú Móvil -->
      <div class="flex items-center gap-3">
        <button
          onclick="openDirectWhatsApp('Hola Escuela de Música y Arte Esparta, deseo recibir información sobre sus clases personalizadas.')"
          class="bg-gold-metallic text-obsidian font-bold text-xs sm:text-sm px-4 sm:px-5 py-2.5 rounded-full shadow-gold-glow transition transform hover:-translate-y-0.5 flex items-center gap-2"
        >
          <i class="fa-brands fa-whatsapp text-base sm:text-lg"></i>
          <span>WhatsApp Directo</span>
        </button>

        <button
          id="mobileMenuBtn"
          aria-label="Abrir menú"
          onclick="toggleMobileMenu()"
          class="lg:hidden p-2.5 rounded-xl bg-surface gold-border-subtle text-gold"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>
      </div>
    </div>

    <!-- Menú Desplegable Móvil -->
    <div id="mobileMenu" class="hidden lg:hidden bg-charcoal border-b border-gold/25 px-6 py-5 space-y-4">
      <a href="#metodologia" onclick="toggleMobileMenu()" class="block text-stone-200 hover:text-gold font-medium">Metodología Esparta</a>
      <a href="#programas" onclick="toggleMobileMenu()" class="block text-stone-200 hover:text-gold font-medium">Especialidades Artísticas</a>
      <a href="#galeria" onclick="toggleMobileMenu()" class="block text-stone-200 hover:text-gold font-medium">El Estudio e Instrumentos</a>
      <a href="#testimonios" onclick="toggleMobileMenu()" class="block text-stone-200 hover:text-gold font-medium">Testimonios de Alumnos</a>
      <a href="#planes" onclick="toggleMobileMenu()" class="block text-stone-200 hover:text-gold font-medium">Planes y Precios</a>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section id="inicio" class="relative hero-backdrop pt-12 pb-20 lg:pt-20 lg:pb-28 border-b border-gold/15 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-12 items-center">
        
        <!-- Columna Narrativa -->
        <div class="lg:col-span-7 space-y-7 text-center lg:text-left">
          <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-surface gold-border-subtle text-gold-light text-xs font-semibold tracking-wider uppercase">
            <i class="fa-solid fa-shield-halved text-gold"></i>
            <span>Formación Artística de Élite • Arequipa, Perú</span>
          </div>

          <h1 class="font-serif text-3xl sm:text-5xl lg:text-[54px] font-bold leading-[1.14] tracking-tight text-white">
            Forja tu disciplina artística. <span class="text-gold-metallic block sm:inline">Domina tu instrumento.</span>
          </h1>

          <p class="text-stone-300 text-base sm:text-lg leading-relaxed max-w-2xl mx-auto lg:mx-0">
            Unimos la templanza y precisión espartana con principios modernos de <strong class="text-gold-light font-semibold">neurociencia, lenguaje musical y biomecánica aplicada</strong>. Clases personalizadas <strong class="text-white">1 a 1</strong> (máximo 2 alumnos) en sesiones intensivas de <strong class="text-white">50 minutos</strong>, presencial en Arequipa o modalidad virtual en vivo.
          </p>

          <!-- Botones Principales -->
          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
            <a
              href="#planes"
              class="w-full sm:w-auto bg-gold-metallic text-obsidian font-bold text-sm sm:text-base px-8 py-4 rounded-xl shadow-gold-glow transition transform hover:-translate-y-0.5 flex items-center justify-center gap-2.5"
            >
              <span>VER PLANES Y PRECIOS</span>
              <i class="fa-solid fa-arrow-right"></i>
            </a>

            <button
              onclick="openPurchaseModal('Evaluación Musical Diagnóstica — S/ 40', 'Aún por definir (Evaluación Diagnóstica)')"
              class="w-full sm:w-auto px-7 py-4 rounded-xl bg-surface hover:bg-charcoal gold-border-strong text-gold-light font-semibold text-sm sm:text-base transition flex items-center justify-center gap-2.5"
            >
              <i class="fa-solid fa-compass text-gold"></i>
              <span>Evaluación Diagnóstica (S/ 40)</span>
            </button>
          </div>

          <!-- Métricas rápidas -->
          <div class="grid grid-cols-3 gap-4 pt-6 border-t border-gold/15 max-w-xl mx-auto lg:mx-0">
            <div>
              <p class="font-serif text-xl sm:text-2xl font-bold text-gold">1 a 1</p>
              <p class="text-xs text-stone-400 mt-0.5">Atención Exclusiva</p>
            </div>
            <div>
              <p class="font-serif text-xl sm:text-2xl font-bold text-gold">50 min</p>
              <p class="text-xs text-stone-400 mt-0.5">Enfoque Neuro-Activo</p>
            </div>
            <div>
              <p class="font-serif text-xl sm:text-2xl font-bold text-gold">100%</p>
              <p class="text-xs text-stone-400 mt-0.5">Préstamo Coordinado</p>
            </div>
          </div>
        </div>

        <!-- Columna Emblema Central -->
        <div class="lg:col-span-5 flex justify-center">
          <div class="relative w-72 h-72 sm:w-96 sm:h-96 flex items-center justify-center">
            <div class="absolute inset-0 rounded-full border border-dashed border-gold/30 ring-orbit"></div>
            <div class="absolute inset-4 rounded-full border border-gold/20"></div>
            <div class="absolute inset-8 rounded-full bg-gold/10 blur-2xl"></div>

            <!-- Contenedor del Escudo Esparta -->
            <div class="relative w-64 h-64 sm:w-80 sm:h-80 rounded-full overflow-hidden border-2 border-gold shadow-gold-card bg-obsidian flex items-center justify-center">
              <img
                src="Gemini_Generated_Image_7ae5f40bcb9ec119.jpeg"
                alt="Escudo Oficial Escuela de Música y Arte Esparta"
                class="w-full h-full object-cover scale-[1.03]"
                onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
              >
              <!-- Emblema SVG de alta definición si no carga la ruta local -->
              <div style="display:none;" class="w-full h-full flex-col items-center justify-center p-6 text-center bg-obsidian">
                <svg viewBox="0 0 200 200" class="w-full h-full">
                  <defs>
                    <linearGradient id="spartaGold" x1="0%" y1="0%" x2="100%" y2="100%">
                      <stop offset="0%" stop-color="#F3D97E"/>
                      <stop offset="50%" stop-color="#D4AF37"/>
                      <stop offset="100%" stop-color="#9E7B1C"/>
                    </linearGradient>
                  </defs>
                  <circle cx="100" cy="100" r="94" fill="none" stroke="url(#spartaGold)" stroke-width="5" stroke-dasharray="8 4"/>
                  <circle cx="100" cy="100" r="84" fill="none" stroke="url(#spartaGold)" stroke-width="2"/>
                  <circle cx="100" cy="100" r="62" fill="none" stroke="url(#spartaGold)" stroke-width="2"/>
                  <text x="100" y="32" text-anchor="middle" fill="url(#spartaGold)" font-family="Cinzel, serif" font-size="11" font-weight="700" letter-spacing="2">ESCUELA DE MÚSICA Y ARTE</text>
                  <text x="100" y="177" text-anchor="middle" fill="url(#spartaGold)" font-family="Cinzel, serif" font-size="17" font-weight="800" letter-spacing="4">ESPARTA</text>
                  <path d="M74 134 L82 90 C82 70 98 60 116 65 L128 88 L119 132 L106 113 L103 134 Z" fill="url(#spartaGold)"/>
                  <path d="M64 94 C61 65 81 46 110 48 L122 59 C97 57 79 69 75 97 Z" fill="#F3D97E"/>
                </svg>
              </div>
            </div>

            <!-- Insignia flotante -->
            <div class="absolute -bottom-3 bg-charcoal gold-border-strong px-4 py-2 rounded-full shadow-xl flex items-center gap-2">
              <i class="fa-solid fa-award text-gold"></i>
              <span class="text-xs font-serif font-semibold tracking-wider text-gold-light">AREQUIPA • PRESENCIAL & VIRTUAL</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- SECCIÓN METODOLOGÍA Y DIFERENCIALES -->
  <section id="metodologia" class="py-20 lg:py-24 bg-charcoal/60 border-b border-gold/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]">El Método Esparta</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-3">
          Precisión Técnica, Ciencia y Acompañamiento Real
        </h2>
        <p class="text-stone-400 mt-4 text-sm sm:text-base leading-relaxed">
          Abandonamos las clases grupales masivas donde el alumno se estanca. Nuestro sistema acelera tu dominio muscular, auditivo y expresivo desde la primera sesión.
        </p>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <!-- Diferencial 1 -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-gold text-xl mb-6">
              <i class="fa-solid fa-user-shield"></i>
            </div>
            <h3 class="font-serif text-lg font-bold text-gold-light mb-3">
              Enseñanza Personalizada 1 a 1
            </h3>
            <p class="text-stone-300 text-sm leading-relaxed">
              Atención exclusiva individual (o máximo 2 alumnos en modalidad dúo), adaptada al ritmo cognitivo, lenguaje musical y biomecánica natural de cada estudiante.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-gold/10 text-xs text-gold font-medium">
            Sin distracciones • 100% enfoque en ti
          </div>
        </div>

        <!-- Diferencial 2 -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-gold text-xl mb-6">
              <i class="fa-solid fa-brain"></i>
            </div>
            <h3 class="font-serif text-lg font-bold text-gold-light mb-3">
              Sesiones de 50 Minutos de Alto Enfoque
            </h3>
            <p class="text-stone-300 text-sm leading-relaxed">
              Estructura neuro-pedagógica cronometrada para maximizar la mielinización y retención motora sin provocar fatiga mental ni sobrecarga física.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-gold/10 text-xs text-gold font-medium">
            Curva óptima de atención y memoria
          </div>
        </div>

        <!-- Diferencial 3 -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-gold text-xl mb-6">
              <i class="fa-solid fa-wave-square"></i>
            </div>
            <h3 class="font-serif text-lg font-bold text-gold-light mb-3">
              Evaluación Musical Diagnóstica
            </h3>
            <p class="text-stone-300 text-sm leading-relaxed">
              ¿Aún no sabes qué instrumento elegir? Evaluamos tu afinidad auditiva, coordinación y sensibilidad artística para descubrir qué instrumento vibra contigo.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-gold/10 text-xs text-gold font-medium">
            Orientación vocacional y técnica inicial
          </div>
        </div>

        <!-- Diferencial 4 -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-gold text-xl mb-6">
              <i class="fa-solid fa-guitar"></i>
            </div>
            <h3 class="font-serif text-lg font-bold text-gold-light mb-3">
              Préstamo de Instrumentos
            </h3>
            <p class="text-stone-300 text-sm leading-relaxed">
              Que no tener instrumento propio jamás frene tu inicio. Contamos con préstamo de instrumentos en clase y opciones previa coordinación.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-gold/10 text-xs text-gold font-medium">
            Empieza hoy sin barreras de entrada
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- SECCIÓN PROGRAMAS / ESPECIALIDADES -->
  <section id="programas" class="py-20 lg:py-24 border-b border-gold/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-14 gap-6">
        <div>
          <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]">Cátedras y Talleres</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-3">
            Especialidades de Música y Arte
          </h2>
        </div>
        <p class="text-stone-400 max-w-md text-sm sm:text-base">
          Programas abiertos para niños, jóvenes y adultos desde nivel cero hasta perfeccionamiento técnico e interpretativo.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Especialidad 1: Guitarra Clásica y Flamenca -->
        <div class="bg-gradient-to-b from-surface to-charcoal rounded-2xl p-7 gold-border-strong relative overflow-hidden group">
          <div class="absolute top-4 right-4 bg-gold/20 border border-gold/50 text-gold-light text-[10px] font-bold uppercase tracking-wider px-3 py-1 rounded-full">
            Cátedra Insignia
          </div>
          <div class="w-12 h-12 rounded-full bg-gold-metallic text-obsidian flex items-center justify-center text-xl mb-5 shadow-gold-glow">
            <i class="fa-solid fa-music"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-white mb-2">Guitarra Clásica y Flamenca</h3>
          <p class="text-stone-300 text-sm leading-relaxed mb-5">
            Dominio de la biomecánica de ambas manos, pulsación apoyada y tirada, rasgueos flamencos, lectura musical y repertorio de concierto sin tensiones.
          </p>
          <button
            onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300', 'Guitarra Clásica y Flamenca')"
            class="text-gold-light hover:text-gold text-xs font-bold uppercase tracking-wider inline-flex items-center gap-2 transition"
          >
            <span>Reservar cupo en Guitarra</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </div>

        <!-- Especialidad 2: Piano -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition group">
          <div class="w-12 h-12 rounded-full bg-gold/15 border border-gold/40 text-gold flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-keyboard"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-white mb-2">Piano Clásico y Contemporáneo</h3>
          <p class="text-stone-300 text-sm leading-relaxed mb-5">
            Independencia digital, relajación del peso del brazo, armonía aplicada, lectura a primera vista e interpretación expresiva desde las primeras semanas.
          </p>
          <button
            onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300', 'Piano')"
            class="text-gold-light hover:text-gold text-xs font-bold uppercase tracking-wider inline-flex items-center gap-2 transition"
          >
            <span>Reservar cupo en Piano</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </div>

        <!-- Especialidad 3: Violín -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition group">
          <div class="w-12 h-12 rounded-full bg-gold/15 border border-gold/40 text-gold flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-wand-magic-sparkles"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-white mb-2">Violín</h3>
          <p class="text-stone-300 text-sm leading-relaxed mb-5">
            Postura ergonómica natural, control limpio del arco, afinación auditiva precisa y repertorio académico y moderno con acompañamiento personalizado.
          </p>
          <button
            onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300', 'Violín')"
            class="text-gold-light hover:text-gold text-xs font-bold uppercase tracking-wider inline-flex items-center gap-2 transition"
          >
            <span>Reservar cupo en Violín</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </div>

        <!-- Especialidad 4: Violonchelo -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition group">
          <div class="w-12 h-12 rounded-full bg-gold/15 border border-gold/40 text-gold flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-record-vinyl"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-white mb-2">Violonchelo</h3>
          <p class="text-stone-300 text-sm leading-relaxed mb-5">
            Sonoridad profunda y cálida. Aprende conducción de arco, cambios de posición fluidos y técnica postural saludable paso a paso.
          </p>
          <button
            onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300', 'Violonchelo')"
            class="text-gold-light hover:text-gold text-xs font-bold uppercase tracking-wider inline-flex items-center gap-2 transition"
          >
            <span>Reservar cupo en Violonchelo</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </div>

        <!-- Especialidad 5: Canto -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition group">
          <div class="w-12 h-12 rounded-full bg-gold/15 border border-gold/40 text-gold flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-microphone-lines"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-white mb-2">Técnica Vocal y Canto</h3>
          <p class="text-stone-300 text-sm leading-relaxed mb-5">
            Respiración diafragmática, colocación resonancial, ampliación de registro vocal sin fatiga laríngea e interpretación escénica con seguridad.
          </p>
          <button
            onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300', 'Canto')"
            class="text-gold-light hover:text-gold text-xs font-bold uppercase tracking-wider inline-flex items-center gap-2 transition"
          >
            <span>Reservar cupo en Canto</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </div>

        <!-- Especialidad 6: Artes Plásticas -->
        <div class="bg-surface rounded-2xl p-7 gold-border-subtle hover:gold-border-strong transition group">
          <div class="w-12 h-12 rounded-full bg-gold/15 border border-gold/40 text-gold flex items-center justify-center text-xl mb-5">
            <i class="fa-solid fa-palette"></i>
          </div>
          <h3 class="font-serif text-xl font-bold text-white mb-2">Artes Plásticas y Dibujo</h3>
          <p class="text-stone-300 text-sm leading-relaxed mb-5">
            Fundamentos de dibujo académico, proporción, claroscuro, teoría del color y técnicas pictóricas para potenciar la percepción visual y creatividad.
          </p>
          <button
            onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300', 'Artes Plásticas')"
            class="text-gold-light hover:text-gold text-xs font-bold uppercase tracking-wider inline-flex items-center gap-2 transition"
          >
            <span>Reservar cupo en Artes Plásticas</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- =========================================================================
       NUEVA SECCIÓN: GALERÍA DE FOTOS ("EL ESTUDIO & INSTRUMENTOS")
       Para poner tus fotos propias: reemplaza la URL en src="..." por la ruta
       de tu foto (por ejemplo: "fotos/guitarra-esparta.jpg")
       ========================================================================= -->
  <section id="galeria" class="py-20 lg:py-24 bg-charcoal/50 border-b border-gold/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-14 gap-6">
        <div>
          <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]">Ambientes e Instrumentos</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-3">
            El Estudio & Instrumentos
          </h2>
        </div>
        <p class="text-stone-400 max-w-md text-sm sm:text-base">
          Explora nuestras cátedras y espacios diseñados para el aprendizaje musical y artístico sin distracciones. Haz clic en cualquier fotografía para ampliarla.
        </p>
      </div>

      <!-- Cuadrícula Fotográfica Responsiva -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

        <!-- Foto 1 (Destacada 2 columnas en desktop) -->
        <div
          onclick="openLightbox(this)"
          data-title="Cátedra de Guitarra Clásica y Flamenca"
          data-desc="Entrenamiento técnico y biomecánico de ambas manos, lectura musical y repertorio acústico de concierto."
          class="sm:col-span-2 group relative rounded-2xl overflow-hidden gold-border-subtle hover:gold-border-strong cursor-pointer bg-surface h-72 sm:h-80 shadow-gold-card"
        >
          <!-- REEMPLAZA AQUÍ CON TU FOTO REAL -->
          <img
            src="https://images.unsplash.com/photo-1510915361894-db8b60106cb1?auto=format&fit=crop&w=1200&q=80"
            alt="Cátedra de Guitarra Clásica y Flamenca en Esparta"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-700"
            onerror="this.src='https://placehold.co/1200x700/19191F/D4AF37?text=Guitarra+Clasica+y+Flamenca';"
          >
          <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/45 to-transparent"></div>
          <div class="absolute top-4 right-4 w-9 h-9 rounded-full bg-obsidian/70 border border-gold/40 text-gold flex items-center justify-center opacity-80 group-hover:opacity-100 transition">
            <i class="fa-solid fa-expand text-xs"></i>
          </div>
          <div class="absolute bottom-0 left-0 right-0 p-6">
            <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Cátedra Principal</span>
            <h3 class="font-serif text-xl font-bold text-white mt-1">Cátedra de Guitarra Clásica y Flamenca</h3>
            <p class="text-stone-300 text-xs sm:text-sm mt-1">Entrenamiento técnico, pulsación limpia y repertorio personalizado.</p>
          </div>
        </div>

        <!-- Foto 2 -->
        <div
          onclick="openLightbox(this)"
          data-title="Sala de Piano y Lenguaje Musical"
          data-desc="Sesiones individuales de 50 minutos enfocadas en independencia digital, lectura a primera vista y armonía."
          class="group relative rounded-2xl overflow-hidden gold-border-subtle hover:gold-border-strong cursor-pointer bg-surface h-72 sm:h-80 shadow-gold-card"
        >
          <!-- REEMPLAZA AQUÍ CON TU FOTO REAL -->
          <img
            src="https://images.unsplash.com/photo-1520523839897-bd0b52f945a0?auto=format&fit=crop&w=900&q=80"
            alt="Sala de Piano y Lenguaje Musical"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-700"
            onerror="this.src='https://placehold.co/900x700/19191F/D4AF37?text=Sala+de+Piano';"
          >
          <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/45 to-transparent"></div>
          <div class="absolute top-4 right-4 w-9 h-9 rounded-full bg-obsidian/70 border border-gold/40 text-gold flex items-center justify-center opacity-80 group-hover:opacity-100 transition">
            <i class="fa-solid fa-expand text-xs"></i>
          </div>
          <div class="absolute bottom-0 left-0 right-0 p-6">
            <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Teclado y Armonía</span>
            <h3 class="font-serif text-lg font-bold text-white mt-1">Sala de Piano y Lenguaje Musical</h3>
            <p class="text-stone-300 text-xs mt-1">Técnica postural relajada y lectura musical progresiva.</p>
          </div>
        </div>

        <!-- Foto 3 -->
        <div
          onclick="openLightbox(this)"
          data-title="Cuerdas: Violín y Violonchelo"
          data-desc="Acompañamiento paso a paso en conducción de arco, afinación auditiva y postura ergonómica desde nivel inicial."
          class="group relative rounded-2xl overflow-hidden gold-border-subtle hover:gold-border-strong cursor-pointer bg-surface h-72 shadow-gold-card"
        >
          <!-- REEMPLAZA AQUÍ CON TU FOTO REAL -->
          <img
            src="https://images.unsplash.com/photo-1612225330812-01a9c6b355ec?auto=format&fit=crop&w=900&q=80"
            alt="Cuerdas: Violín y Violonchelo"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-700"
            onerror="this.src='https://placehold.co/900x700/19191F/D4AF37?text=Violin+y+Violonchelo';"
          >
          <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/45 to-transparent"></div>
          <div class="absolute top-4 right-4 w-9 h-9 rounded-full bg-obsidian/70 border border-gold/40 text-gold flex items-center justify-center opacity-80 group-hover:opacity-100 transition">
            <i class="fa-solid fa-expand text-xs"></i>
          </div>
          <div class="absolute bottom-0 left-0 right-0 p-6">
            <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Cuerdas Frotadas</span>
            <h3 class="font-serif text-lg font-bold text-white mt-1">Cuerdas: Violín y Violonchelo</h3>
            <p class="text-stone-300 text-xs mt-1">Afinación precisa y sonoridad expresiva sin tensión.</p>
          </div>
        </div>

        <!-- Foto 4 -->
        <div
          onclick="openLightbox(this)"
          data-title="Taller de Canto y Técnica Vocal"
          data-desc="Entrenamiento respiratorio, colocación resonancial y proyección escénica cuidando la salud de tu voz."
          class="group relative rounded-2xl overflow-hidden gold-border-subtle hover:gold-border-strong cursor-pointer bg-surface h-72 shadow-gold-card"
        >
          <!-- REEMPLAZA AQUÍ CON TU FOTO REAL -->
          <img
            src="https://images.unsplash.com/photo-1516280440614-37939bbacd81?auto=format&fit=crop&w=900&q=80"
            alt="Taller de Canto y Técnica Vocal"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-700"
            onerror="this.src='https://placehold.co/900x700/19191F/D4AF37?text=Taller+de+Canto';"
          >
          <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/45 to-transparent"></div>
          <div class="absolute top-4 right-4 w-9 h-9 rounded-full bg-obsidian/70 border border-gold/40 text-gold flex items-center justify-center opacity-80 group-hover:opacity-100 transition">
            <i class="fa-solid fa-expand text-xs"></i>
          </div>
          <div class="absolute bottom-0 left-0 right-0 p-6">
            <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Expresión Vocal</span>
            <h3 class="font-serif text-lg font-bold text-white mt-1">Taller de Canto y Expresión</h3>
            <p class="text-stone-300 text-xs mt-1">Control respiratorio, afinación e interpretación en vivo.</p>
          </div>
        </div>

        <!-- Foto 5 -->
        <div
          onclick="openLightbox(this)"
          data-title="Préstamo de Instrumentos y Artes Plásticas"
          data-desc="Contamos con instrumentos listos en estudio previa coordinación para que inicies tu formación sin barreras."
          class="group relative rounded-2xl overflow-hidden gold-border-subtle hover:gold-border-strong cursor-pointer bg-surface h-72 shadow-gold-card"
        >
          <!-- REEMPLAZA AQUÍ CON TU FOTO REAL -->
          <img
            src="https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&fit=crop&w=900&q=80"
            alt="Artes Plásticas y Préstamo de Instrumentos"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-700"
            onerror="this.src='https://placehold.co/900x700/19191F/D4AF37?text=Artes+Plasticas+y+Estudio';"
          >
          <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/45 to-transparent"></div>
          <div class="absolute top-4 right-4 w-9 h-9 rounded-full bg-obsidian/70 border border-gold/40 text-gold flex items-center justify-center opacity-80 group-hover:opacity-100 transition">
            <i class="fa-solid fa-expand text-xs"></i>
          </div>
          <div class="absolute bottom-0 left-0 right-0 p-6">
            <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Arte y Facilidades</span>
            <h3 class="font-serif text-lg font-bold text-white mt-1">Artes Plásticas & Préstamo</h3>
            <p class="text-stone-300 text-xs mt-1">Dibujo académico, pintura e instrumentos disponibles en aula.</p>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =========================================================================
       NUEVA SECCIÓN: TESTIMONIOS ("VOCES DE NUESTROS ESTUDIANTES Y FAMILIAS")
       Edita libremente los nombres, programas y comentarios de cada tarjeta.
       ========================================================================= -->
  <section id="testimonios" class="py-20 lg:py-24 border-b border-gold/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]">Experiencias Reales</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-3">
          Voces de Nuestros Estudiantes y Familias
        </h2>
        <p class="text-stone-400 mt-4 text-sm sm:text-base">
          El progreso de cada estudiante es nuestro mayor respaldo. Conoce la experiencia de quienes ya entrenan bajo la metodología Esparta en Arequipa y modalidad virtual.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-7">

        <!-- Testimonio 1 -->
        <article class="bg-surface rounded-2xl p-8 gold-border-subtle hover:gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between relative">
          <div>
            <div class="flex items-center justify-between mb-5">
              <div class="flex items-center gap-1 text-gold text-sm" aria-label="Calificación 5 de 5 estrellas">
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
              </div>
              <i class="fa-solid fa-quote-right text-gold/25 text-2xl"></i>
            </div>

            <p class="text-stone-300 text-sm leading-relaxed italic mb-6">
              “Empezamos con la Evaluación Musical Diagnóstica porque mi hijo de 8 años dudaba entre guitarra y piano. En esa primera sesión descubrimos su afinidad natural por el piano. Las clases 1 a 1 de 50 minutos mantienen su concentración al máximo y hoy lee partituras con alegría.”
            </p>
          </div>

          <div class="pt-5 border-t border-gold/15 flex items-center gap-3.5">
            <div class="w-11 h-11 rounded-full bg-gold/20 border border-gold/50 text-gold-light font-serif font-bold flex items-center justify-center flex-shrink-0">
              VM
            </div>
            <div>
              <h3 class="font-serif text-sm font-bold text-white">Valeria Mendoza</h3>
              <p class="text-xs text-gold-light">Mamá de alumno de Piano (8 años) • Arequipa</p>
            </div>
          </div>
        </article>

        <!-- Testimonio 2 -->
        <article class="bg-gradient-to-b from-[#1D1B14] to-surface rounded-2xl p-8 gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between relative">
          <div>
            <div class="flex items-center justify-between mb-5">
              <div class="flex items-center gap-1 text-gold text-sm" aria-label="Calificación 5 de 5 estrellas">
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
              </div>
              <i class="fa-solid fa-quote-right text-gold/30 text-2xl"></i>
            </div>

            <p class="text-stone-200 text-sm leading-relaxed italic mb-6">
              “Durante años intenté aprender guitarra por mi cuenta con videos, pero siempre me estancaba y sentía tensión en la mano izquierda. Con el Paquete de 12 Clases en Esparta entendí la biomecánica correcta y el lenguaje musical desde la base. El avance es real y medible.”
            </p>
          </div>

          <div class="pt-5 border-t border-gold/20 flex items-center gap-3.5">
            <div class="w-11 h-11 rounded-full bg-gold-metallic text-obsidian font-serif font-bold flex items-center justify-center flex-shrink-0">
              CH
            </div>
            <div>
              <h3 class="font-serif text-sm font-bold text-white">Carlos Huamán</h3>
              <p class="text-xs text-gold-light">Alumno de Guitarra Clásica y Flamenca</p>
            </div>
          </div>
        </article>

        <!-- Testimonio 3 -->
        <article class="bg-surface rounded-2xl p-8 gold-border-subtle hover:gold-border-strong transition duration-300 shadow-gold-card flex flex-col justify-between relative">
          <div>
            <div class="flex items-center justify-between mb-5">
              <div class="flex items-center gap-1 text-gold text-sm" aria-label="Calificación 5 de 5 estrellas">
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
              </div>
              <i class="fa-solid fa-quote-right text-gold/25 text-2xl"></i>
            </div>

            <p class="text-stone-300 text-sm leading-relaxed italic mb-6">
              “Lo que más valoro de Esparta es que no son aulas llenas donde nadie corrige tu postura. El trato es totalmente personalizado, coordinaron el préstamo de instrumento cuando inicié y ahora continúo mis sesiones virtuales con la misma exigencia y calidez.”
            </p>
          </div>

          <div class="pt-5 border-t border-gold/15 flex items-center gap-3.5">
            <div class="w-11 h-11 rounded-full bg-gold/20 border border-gold/50 text-gold-light font-serif font-bold flex items-center justify-center flex-shrink-0">
              LP
            </div>
            <div>
              <h3 class="font-serif text-sm font-bold text-white">Lucía Paredes</h3>
              <p class="text-xs text-gold-light">Alumna de Canto y Violín • Modalidad Virtual</p>
            </div>
          </div>
        </article>

      </div>
    </div>
  </section>

  <!-- SECCIÓN PLANES Y PRECIOS (CON BOTÓN COMPRAR -> WHATSAPP) -->
  <section id="planes" class="py-20 lg:py-28 bg-charcoal/50 border-b border-gold/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]">Inversión y Matrícula Directa</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-3">
          Elige tu Plan de Formación Esparta
        </h2>
        <p class="text-stone-400 mt-4 text-sm sm:text-base">
          Selecciona el programa ideal para ti. Al hacer clic en <strong class="text-gold-light">COMPRAR AHORA</strong>, prepararemos tu orden personalizada y te conectaremos directamente con nuestro WhatsApp oficial (<span class="text-gold-light font-semibold">957 976 765</span>) para coordinar horarios y pago.
        </p>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 items-stretch">

        <!-- PLAN 1: Evaluación Musical Diagnóstica — S/ 40 -->
        <div class="bg-surface rounded-3xl p-7 gold-border-subtle flex flex-col justify-between shadow-gold-card">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Primer Paso</span>
              <span class="px-2.5 py-1 rounded-full bg-obsidian border border-gold/30 text-stone-300 text-[11px]">1 Sesión • 50 min</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-white mb-2">
              Evaluación Musical Diagnóstica
            </h3>
            <div class="my-4 pb-4 border-b border-gold/15">
              <span class="font-serif text-3xl font-extrabold text-gold-metallic">S/ 40</span>
              <span class="text-xs text-stone-400 block mt-0.5">Pago único • Sesión individual</span>
            </div>
            <p class="text-stone-400 text-xs sm:text-sm leading-relaxed mb-5">
              Diagnóstico musical y biomecánico para descubrir tu afinidad natural con cada instrumento antes de elegir.
            </p>

            <ul class="space-y-2.5 text-xs sm:text-sm text-stone-300 mb-7">
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Test de afinidad auditiva, ritmo y coordinación motriz</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Prueba guiada con instrumentos del estudio</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Ruta personalizada según tus metas artísticas</span>
              </li>
            </ul>
          </div>

          <div class="pt-4 border-t border-gold/15">
            <button
              onclick="openPurchaseModal('Evaluación Musical Diagnóstica — S/ 40')"
              class="w-full py-3.5 px-4 rounded-xl bg-obsidian hover:bg-gold hover:text-obsidian text-gold-light border border-gold font-bold text-xs tracking-wider uppercase transition duration-300 flex items-center justify-center gap-2"
            >
              <i class="fa-brands fa-whatsapp text-base"></i>
              <span>COMPRAR AHORA</span>
            </button>
          </div>
        </div>

        <!-- PLAN 2: Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300 (PLAN ESTRELLA) -->
        <div class="bg-gradient-to-b from-[#211E14] via-surface to-surface rounded-3xl p-7 border-2 border-gold flex flex-col justify-between shadow-gold-glow relative lg:-translate-y-3">
          <div class="absolute -top-3.5 left-1/2 -translate-x-1/2 bg-gold-metallic text-obsidian text-[10px] font-extrabold uppercase tracking-widest px-4 py-1 rounded-full shadow-lg whitespace-nowrap">
            ★ Plan Estrella Presencial
          </div>

          <div>
            <div class="flex items-center justify-between gap-2 mb-3 mt-1">
              <span class="text-[11px] font-bold uppercase tracking-widest text-gold-light">Arequipa Estudio</span>
              <span class="px-2.5 py-1 rounded-full bg-gold/20 border border-gold/50 text-gold-light text-[11px] font-semibold">12 Clases • 50 min</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-white mb-2">
              Paquete Esparta 12 Clases (Presencial)
            </h3>
            <div class="my-4 pb-4 border-b border-gold/25">
              <span class="font-serif text-3xl sm:text-4xl font-extrabold text-gold-metallic">S/ 300</span>
              <span class="text-xs text-stone-300 block mt-0.5">12 sesiones 1 a 1 en Arequipa (S/ 25 por clase)</span>
            </div>
            <p class="text-stone-300 text-xs sm:text-sm leading-relaxed mb-5">
              Formación integral 1 a 1 en estudio con enseñanza de lenguaje musical, técnica y biomecánica aplicada.
            </p>

            <ul class="space-y-2.5 text-xs sm:text-sm text-stone-200 mb-7">
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-shield-halved text-gold mt-1"></i>
                <span><strong>12 clases individuales 1 a 1</strong> de 50 minutos</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-shield-halved text-gold mt-1"></i>
                <span><strong>Préstamo de instrumento</strong> previa coordinación</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-shield-halved text-gold mt-1"></i>
                <span>Lenguaje musical, partituras y guía semanal</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-shield-halved text-gold mt-1"></i>
                <span>Horarios flexibles coordinados con tu maestro</span>
              </li>
            </ul>
          </div>

          <div class="pt-4 border-t border-gold/25">
            <button
              onclick="openPurchaseModal('Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300')"
              class="w-full py-3.5 px-4 rounded-xl bg-gold-metallic text-obsidian font-extrabold text-xs tracking-wider uppercase shadow-gold-glow transition transform hover:-translate-y-0.5 flex items-center justify-center gap-2"
            >
              <i class="fa-brands fa-whatsapp text-lg"></i>
              <span>COMPRAR AHORA</span>
            </button>
          </div>
        </div>

        <!-- PLAN 3: Paquete Esparta 12 Clases (Modalidad Virtual) — S/ 250 -->
        <div class="bg-surface rounded-3xl p-7 gold-border-subtle flex flex-col justify-between shadow-gold-card">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="text-[11px] font-bold uppercase tracking-widest text-gold">En Vivo Online</span>
              <span class="px-2.5 py-1 rounded-full bg-obsidian border border-gold/30 text-stone-300 text-[11px]">12 Clases • 50 min</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-white mb-2">
              Paquete Esparta 12 Clases (Virtual)
            </h3>
            <div class="my-4 pb-4 border-b border-gold/15">
              <span class="font-serif text-3xl font-extrabold text-gold-metallic">S/ 250</span>
              <span class="text-xs text-stone-400 block mt-0.5">12 sesiones en vivo 1 a 1 desde casa</span>
            </div>
            <p class="text-stone-400 text-xs sm:text-sm leading-relaxed mb-5">
              Acompañamiento personalizado en tiempo real desde cualquier ciudad o país con material digital progresivo.
            </p>

            <ul class="space-y-2.5 text-xs sm:text-sm text-stone-300 mb-7">
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>12 sesiones individuales en vivo de 50 minutos</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Corrección postural y técnica en tiempo real</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Partituras, audios de apoyo y seguimiento continuo</span>
              </li>
            </ul>
          </div>

          <div class="pt-4 border-t border-gold/15">
            <button
              onclick="openPurchaseModal('Paquete Esparta 12 Clases (Modalidad Virtual) — S/ 250')"
              class="w-full py-3.5 px-4 rounded-xl bg-obsidian hover:bg-gold hover:text-obsidian text-gold-light border border-gold font-bold text-xs tracking-wider uppercase transition duration-300 flex items-center justify-center gap-2"
            >
              <i class="fa-brands fa-whatsapp text-base"></i>
              <span>COMPRAR AHORA</span>
            </button>
          </div>
        </div>

        <!-- PLAN 4: Programa Dúo (Máx. 2 alumnos) — S/ 220 por alumno -->
        <div class="bg-surface rounded-3xl p-7 gold-border-subtle flex flex-col justify-between shadow-gold-card">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Máx. 2 Alumnos</span>
              <span class="px-2.5 py-1 rounded-full bg-obsidian border border-gold/30 text-stone-300 text-[11px]">50 min por sesión</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-white mb-2">
              Programa Dúo Personalizado
            </h3>
            <div class="my-4 pb-4 border-b border-gold/15">
              <span class="font-serif text-3xl font-extrabold text-gold-metallic">S/ 220</span>
              <span class="text-xs text-stone-400 block mt-0.5">Por alumno • Paquete compartido</span>
            </div>
            <p class="text-stone-400 text-xs sm:text-sm leading-relaxed mb-5">
              Ideal para hermanos, parejas o amigos que desean avanzar juntos con atención individualizada.
            </p>

            <ul class="space-y-2.5 text-xs sm:text-sm text-stone-300 mb-7">
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Cupo estricto de <strong>máximo 2 estudiantes</strong></span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Corrección técnica individual y ensamble</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-check text-gold mt-1"></i>
                <span>Préstamo de instrumentos en aula disponible</span>
              </li>
            </ul>
          </div>

          <div class="pt-4 border-t border-gold/15">
            <button
              onclick="openPurchaseModal('Programa Dúo (Máx. 2 alumnos) — S/ 220 por alumno')"
              class="w-full py-3.5 px-4 rounded-xl bg-obsidian hover:bg-gold hover:text-obsidian text-gold-light border border-gold font-bold text-xs tracking-wider uppercase transition duration-300 flex items-center justify-center gap-2"
            >
              <i class="fa-brands fa-whatsapp text-base"></i>
              <span>COMPRAR AHORA</span>
            </button>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- FOOTER Y CONTACTO -->
  <footer id="contacto" class="bg-obsidian pt-16 pb-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid md:grid-cols-3 gap-10 pb-12 border-b border-gold/15">
        <!-- Columna 1: Identidad -->
        <div class="space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-full overflow-hidden border border-gold/60 bg-obsidian">
              <img
                src="Gemini_Generated_Image_7ae5f40bcb9ec119.jpeg"
                alt="Logo Esparta Footer"
                class="w-full h-full object-cover"
                onerror="this.style.display='none';"
              >
            </div>
            <div>
              <h4 class="font-serif text-lg font-bold tracking-widest text-gold-metallic">ESPARTA</h4>
              <p class="text-[11px] uppercase tracking-widest text-stone-400">Escuela de Música y Arte</p>
            </div>
          </div>
          <p class="text-stone-400 text-sm leading-relaxed">
            Forjando músicos y artistas con disciplina, sensibilidad y excelencia técnica en Arequipa y el mundo.
          </p>
        </div>

        <!-- Columna 2: Modalidades y Ubicación -->
        <div class="space-y-3">
          <h4 class="font-serif text-base font-bold text-gold-light uppercase tracking-wider">Sede y Modalidades</h4>
          <ul class="space-y-2.5 text-sm text-stone-300">
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-location-dot text-gold w-4"></i>
              <span>Arequipa, Perú (Atención previa cita y horarios programados)</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-chalkboard-user text-gold w-4"></i>
              <span>Clases Presenciales 1 a 1 y Dúo (Máx. 2 alumnos)</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-video text-gold w-4"></i>
              <span>Clases Virtuales en Vivo (Sesiones de 50 minutos)</span>
            </li>
          </ul>
        </div>

        <!-- Columna 3: Atención Directa -->
        <div class="space-y-4">
          <h4 class="font-serif text-base font-bold text-gold-light uppercase tracking-wider">Atención Inmediata</h4>
          <p class="text-sm text-stone-400">
            ¿Tienes dudas sobre horarios, préstamo de instrumentos o niveles? Escríbenos directamente al <strong class="text-gold-light">957 976 765</strong>.
          </p>
          <div class="flex flex-wrap gap-3">
            <button
              onclick="openDirectWhatsApp('Hola Escuela de Música y Arte Esparta, quisiera consultar disponibilidad de horarios.')"
              class="bg-gold-metallic text-obsidian font-bold text-xs px-5 py-3 rounded-xl inline-flex items-center gap-2 shadow-gold-glow"
            >
              <i class="fa-brands fa-whatsapp text-base"></i>
              <span>Chatear por WhatsApp</span>
            </button>
            <button
              onclick="openConfigModal()"
              class="bg-surface hover:bg-charcoal text-stone-300 gold-border-subtle text-xs px-4 py-3 rounded-xl inline-flex items-center gap-2 transition"
            >
              <i class="fa-solid fa-sliders text-gold"></i>
              <span>Configurar WhatsApp</span>
            </button>
          </div>
        </div>
      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
        <p>© 2026 Escuela de Música y Arte Esparta — Arequipa, Perú. Todos los derechos reservados.</p>
        <p class="text-gold/70 font-serif tracking-wider">DISCIPLINA • ARTE • EXCELENCIA</p>
      </div>
    </div>
  </footer>

  <!-- BOTÓN FLOTANTE DE WHATSAPP -->
  <button
    onclick="openDirectWhatsApp('Hola Escuela de Música y Arte Esparta, vengo desde su página web y deseo más información.')"
    aria-label="Contactar por WhatsApp"
    class="fixed bottom-6 right-6 z-40 w-14 h-14 sm:w-16 sm:h-16 rounded-full bg-gold-metallic text-obsidian shadow-gold-glow flex items-center justify-center text-2xl sm:text-3xl transition transform hover:scale-110 border-2 border-obsidian"
  >
    <i class="fa-brands fa-whatsapp"></i>
  </button>

  <!-- VISOR LIGHTBOX PARA LA GALERÍA DE FOTOS -->
  <div id="lightboxModal" onclick="closeLightbox(event)" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/90 backdrop-blur-md p-4">
    <div class="relative max-w-4xl w-full bg-charcoal gold-border-strong rounded-3xl overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
      <button
        onclick="closeLightbox()"
        aria-label="Cerrar imagen"
        class="absolute top-4 right-4 z-10 w-10 h-10 rounded-full bg-obsidian/80 border border-gold/50 text-gold hover:bg-gold hover:text-obsidian flex items-center justify-center transition"
      >
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
      <div class="bg-obsidian max-h-[68vh] overflow-hidden flex items-center justify-center">
        <img id="lightboxImg" src="" alt="Vista ampliada" class="w-full h-full object-contain max-h-[68vh]">
      </div>
      <div class="p-6 bg-charcoal border-t border-gold/20">
        <h3 id="lightboxTitle" class="font-serif text-xl font-bold text-gold-light"></h3>
        <p id="lightboxDesc" class="text-stone-300 text-sm mt-1.5"></p>
      </div>
    </div>
  </div>

  <!-- MODAL DE CONFIRMACIÓN DE COMPRA -> REDIRECCIÓN A WHATSAPP -->
  <div id="purchaseModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="bg-charcoal gold-border-strong rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl relative">
      <button
        onclick="closePurchaseModal()"
        aria-label="Cerrar ventana"
        class="absolute top-5 right-5 w-9 h-9 rounded-full bg-surface text-stone-400 hover:text-gold flex items-center justify-center transition"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>

      <div class="flex items-center gap-3 mb-5">
        <div class="w-11 h-11 rounded-full bg-gold-metallic text-obsidian flex items-center justify-center text-xl font-bold">
          <i class="fa-brands fa-whatsapp"></i>
        </div>
        <div>
          <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Orden Directa por WhatsApp</span>
          <h3 class="font-serif text-xl font-bold text-white">Completa tu Reserva</h3>
        </div>
      </div>

      <form id="whatsappOrderForm" onsubmit="submitWhatsAppOrder(event)" class="space-y-4">
        <!-- Plan Seleccionado -->
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-stone-400 mb-1.5">Plan Seleccionado</label>
          <input
            type="text"
            id="orderPlan"
            readonly
            class="w-full px-4 py-3 rounded-xl bg-obsidian border border-gold/40 text-gold-light font-semibold text-sm focus:outline-none"
          >
        </div>

        <!-- Nombre del Alumno -->
        <div>
          <label for="studentName" class="block text-xs font-semibold uppercase tracking-wider text-stone-400 mb-1.5">Nombre del Alumno (o Apoderado) *</label>
          <input
            type="text"
            id="studentName"
            required
            placeholder="Ej. Carlos Mendoza"
            class="w-full px-4 py-3 rounded-xl bg-surface border border-gold/25 text-white placeholder-stone-500 text-sm focus:border-gold focus:outline-none"
          >
        </div>

        <!-- Especialidad / Instrumento -->
        <div>
          <label for="orderInstrument" class="block text-xs font-semibold uppercase tracking-wider text-stone-400 mb-1.5">Especialidad o Instrumento de Interés</label>
          <select
            id="orderInstrument"
            class="w-full px-4 py-3 rounded-xl bg-surface border border-gold/25 text-white text-sm focus:border-gold focus:outline-none"
          >
            <option value="Guitarra Clásica y Flamenca">Guitarra Clásica y Flamenca</option>
            <option value="Piano">Piano</option>
            <option value="Violín">Violín</option>
            <option value="Violonchelo">Violonchelo</option>
            <option value="Canto">Canto</option>
            <option value="Artes Plásticas">Artes Plásticas</option>
            <option value="Aún por definir (Evaluación Diagnóstica)">Aún por definir (Evaluación Diagnóstica)</option>
          </select>
        </div>

        <!-- Modalidad y Préstamo de Instrumento -->
        <div class="grid sm:grid-cols-2 gap-3">
          <div>
            <label for="orderModality" class="block text-xs font-semibold uppercase tracking-wider text-stone-400 mb-1.5">Modalidad</label>
            <select
              id="orderModality"
              class="w-full px-4 py-3 rounded-xl bg-surface border border-gold/25 text-white text-sm focus:border-gold focus:outline-none"
            >
              <option value="Presencial (Arequipa)">Presencial (Arequipa)</option>
              <option value="Virtual en Vivo">Virtual en Vivo</option>
            </select>
          </div>
          <div>
            <label for="orderLoan" class="block text-xs font-semibold uppercase tracking-wider text-stone-400 mb-1.5">¿Requiere préstamo de instrumento?</label>
            <select
              id="orderLoan"
              class="w-full px-4 py-3 rounded-xl bg-surface border border-gold/25 text-white text-sm focus:border-gold focus:outline-none"
            >
              <option value="No, tengo instrumento propio">No, tengo instrumento</option>
              <option value="Sí, deseo coordinar préstamo">Sí, coordinar préstamo</option>
            </select>
          </div>
        </div>

        <div class="pt-3 flex flex-col sm:flex-row gap-3">
          <button
            type="submit"
            class="w-full py-4 px-6 rounded-xl bg-gold-metallic text-obsidian font-extrabold text-sm uppercase tracking-wider shadow-gold-glow transition flex items-center justify-center gap-2"
          >
            <i class="fa-brands fa-whatsapp text-xl"></i>
            <span>Enviar Pedido a WhatsApp</span>
          </button>
        </div>
        <p class="text-[11px] text-center text-stone-400">
          Serás redirigido a WhatsApp con tu mensaje listo para enviar al número <span id="modalPhonePreview" class="text-gold-light font-semibold">+51 957 976 765</span>.
        </p>
      </form>
    </div>
  </div>

  <!-- MODAL CONFIGURACIÓN DE NÚMERO DE WHATSAPP DEL DIRECTOR -->
  <div id="configModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="bg-charcoal gold-border-strong rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl relative">
      <button
        onclick="closeConfigModal()"
        aria-label="Cerrar configuración"
        class="absolute top-5 right-5 w-9 h-9 rounded-full bg-surface text-stone-400 hover:text-gold flex items-center justify-center transition"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>

      <div class="flex items-center gap-3 mb-4">
        <div class="w-10 h-10 rounded-xl bg-gold/20 border border-gold/40 text-gold flex items-center justify-center">
          <i class="fa-solid fa-gear"></i>
        </div>
        <div>
          <span class="text-[11px] font-bold uppercase tracking-widest text-gold">Panel del Administrador</span>
          <h3 class="font-serif text-lg font-bold text-white">Número de WhatsApp</h3>
        </div>
      </div>

      <p class="text-xs text-stone-300 leading-relaxed mb-4">
        Tu número actual configurado es <strong class="text-gold-light">51957976765</strong>. Si deseas probar con otro número, ingrésalo con el código de país <strong class="text-gold-light">51</strong> (sin el signo + ni espacios).
      </p>

      <div class="space-y-4">
        <div>
          <label for="adminPhoneInput" class="block text-xs font-semibold uppercase tracking-wider text-stone-400 mb-1.5">Número WhatsApp (Ej. 51957976765)</label>
          <input
            type="tel"
            id="adminPhoneInput"
            placeholder="51957976765"
            class="w-full px-4 py-3 rounded-xl bg-surface border border-gold/40 text-white font-mono text-sm focus:border-gold focus:outline-none"
          >
        </div>

        <div id="configFeedback" class="hidden text-xs text-emerald-400 bg-emerald-950/60 border border-emerald-500/40 rounded-lg px-3 py-2">
          ✓ Número actualizado correctamente.
        </div>

        <div class="flex flex-col sm:flex-row gap-2.5">
          <button
            onclick="saveAdminPhone()"
            class="flex-1 py-3 px-4 rounded-xl bg-gold-metallic text-obsidian font-bold text-xs uppercase tracking-wider"
          >
            Guardar Número
          </button>
          <button
            onclick="copySampleLink()"
            class="py-3 px-4 rounded-xl bg-surface hover:bg-obsidian text-gold-light gold-border-subtle font-semibold text-xs flex items-center justify-center gap-1.5"
          >
            <i class="fa-regular fa-copy"></i>
            <span>Copiar Enlace</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // CONFIGURACIÓN PRINCIPAL DE WHATSAPP (EDITA AQUÍ TU NÚMERO SI LO DESEAS)
    // Formato: Código de país (51 para Perú) + número de 9 dígitos sin espacios
    // =========================================================================
    const DEFAULT_WHATSAPP_NUMBER = '51957976765';
    let escuelaWhatsAppNumber = localStorage.getItem('esparta_whatsapp_number') || DEFAULT_WHATSAPP_NUMBER;

    function formatDisplayPhone(raw) {
      const clean = raw.replace(/\D/g, '');
      if (clean.startsWith('51') && clean.length === 11) {
        return `+51 ${clean.slice(2, 5)} ${clean.slice(5, 8)} ${clean.slice(8)}`;
      }
      return `+${clean}`;
    }

    function syncPhoneDisplays() {
      const formatted = formatDisplayPhone(escuelaWhatsAppNumber);
      const topEl = document.getElementById('topPhoneDisplay');
      const modalEl = document.getElementById('modalPhonePreview');
      const inputEl = document.getElementById('adminPhoneInput');
      if (topEl) topEl.textContent = formatted;
      if (modalEl) modalEl.textContent = formatted;
      if (inputEl) inputEl.value = escuelaWhatsAppNumber;
    }

    // Menú móvil
    function toggleMobileMenu() {
      const menu = document.getElementById('mobileMenu');
      menu.classList.toggle('hidden');
    }

    // Redirección directa a WhatsApp con mensaje personalizado
    function openDirectWhatsApp(customText) {
      const cleanPhone = escuelaWhatsAppNumber.replace(/\D/g, '');
      const url = `https://wa.me/${cleanPhone}?text=${encodeURIComponent(customText)}`;
      window.open(url, '_blank', 'noopener,noreferrer');
    }

    // Visor Lightbox para ampliar fotografías de la galería
    function openLightbox(cardElement) {
      const img = cardElement.querySelector('img');
      const title = cardElement.getAttribute('data-title') || '';
      const desc = cardElement.getAttribute('data-desc') || '';

      document.getElementById('lightboxImg').src = img.src;
      document.getElementById('lightboxTitle').textContent = title;
      document.getElementById('lightboxDesc').textContent = desc;

      const modal = document.getElementById('lightboxModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightboxModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Modal de compra
    function openPurchaseModal(planName, defaultInstrument = '') {
      document.getElementById('orderPlan').value = planName;
      if (defaultInstrument) {
        const select = document.getElementById('orderInstrument');
        for (let i = 0; i < select.options.length; i++) {
          if (select.options[i].value === defaultInstrument) {
            select.selectedIndex = i;
            break;
          }
        }
      }
      // Ajustar modalidad sugerida automáticamente si elige plan presencial o virtual
      const modalitySelect = document.getElementById('orderModality');
      if (planName.toLowerCase().includes('virtual')) {
        modalitySelect.value = 'Virtual en Vivo';
      } else if (planName.toLowerCase().includes('presencial')) {
        modalitySelect.value = 'Presencial (Arequipa)';
      }

      syncPhoneDisplays();
      const modal = document.getElementById('purchaseModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closePurchaseModal() {
      const modal = document.getElementById('purchaseModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function submitWhatsAppOrder(event) {
      event.preventDefault();
      const plan = document.getElementById('orderPlan').value;
      const student = document.getElementById('studentName').value.trim();
      const instrument = document.getElementById('orderInstrument').value;
      const modality = document.getElementById('orderModality').value;
      const loan = document.getElementById('orderLoan').value;

      const message =
        `Hola *Escuela de Música y Arte Esparta*, quiero comprar/reservar el siguiente programa:\n\n` +
        `🛡️ *Plan:* ${plan}\n` +
        `👤 *Alumno:* ${student}\n` +
        `🎼 *Especialidad:* ${instrument}\n` +
        `📍 *Modalidad:* ${modality}\n` +
        `🎸 *Préstamo de instrumento:* ${loan}\n\n` +
        `Por favor, indíquenme los horarios disponibles y los datos para realizar el pago. ¡Gracias!`;

      closePurchaseModal();
      openDirectWhatsApp(message);
    }

    // Modal de configuración de WhatsApp
    function openConfigModal() {
      syncPhoneDisplays();
      document.getElementById('configFeedback').classList.add('hidden');
      const modal = document.getElementById('configModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfigModal() {
      const modal = document.getElementById('configModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function saveAdminPhone() {
      const input = document.getElementById('adminPhoneInput').value.replace(/\D/g, '');
      if (input.length >= 9) {
        escuelaWhatsAppNumber = input;
        localStorage.setItem('esparta_whatsapp_number', input);
        syncPhoneDisplays();
        const fb = document.getElementById('configFeedback');
        fb.textContent = `✓ Número actualizado a ${formatDisplayPhone(input)}.`;
        fb.classList.remove('hidden');
      }
    }

    function copySampleLink() {
      const cleanPhone = escuelaWhatsAppNumber.replace(/\D/g, '');
      const sampleUrl = `https://wa.me/${cleanPhone}?text=${encodeURIComponent('Hola Escuela de Música y Arte Esparta, quiero comprar el Paquete Esparta 12 Clases (Presencial Arequipa) — S/ 300.')}`;
      const tempInput = document.createElement('input');
      tempInput.value = sampleUrl;
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);

      const fb = document.getElementById('configFeedback');
      fb.textContent = '✓ Enlace wa.me copiado al portapapeles.';
      fb.classList.remove('hidden');
    }

    // Cerrar modales con tecla Escape
    document.addEventListener('keydown', function (e) {
      if (e.key === 'Escape') {
        closeLightbox();
        closePurchaseModal();
        closeConfigModal();
      }
    });

    // Inicialización al cargar
    window.addEventListener('DOMContentLoaded', syncPhoneDisplays);
  </script>
</body>
</html>
