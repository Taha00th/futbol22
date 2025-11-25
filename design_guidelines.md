# Futbol Kart Koleksiyonu Oyunu - Design Guidelines

## Design Approach
**Reference-Based:** Drawing inspiration from FIFA Ultimate Team, Sorare, and modern card game UIs (Hearthstone, Marvel Snap) for their proven engagement patterns and visual hierarchies.

## Core Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, and 12 consistently throughout
- Component padding: p-4 to p-8
- Section spacing: py-12 to py-20
- Card gaps: gap-4 to gap-6

**Container Strategy:**
- Main viewport: max-w-7xl mx-auto px-4
- Card grids: max-w-6xl mx-auto
- Modals/overlays: max-w-2xl for pack opening, max-w-4xl for squad builder

## Typography Hierarchy

**Font Families (Google Fonts):**
- Primary: "Inter" (UI elements, stats, navigation)
- Display: "Bebas Neue" (headers, card names, dramatic announcements)

**Type Scale:**
- Hero text: text-6xl to text-8xl font-bold (Bebas Neue)
- Section headers: text-3xl to text-4xl font-bold
- Card names: text-xl font-semibold
- Stats/numbers: text-lg font-medium (tabular-nums)
- Body text: text-base
- Labels/meta: text-sm font-medium uppercase tracking-wide

## Component Library

### Navigation Bar
- Sticky top navigation (sticky top-0 z-50)
- Logo (left), balance display (center-right), profile avatar (right)
- Balance shown as "$X,XXX" with dollar icon from Heroicons
- Height: h-16

### Dashboard Grid (Landing After Login)
Three-column layout on desktop (grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6):
1. **Pack Store** - Card showing all 4 pack types in vertical stack
2. **My Squad** - Preview of current formation with quick edit button
3. **Collection** - Scrollable preview of recent cards
4. **Market** - Featured cards for sale
5. **Stats Dashboard** - Total cards, balance, collection completion %
6. **Quick Actions** - Open pack, build squad, browse market buttons

### Card Design System

**Card Dimensions:** Aspect ratio 2:3 (football card standard)
- Desktop: w-48 h-72
- Mobile: w-36 h-54

**Card Structure (Front):**
```
┌─────────────────┐
│  RARITY BADGE   │ ← Top-right corner
│                 │
│   [PORTRAIT]    │ ← Player silhouette/avatar
│                 │
│  PLAYER NAME    │ ← Bebas Neue, text-2xl
│    POSITION     │ ← Small badge
├─────────────────┤
│ STATS GRID 2x3  │
│ PAC  SHO  PAS   │
│ DRI  DEF  PHY   │
│  ##   ##   ##   │ ← Large numbers
└─────────────────┘
```

**Rarity Indicators:**
- Border thickness varies by rarity (border-2 to border-4)
- Rarity badge: Absolute positioned top-right with icon
- Glow effect: Shadow variants (shadow-lg to shadow-2xl)

### Pack Opening Experience

**Pack Selection Screen:**
Grid layout showing 4 pack types (grid-cols-2 lg:grid-cols-4 gap-4):
- Pack 3D representation (illustrated pack box)
- Pack name (Bebas Neue, text-2xl)
- Price in large numbers ($100, $250, $500, $1000)
- Odds display (e.g., "5% Legendary")
- "AÇIK" (Open) button

**Opening Animation Screen:**
- Full-screen modal (fixed inset-0 z-50)
- Centered pack graphic that "opens"
- Cards flip in sequence revealing fronts
- Each card slides up from center with stagger (delay-100, delay-200, etc.)
- Skip button (top-right)

### Squad Builder Interface

**Formation Canvas:**
- Football pitch background graphic (simplified, 16:9 aspect)
- Player slots positioned in formation (absolute positioning)
- Empty slots: Dashed border circles with "+" icon
- Filled slots: Mini card preview (w-24 h-36)
- Drag-and-drop zones with hover states

**Formation Selector:**
Horizontal pill buttons (flex gap-2):
- "4-3-3", "4-4-2", "3-5-2", "4-2-3-1"
- Active formation highlighted

**Sidebar Collection:**
- Scrollable vertical list (h-screen overflow-y-auto)
- Filter by position (GK, DEF, MID, ATT)
- Search bar at top
- Small card previews in grid (grid-cols-2 gap-3)

### Market/Pazar Interface

**Listing Grid:**
- 3-4 columns on desktop (grid-cols-2 md:grid-cols-3 lg:grid-cols-4)
- Each listing shows: Card preview, player name, asking price, "SATIN AL" button
- Sort controls: Dropdown for price/rarity/position
- Filter sidebar on left (desktop) or accordion (mobile)

**Sell Modal:**
- Card preview (left side)
- Price input with suggested range
- Listing fee calculation (10% of sale price)
- "PAZARA KOY" (List) button

### Profile/Stats Dashboard

**Header Card:**
- Large avatar/username (left)
- Key stats in 3-column grid (Total Cards, Total Value, Win Rate)
- Badge collection preview

**Collection Progress:**
- Progress bars for each rarity tier showing completion %
- Most valuable card showcase
- Recent acquisitions (horizontal scroll)

## Images

**Hero Section (Login Page):**
- Full-width hero image: Football stadium atmosphere, crowd, dramatic lighting
- Overlay gradient for text readability
- Centered login form with blurred background

**Pack Graphics:**
- 4 illustrated pack boxes (Bronze, Silver, Gold, Diamond themed)
- 3D-style renders with metallic/premium finishes

**Player Portraits:**
- Silhouette avatars in football poses
- Consistent style across all 100+ cards
- Upper body shots in action poses

**Background Elements:**
- Pitch texture (subtle, low opacity) for squad builder
- Geometric patterns for card backs
- Trophy/badge icons for achievements

## Animations (Minimal & Strategic)

**Card Interactions:**
- Hover: Subtle lift (translate-y-1) and shadow increase
- Click: Quick scale down then up (scale-95 to scale-100)

**Pack Opening:**
- Pack "unwrap" rotation animation
- Card reveal flip (rotateY 180deg)
- Staggered entrance for multiple cards

**Navigation:**
- Smooth page transitions (fade-in/fade-out)

**No Animations For:**
- Background elements
- Stat counters
- Form inputs

## Responsive Breakpoints

- Mobile (<768px): Single column, stack all elements
- Tablet (768-1024px): Two columns for grids
- Desktop (>1024px): Full 3-4 column layouts

**Mobile Optimizations:**
- Bottom navigation bar for main actions
- Full-screen modals for pack opening
- Collapsible filters

## Accessibility

- All interactive elements: min-h-11 for touch targets
- Form inputs: Clear labels, placeholder text in Turkish
- Card stats: High contrast text on stat backgrounds
- Focus states: Visible outline for keyboard navigation