# Design Guidelines: Post-Disaster Recovery & Support Platform

## Design Approach

**Selected Approach:** Emergency Services Hybrid System  
Drawing inspiration from Google Maps emergency features, FEMA mobile apps, and alert systems like Citizen App. This platform requires immediate clarity, high accessibility, and offline-first architecture with visual hierarchy optimized for stress situations.

**Core Principles:**
1. Clarity Under Pressure: All critical information visible at a glance
2. Offline-First Architecture: Every component must function without connectivity
3. Emergency Hierarchy: Severity-based visual prioritization
4. Touch-Optimized: Large, unambiguous interaction targets
5. Rapid Information Access: Minimize steps to critical actions

---

## Typography

**Font Stack:** Inter via Google Fonts (excellent legibility, optimized for screens)

**Hierarchy:**
- H1 (Emergency Headers): 36px/bold - Map titles, main disaster names
- H2 (Section Headers): 28px/semibold - Form titles, list categories
- H3 (Card Titles): 20px/semibold - Disaster names in cards
- Body Large: 18px/medium - Critical information, status indicators
- Body Regular: 16px/regular - Descriptions, form labels
- Body Small: 14px/regular - Timestamps, metadata
- Emergency Labels: 14px/uppercase/bold - Status badges, severity indicators

---

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16, 20
- Tight spacing: 2, 4 for component internals
- Standard spacing: 6, 8 for between elements
- Section spacing: 12, 16, 20 for major sections

**Grid System:**
- Mobile: Single column with full-width cards
- Desktop: Two-column split (map 60% / list 40%) or three-column grid for disaster cards
- Emergency action buttons: Always full-width on mobile, max 2 columns on desktop

**Container Strategy:**
- Map container: Full viewport height minus header (h-screen minus navigation)
- Content sections: max-w-7xl with px-4 md:px-8
- Forms and cards: max-w-2xl centered

---

## Component Library

### Navigation & Header
**Emergency Action Bar:**
- Sticky top navigation with three primary CTAs
- "Request Help" (prominent, left) / "Offer Help" (center) / "View Map" (right)
- Height: 16 units on mobile, 20 on desktop
- Status indicator showing online/offline mode with icon
- Current location display with geolocation icon

### Map Interface
**Interactive Disaster Map:**
- Full-height map container (primary view)
- Custom marker clusters with numerical indicators
- Zoom controls: Large circular buttons (12 units diameter) in bottom-right
- Current location button: Floating action button (14 units diameter)
- Map legend overlay: Severity levels with visual coding
- Info cards: Pop-up on marker click with disaster details (p-6, rounded-lg, shadow-xl)

### Disaster Cards (List View)
**Card Structure:**
- Full-width on mobile, grid-cols-2 lg:grid-cols-3 on desktop
- Padding: p-6
- Severity badge: Top-right corner, absolute positioned
- Distance indicator: Top-left, includes walking/driving time estimates
- Content hierarchy:
  - Disaster type icon (8 units)
  - Title (H3)
  - Location (body regular)
  - Timestamp (small text)
  - Affected count / Severity status
  - Quick action button at bottom

### Forms (Request/Offer Help)
**Form Layout:**
- Two-column on desktop (md:grid-cols-2), single on mobile
- Field spacing: space-y-6
- Input heights: h-12 for text inputs, h-32 for textareas
- Labels: mb-2, font-medium
- Required indicators: Asterisk in label
- Emergency contact fields: Highlighted with border treatment

**Critical Fields:**
- Disaster type: Large icon selector grid (grid-cols-3 md:grid-cols-4)
- Location: Autocomplete with "Use Current Location" button (h-12)
- Urgency slider: Full-width with visual indicators at each level
- Description: Large textarea (h-40)
- Contact method: Radio buttons with large touch targets (h-16 per option)

### Status Indicators & Badges
**Severity System:**
- Critical: Pulsing animation, urgent styling
- High: Solid bold treatment
- Moderate: Standard weight
- Low: Subtle styling

**Badge Specifications:**
- Height: h-8
- Padding: px-4
- Border radius: rounded-full
- Font: uppercase, text-xs, font-bold
- Icons: 4 units, inline with text

### Action Buttons
**Primary Emergency Actions:**
- Height: h-14 on mobile, h-12 on desktop
- Padding: px-8
- Font: text-lg font-semibold
- Border radius: rounded-lg
- Shadow: shadow-lg for prominence
- Full width on mobile, auto-width on desktop

**Secondary Actions:**
- Height: h-12
- Padding: px-6
- Border: 2px solid
- Transparent background

### Data Displays
**Help Request/Offer List:**
- Stack layout with dividers
- Each item: py-6, border-b
- Left: Icon + severity badge (w-16 flex-shrink-0)
- Center: Title, description, metadata (flex-1)
- Right: Distance + action button (w-24 flex-shrink-0)

**Statistics Dashboard:**
- Grid-cols-2 md:grid-cols-4
- Each stat card: p-6, text-center
- Large number: text-4xl font-bold
- Label: text-sm uppercase
- Icon above number (8 units)

### Offline Indicators
**Offline Mode Banner:**
- Fixed top, below main nav
- Height: h-10
- Full-width with icon + text
- Dismissible with X button
- Sync status: Shows last sync time

**Cached Content Indicator:**
- Small badge on cards showing cache age
- "Offline Available" checkmark on cached items

---

## Images

**Map Tiles:** Use Mapbox or OpenStreetMap with offline tile caching
**Disaster Icons:** Use Material Symbols for disaster types (earthquake, flood, fire, hurricane, etc.)
**User Avatars:** Circular placeholders (w-10 h-10) for help offers, initials if no image
**Empty States:** Simple illustrations for "No disasters nearby" or "No help requests"

**No large hero image** - This is a utility-focused emergency application where immediate functionality takes priority over marketing imagery.

---

## Animations

**Minimal Animation Strategy:**
- Map marker entry: Fade-in only (duration-200)
- Severity pulse: Subtle pulse on critical items only (animate-pulse, slow)
- Form validation: Shake animation for errors (translate-x briefly)
- Loading states: Simple spinner (animate-spin)
- No scroll-triggered animations
- No decorative transitions

---

## Accessibility & Emergency Optimization

**High-Contrast Requirements:**
- Minimum 4.5:1 contrast for all text
- 7:1 for critical emergency information
- Focus indicators: 4px solid outline with offset
- Touch targets: Minimum 44x44px (h-11 w-11)

**Screen Reader Optimization:**
- ARIA labels on all map markers
- Live regions for disaster updates
- Alert announcements for critical severity changes

**Offline Messaging:**
- Clear visual distinction between cached and live data
- Timestamp on all cached information
- Sync button prominence when connection available

---

## Special Considerations

**Progressive Web App Elements:**
- Install prompt design: Bottom sheet with app icon, title, benefits
- Offline fallback page: Clean design with sync status and cached data access
- Update notification: Non-intrusive banner with "Update Available" action

**Emergency Contact Integration:**
- Quick dial emergency services (911, local) with large buttons (h-16)
- Share location button with multiple service options
- Emergency broadcast opt-in toggle with clear explanation