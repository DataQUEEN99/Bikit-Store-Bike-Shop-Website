# Bikit Store - Design Guidelines

## Design Approach
**Reference-Based Approach**: Drawing inspiration from modern e-commerce platforms like Trek Bikes and Specialized, combined with the clean card-based interfaces of Shopify storefronts. The design prioritizes product showcase with a cycling-focused aesthetic that balances adventure with accessibility.

## Core Design Elements

### Typography
- **Headings**: Bold, impactful sans-serif (e.g., 'Poppins', 'Inter') - H1: 3rem, H2: 2.5rem, H3: 1.5rem
- **Body Text**: Clean, readable sans-serif at 1rem (16px) with 1.6 line-height
- **Product Names**: Semi-bold at 1.25rem for clear hierarchy
- **Navigation**: Medium weight at 1rem with letter-spacing for premium feel

### Layout System
**Spacing**: Use Tailwind units of 4, 6, 8, and 12 (p-4, m-6, gap-8, py-12) for consistent rhythm throughout
- Header: py-4 with max-w-7xl container
- Sections: py-12 to py-16 vertical padding
- Product cards: p-6 internal padding, gap-8 between cards

### Component Specifications

**Header**
- Fixed/sticky navigation for easy access
- Logo/brand name (left), navigation links (right, horizontal on desktop, hamburger on mobile)
- Height: h-16 to h-20, with subtle bottom border or shadow for depth

**Hero Section (Home)**
- Full-width background image showcasing cyclist in action or bike on scenic trail
- Overlay with semi-transparent dark gradient for text readability
- Centered content with max-w-4xl
- Headline + subheadline + optional CTA button with backdrop-blur background
- Height: 70vh to create impact without excessive scrolling

**Products Section**
- Grid layout: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Product cards with:
  - Aspect ratio image container (16:9 or 4:3) at top
  - Card elevation: shadow-lg with rounded-xl corners
  - Padding: p-6
  - Image → Product name → Description (2-3 lines) → Buy Now button
  - Hover state: translate-y-1 with shadow-xl enhancement
- Container: max-w-7xl with gap-8 between cards

**Contact Section**
- Two-column layout on desktop (lg:grid-cols-2), stacked on mobile
- Left: Contact information with icons (email, phone)
- Right: Optional map placeholder or brand imagery
- Background: subtle light background to differentiate from white sections
- Padding: py-16 for breathing room

**Footer**
- Full-width with defined background (user specified #0077b6)
- Centered content: max-w-7xl
- Copyright text centered, py-6
- Optional: Social media icons, quick links

### Interactive Elements

**Buttons**
- Primary (Buy Now): Rounded-lg, px-6 py-3, font-medium
- Hover: Slight scale (scale-105) and deeper background shade
- Active state: scale-95 for tactile feedback
- If on images: backdrop-blur-sm background

**Cards**
- Border-radius: rounded-xl (12px)
- Shadow: shadow-md default, shadow-xl on hover
- Transition: all 300ms ease-in-out
- Background: white with subtle hover lift effect

## Images

**Hero Image**: 
- Large, inspiring cycling scene - cyclist on mountain trail, urban bike commuter, or professional road cyclist
- High-quality, wide landscape orientation
- Position: Cover the hero section background with center positioning
- Treatment: Dark overlay gradient (top-to-bottom or full) for text contrast

**Product Images**:
- Clean product shots of bikes on white/neutral backgrounds
- Consistent aspect ratio across all three products
- High resolution for crisp display
- Show bikes from side profile for best recognition

## Responsive Behavior
- Mobile (<768px): Single column, full-width cards, stacked navigation
- Tablet (768px-1024px): Two-column product grid
- Desktop (>1024px): Three-column product grid, horizontal navigation
- Max container width: max-w-7xl (1280px) with px-4 or px-6 horizontal padding

## Key Principles
- **Clarity First**: Clean layouts with obvious product information hierarchy
- **Visual Breathing**: Generous whitespace between sections and components
- **Action-Oriented**: Clear, prominent call-to-action buttons on products
- **Trust Signals**: Professional product imagery and polished card presentations
- **Performance**: Optimize images, use lazy loading for product images