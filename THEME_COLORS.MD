TU ACADEMIA ONLINE - GUÍA COMPLETA DE COLORES Y TEMA VISUAL
1. PALETA DE COLORES RECOMENDADA (Basada en Wellness Platforms)
OPCIÓN 1: ELEGANCIA MINIMALISTA (RECOMENDADA PARA MVP)
Basada en: Calm, Headspace, Ten Percent Happier

text
PRIMARY COLORS:
├─ Dark Charcoal/Navy: #1A1F2E (backgrounds principales)
├─ Blanco Puro: #FFFFFF (text on dark, cards)
├─ Gris Claro: #F5F5F5 (secondary backgrounds)
└─ Gris Medio: #A9A9A9 (text secundario)

ACCENT COLORS (Energy + Serenity Balance):
├─ Coral Suave: #FF6B6B (CTAs, highlights, energy)
├─ Peach/Naranja Cálido: #FFA366 (secondary CTAs)
├─ Sage Green: #6B8E7F (tranquilidad, naturaleza)
├─ Lavanda Suave: #B8A8D9 (spirituality, balance)
└─ Turquoise: #5DADE2 (clarity, calm)

HEX CODES COMPLETOS:
├─ Primary Dark: #1A1F2E
├─ Primary Light: #FFFFFF
├─ Accent Coral: #FF6B6B
├─ Accent Orange: #FFA366
├─ Accent Sage: #6B8E7F
├─ Accent Lavender: #B8A8D9
├─ Accent Turquoise: #5DADE2
├─ Secondary Gray: #E8E8E8
├─ Tertiary Gray: #757575
└─ Success Green: #52C41A
OPCIÓN 2: WARM & INVITING (Alternativa)
Basada en: Gaia, Yoga with Adriene, Insight Timer

text
PRIMARY COLORS:
├─ Warm Beige/Cream: #F9F7F4 (backgrounds)
├─ Deep Forest: #2D5016 (headers, dark text)
├─ Blanco Roto: #FAFAFA (cards)
└─ Warm Gray: #8B8680 (secondary text)

ACCENT COLORS:
├─ Terracotta/Rust: #C85A54 (energy, action)
├─ Warm Gold: #D4A574 (luxury, warmth)
├─ Sage Green: #7BA291 (nature, growth)
├─ Dusty Rose: #A78B9D (femininity, calm)
└─ Warm Copper: #B8860B (accents)
OPCIÓN 3: MODERN DARK MODE (Tech-Forward)
Basada en: Peloton, Apple Fitness+, Mirror

text
PRIMARY COLORS:
├─ Deep Black: #0F0F0F (backgrounds)
├─ Bright White: #FFFFFF (text)
├─ Dark Gray: #1A1A1A (cards)
└─ Medium Gray: #404040 (borders)

ACCENT COLORS:
├─ Vibrant Coral: #FF4757 (primary CTA)
├─ Magenta: #E91E63 (secondary energy)
├─ Neon Green: #00FF41 (accent)
├─ Electric Blue: #0084FF (highlights)
└─ Sunset Orange: #FF6B00 (warmth)
2. RECOMENDACIÓN FINAL: PALETA ELEGIDA PARA MVP
Tu Academia Online debería usar OPCIÓN 1 (Elegancia Minimalista) porque:
✅ Psicología del Color:

Dark Navy (#1A1F2E): Transmite profesionalismo, confianza, calma (ideal yoga)

Coral (#FF6B6B): Energía, acción, motivación (botones CTA)

Sage Green (#6B8E7F): Naturaleza, renovación, equilibrio (core wellness)

Lavanda (#B8A8D9): Espiritualidad, introspección (meditación)

✅ Accesibilidad:

Alto contraste entre dark navy y white (WCAG AAA compliant)

Suficiente contraste para usuarios con daltonismo

Readable en móvil bajo luz solar

✅ Benchmarking vs Competitors:

Calm: Blanco + Navy + Azul (similar estructura)

Headspace: Navy + Coral + Green (casi idéntico a nuestra recomendación)

Peloton: Black + Coral + Magenta (nuestro modelo es más calmado)

3. IMPLEMENTACIÓN EN CÓDIGO (Tailwind CSS)
javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        // Primary Colors
        'primary-dark': '#1A1F2E',
        'primary-light': '#FFFFFF',
        'primary-gray-light': '#F5F5F5',
        'primary-gray-med': '#A9A9A9',
        
        // Accent Colors
        'accent-coral': '#FF6B6B',
        'accent-orange': '#FFA366',
        'accent-sage': '#6B8E7F',
        'accent-lavender': '#B8A8D9',
        'accent-turquoise': '#5DADE2',
        'accent-success': '#52C41A',
      },
      backgroundColor: {
        'main': '#1A1F2E',
        'card': '#FFFFFF',
        'secondary': '#F5F5F5',
      },
      textColor: {
        'primary': '#1A1F2E',
        'secondary': '#A9A9A9',
        'light': '#FFFFFF',
      },
    },
  },
};

// Usage in components
export default function Button() {
  return (
    <button className="bg-accent-coral text-white hover:bg-accent-orange transition">
      Empieza Gratis
    </button>
  );
}

export default function Card() {
  return (
    <div className="bg-card text-primary-dark rounded-lg shadow-lg p-6">
      <h2 className="text-xl font-bold">Programa</h2>
      <p className="text-secondary">Descripción...</p>
    </div>
  );
}
4. COLOR USAGE GUIDE (Reglas de Aplicación)
4.1 BACKGROUNDS
Elemento	Color	Hex	Uso
Page Background	Dark Navy	#1A1F2E	Todas las páginas principales
Hero Section	Dark Navy	#1A1F2E	Landing, headers
Card Background	White	#FFFFFF	Course cards, program cards
Secondary Section	Light Gray	#F5F5F5	FAQ, testimonials, secondary content
Hover State (Card)	Very Light Gray	#F9F9F9	Card hover effect
4.2 TEXT
Elemento	Color	Hex	Uso
Headings/Primary Text	Dark Navy	#1A1F2E	H1, H2, labels
Body Text	Dark Navy	#1A1F2E	Paragraphs, descriptions
Secondary Text	Medium Gray	#A9A9A9	Timestamps, metadata, secondary info
Light Text (on dark)	White	#FFFFFF	Text on dark backgrounds
Links	Turquoise	#5DADE2	Hyperlinks (hover: darker)
4.3 CTAs & INTERACTIONS
Elemento	Color	Hex	Hover	Uso
Primary Button	Coral	#FF6B6B	#FF5252	"Empieza Gratis", "Compra Ahora"
Secondary Button	Orange	#FFA366	#FF8C42	"Cambiar Plan"
Success State	Sage Green	#6B8E7F	#5A7A6D	Confirmation messages
Danger State	Dark Red	#C85A54	#B84A44	Cancel, delete
Info State	Turquoise	#5DADE2	#4A9FD8	Information badges
Disabled State	Light Gray	#E0E0E0	N/A	Disabled buttons
4.4 SPECIAL ELEMENTS
Elemento	Color	Hex	Uso
Navigation Bar	Dark Navy	#1A1F2E	Top nav background
Icon (on light)	Sage Green	#6B8E7F	Category icons
Icon (on dark)	Coral	#FF6B6B	Hero icons
Badge/Tag	Lavender	#B8A8D9	"Popular", "New" badges
Divider Line	Light Gray	#E8E8E8	Separators
Input Border (focus)	Turquoise	#5DADE2	Form input focus state
Input Border (default)	Medium Gray	#CCCCCC	Form input default
5. EJEMPLOS DE COMPONENTES VISUALMENTE DISEÑADOS
5.1 LANDING PAGE HERO
text
┌─────────────────────────────────────────────────────┐
│                  [Dark Navy #1A1F2E]                │
│                                                     │
│         [Logo "e" - White]                         │
│                                                     │
│    Tu Academia Online                              │
│    [Coral #FF6B6B]                                 │
│                                                     │
│    Encuentra tu paz interior                       │
│    [White text]                                     │
│                                                     │
│    [Hero Image: Yoga studio, warm lighting]       │
│                                                     │
│    ┌─────────────────────┐                        │
│    │ EMPIEZA GRATIS      │ [Coral btn, hover orange]
│    └─────────────────────┘                        │
└─────────────────────────────────────────────────────┘
5.2 CATEGORY NAVIGATION (4 circles)
text
┌──────────────────────────────────────────────────────┐
│                                                      │
│   ◯ Yoga         ◯ Meditación  ◯ Fitness  ◯ Respiración
│   [Sage Green]   [Lavender]    [Turquoise] [Coral]   │
│   #6B8E7F        #B8A8D9       #5DADE2     #FF6B6B   │
│                                                      │
└──────────────────────────────────────────────────────┘
5.3 COURSE CARD
text
┌──────────────────────────────┐
│                              │
│  [Thumbnail Image]           │
│                              │
├──────────────────────────────┤
│ Flujo Matutino               │ [White bg]
│ [Primary Text: Navy]         │
│                              │
│ 14 clases • 3 horas 30 min  │
│ [Secondary Text: Gray]       │
│                              │
│ Nivel: Intermedio            │
│ [Badge: Lavender bg]         │
│                              │
│ ┌──────────────────────────┐ │
│ │ VER DETALLES             │ │ [Orange btn]
│ └──────────────────────────┘ │
└──────────────────────────────┘
5.4 VIDEO PLAYER PAGE (2 COLUMN)
text
┌────────────────────────────────────────────┐
│ [Dark Navy Background]                     │
│                                            │
│  ┌──────────────────────┐  ┌────────────┐ │
│  │                      │  │ Contenido  │ │
│  │  [Vimeo Player]      │  │ de Serie   │ │
│  │  [Coral play button] │  │ [Sidebar]  │ │
│  │                      │  │            │ │
│  │  White border        │  │ □ Day 1    │ │
│  └──────────────────────┘  │ ☑ Day 2    │ │
│                            │ □ Day 3    │ │
│  Title + Metadata          │ □ Day 4    │ │
│  [White text on Navy]      │            │ │
│                            └────────────┘ │
└────────────────────────────────────────────┘
6. COMPARISON TABLE: WELLNESS PLATFORMS
Platform	Primary BG	Accent	Energy	Calmness	Typography
Calm	Navy	Coral	Medium	High	Clean sans-serif
Headspace	Navy	Coral	Medium	High	Modern sans-serif
Insight Timer	Charcoal	Purple	Low	Very High	Elegant serif
Peloton	Black	Pink/Neon	Very High	Low	Bold sans-serif
Apple Fitness+	Black	Gradient	High	Medium	San Francisco
Tu Academia	Navy #1A1F2E	Coral #FF6B6B	High	High	Clean sans-serif
7. DARK MODE CONSIDERATIONS
javascript
// components/ThemeProvider.tsx
const LIGHT_MODE = {
  bg: '#FFFFFF',
  text: '#1A1F2E',
  accent: '#FF6B6B'
};

const DARK_MODE = {
  bg: '#1A1F2E',
  text: '#FFFFFF',
  accent: '#FF6B6B' // mismo accent
};

// Para MVP: MANTENER DARK MODE COMO DEFAULT
// (Wellness apps típicamente prefieren dark mode para reducir eye strain)
8. RESPONSIVE COLOR ADJUSTMENTS
css
/* Desktop: Full saturation */
.btn-primary { background: #FF6B6B; }

/* Mobile: Slightly darker for better contrast in sunlight */
@media (max-width: 768px) {
  .btn-primary { background: #E85555; }
}

/* High contrast mode (accessibility) */
@media (prefers-contrast: more) {
  .btn-primary { background: #FF0000; }
  .text-primary { color: #000000; }
}
9. DRIBBLE REFERENCES FOR COLOR INSPIRATION
Top Wellness Design Trends on Dribble (2024-2026):
"Yoga App UI Kit" - Navy + Coral + Sage (matches our recommendation)

"Meditation Dashboard" - Dark charcoal + Lavender + Turquoise

"Fitness Platform" - Black +