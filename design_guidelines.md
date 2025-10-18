# Topophilia Design Guidelines

## Design Approach
**Hybrid System**: Material Design foundation with mood-based customization inspired by wellness apps (Calm, Headspace) and location discovery platforms (Airbnb). This balances functional map interface requirements with emotional, vibe-driven aesthetics.

**Core Principle**: Create an emotionally intelligent interface where visual design adapts to user mood while maintaining clarity for location discovery and data visualization.

---

## Color Palette

### Primary Colors (Dark Mode)
- **Background**: 220 15% 12% (deep slate)
- **Surface**: 220 13% 18% (elevated slate)
- **Primary Brand**: 200 100% 45% (vibrant teal - represents discovery and exploration)
- **Text Primary**: 0 0% 95%
- **Text Secondary**: 220 10% 70%

### Light Mode
- **Background**: 0 0% 98%
- **Surface**: 0 0% 100%
- **Primary Brand**: 200 85% 40%
- **Text Primary**: 220 15% 15%
- **Text Secondary**: 220 10% 45%

### Noise Level Indicators
- **Low/Quiet**: 150 60% 50% (calming green)
- **Medium**: 45 90% 55% (warm amber)
- **High**: 0 70% 55% (alert red)

### Vibe Category Colors (Subtle tints for tags)
- **Quiet**: 200 40% 50%
- **Romantic**: 340 50% 55%
- **Playful**: 280 45% 55%
- **Foodie**: 30 60% 50%
- **Hidden Gems**: 160 45% 50%

---

## Typography
- **Primary Font**: Inter (Google Fonts) - clean, modern, excellent readability
- **Display/Headings**: Poppins (Google Fonts) - friendly, approachable for mood-based UI

### Scale
- **Hero/Display**: text-4xl to text-5xl, font-bold
- **Section Headers**: text-2xl to text-3xl, font-semibold
- **Card Titles**: text-lg, font-semibold
- **Body Text**: text-base, font-normal
- **Captions/Meta**: text-sm, font-medium

---

## Layout System
**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 20 for consistent rhythm
- **Micro spacing**: p-2, gap-2 (small gaps, tight layouts)
- **Standard spacing**: p-4, gap-4, m-4 (default component padding)
- **Section spacing**: py-8, py-12 (vertical sections)
- **Large spacing**: p-16, p-20 (hero areas, major divisions)

**Grid System**:
- Map view: Full-width with fixed sidebar (w-80 to w-96) on desktop
- Mobile: Stack sidebar above map, collapsible filters
- Location cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3

---

## Component Library

### 1. Navigation
- **Top Bar**: Fixed, translucent background with backdrop blur, logo left, search center, user profile right
- **Height**: h-16
- **Shadow**: Subtle elevation on scroll

### 2. Mood Selector (Primary CTA)
- **Design**: Large, interactive cards with gradient backgrounds matching vibe categories
- **Layout**: Horizontal scroll on mobile, grid on desktop (grid-cols-2 md:grid-cols-3 lg:grid-cols-5)
- **Question prompt**: "How do you want to feel today?" - text-3xl, font-bold, centered
- **Card elements**: Icon (Heroicons), vibe name, subtle gradient overlay
- **States**: Hover lift effect, selected state with border glow

### 3. Map Interface
- **Map Container**: Full height minus navigation (h-[calc(100vh-4rem)])
- **Custom Markers**: Color-coded pins based on noise level with vibe icon overlay
- **Cluster Markers**: Grouped locations show count badge
- **Active State**: Selected location pulses gently

### 4. Location Cards
- **Card Design**: Rounded corners (rounded-xl), shadow-lg, surface color background
- **Header**: Location image (aspect-video), noise level badge (absolute top-right)
- **Content**: 
  - Name (text-lg, font-semibold)
  - Vibe tags (flex-wrap gap-2, small rounded pills with category colors)
  - Rating stars + review count
  - Brief description (text-sm, text-secondary, line-clamp-2)
  - Distance indicator
- **Footer**: CTA button ("Get Directions" or "View Details")

### 5. Filter Sidebar/Panel
- **Desktop**: Fixed left sidebar, scrollable content
- **Mobile**: Bottom sheet that slides up, dismissible
- **Filter Groups**: 
  - Vibe categories (multi-select checkboxes with color indicators)
  - Noise level (range slider with visual zones)
  - Distance radius (range slider)
  - Purpose tags (expandable accordion)
- **Active filters**: Display as removable pills at top

### 6. Location Detail Modal/Page
- **Hero**: Large location image or image carousel
- **Info Grid**: 2-column layout (details left, map preview right)
- **Details Include**: Address, hours, noise graph (simulated throughout day), amenities, vibe scores
- **Reviews Section**: Star rating, written reviews with vibe tags users added
- **CTA Bar**: Sticky bottom with primary action buttons

### 7. Search Interface
- **Design**: Prominent search bar in navigation
- **Features**: Autocomplete suggestions, recent searches, popular vibes
- **Results**: Dropdown with quick preview cards

### 8. Buttons & Actions
- **Primary CTA**: Solid background (primary color), rounded-lg, px-6 py-3
- **Secondary**: Outline variant with subtle background
- **Icon Buttons**: Circular, p-3, hover background change
- **Floating Action Button**: Fixed bottom-right, large circular button for quick "Add Vibe" contribution

---

## Images
**Hero Section**: Yes - include large hero banner (h-[60vh]) showing vibrant city scene with diverse locations (café, park, rooftop). Overlay: "Find Your Perfect Place" headline with mood selector cards integrated below.

**Location Cards**: Each card requires a representative image (cafés, parks, restaurants, venues). Use aspect-video ratio.

**Mood Category Cards**: Abstract gradient backgrounds with subtle patterns, no photographic images needed.

**Empty States**: Illustrative graphics when no results found - friendly, encouraging tone.

---

## Animations
**Minimal and Purposeful**:
- Map marker entrance: Gentle drop animation when loading
- Card hover: Subtle lift (translate-y-1) and shadow increase
- Filter application: Smooth fade transition on results
- Modal/sheet entry: Slide up with backdrop fade
- NO scroll-triggered animations, NO complex parallax

---

## Accessibility
- Maintain WCAG AA contrast ratios across all color combinations
- Noise level indicators use both color AND icon/pattern
- All interactive elements minimum 44x44px touch target
- Keyboard navigation support for all filters and actions
- Screen reader labels for map markers and vibe tags
- Focus indicators clearly visible on all interactive elements