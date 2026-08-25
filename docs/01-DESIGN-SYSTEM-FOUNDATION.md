# PayBridge Design System Foundation

## Core Philosophy

PayBridge is built on **radical accessibility + unwavering trust**. Every design decision prioritizes:

- **Clarity**: No visual ambiguity. Every element has one clear purpose.
- **Reliability**: Proven, familiar patterns that feel like "financial institution confident."
- **Inclusivity**: Works flawlessly for street vendors on cracked Android phones AND enterprise merchants on 4K displays.
- **Speed**: 3-second payment flows. Zero cognitive friction.

---

## Design Pillars

### 1. Visual Hierarchy Through Contrast
- High contrast between interactive and background elements
- Bold, oversized typography for critical values (amounts, totals)
- Strategic use of whitespace to eliminate visual clutter
- No decorative elements; every pixel serves function

### 2. Instant Scannability
- Information organized in scannable chunks
- Status indicators use color + icon + text (never color alone)
- Right-aligned numerical values for rapid comparison
- Transaction lists designed for 1-second comprehension

### 3. Tactile & Haptic Feedback
- Minimum 56px touch targets (WCAG AAA for mobile)
- Distinct haptic patterns for:
  - Successful payment (3x short vibration)
  - Pending state (1x long vibration)
  - Error state (2x medium vibration)
- Visual feedback appears instantly (< 100ms) on interaction

### 4. Voice-First for Low-Literacy Users
- Every critical action has optional audio narration
- Voice prompts confirm amounts before payment submission
- Simplified Mode includes audio cues for QR code readiness

---

## Accessibility Standards

✅ **WCAG 2.1 Level AAA Compliance**
- Minimum 7:1 contrast ratio on all text
- 4.5:1 contrast for secondary UI elements
- No reliance on color alone for information (icon + text always paired)

✅ **Mobile-First Responsiveness**
- Base design targets 375px width (iPhone SE)
- Desktop scales up to 1920px+ without layout breakage
- Touch-friendly on all devices (no hover-dependent interactions on mobile)

✅ **Keyboard Navigation**
- Full keyboard support for desktop interfaces
- Logical tab order following visual reading flow
- Clear focus indicators (2px blue border, minimum)

✅ **Screen Reader Compatibility**
- Semantic HTML structure
- ARIA labels for dynamic content
- Transaction amounts announced as: "₹1,250 received from Priya Cafe"

---

## Device Adaptation Strategy

| Device Class | Considerations | Breakdown |
|---|---|---|
| **Feature Phone (2G/3G)** | Minimal JS, high-contrast, 56px+ buttons, no animations | Simplified Mode |
| **Low-End Android (4.x-5.x)** | 4" screen, 720p, slow processor | Standard Layout, optimized assets |
| **Mid-Range Mobile (iOS/Android)** | 5-6", normal power, fast internet | Full Experience |
| **Desktop (1920x1080+)** | Multi-column layouts, advanced analytics, print-ready | Enterprise Dashboard |

---

## Color Psychology in Finance

PayBridge's palette references **global fintech trust codes**:

- **Navy (#0A2540)**: Institutional authority, banking heritage, security
- **Action Blue (#0070BA)**: Clickability, CTAs, PayPal-familiar confidence
- **Success Green (#107C41)**: Money received, deposits, positive transactions
- **Caution Orange (#FF8C42)**: Pending state, awaiting confirmation
- **Error Red (#D9534F)**: Failed payments, security alerts (used sparingly)
- **Neutral Background (#F5F7FA)**: Clean slate, reduces eye strain, printable

---

## Typography Hierarchy

### Font Stack (Failsafe Order)
1. **Inter** (Google Fonts, system install optimal)
2. **Segoe UI** (Windows native)
3. **San Francisco** (Apple native)
4. **-apple-system** (iOS)
5. **sans-serif** (Fallback)

### Size & Weight Scale

```
Display (Hero Numbers)
  → 72px / 80px (desktop/mobile) | Weight: 700 Bold
  → Used for: Account balance, transaction amount
  
Heading 1 (Page Titles)
  → 32px / 28px | Weight: 600 Semibold
  → Used for: "Dashboard", "Send Money", "Merchant Settings"
  
Heading 2 (Section Titles)
  → 24px / 20px | Weight: 600 Semibold
  → Used for: "Recent Transactions", "Quick Actions"
  
Heading 3 (Card/Item Titles)
  → 18px / 16px | Weight: 600 Semibold
  → Used for: Merchant name, transaction description
  
Body Large (Primary Text)
  → 16px / 14px | Weight: 400 Regular
  → Used for: Descriptions, transaction details
  
Body Small (Secondary Text)
  → 14px / 12px | Weight: 400 Regular
  → Used for: Timestamps, fees, hints
  
Caption (Tertiary Text)
  → 12px / 11px | Weight: 500 Medium
  → Used for: Labels, status tags, micro-interactions
  
Mono (Amounts & Codes)
  → 16px / 14px | Weight: 600 Semibold | Font-Family: 'Courier New', monospace
  → Used for: Invoice numbers, QR codes, reference IDs
```

### Readability Rules
- Line height: 1.5 for body text (16px → 24px leading)
- Letter spacing: -0.02em for headings (tighter, more confident)
- Letter spacing: 0 for body (neutral, readable)
- Max line length: 65 characters for desktop (optimal reading speed)
- Mobile text never goes below 14px (finger-to-eye distance on mobile)

---

## Spacing & Grid System

### Base Unit: 8px Grid

All spacing derives from multiples of 8px for harmony:

```
8px   = xs   (icon padding, micro-spacing)
16px  = sm   (button padding horizontal)
24px  = md   (card padding, section spacing)
32px  = lg   (page sections)
48px  = xl   (hero spacing)
64px  = 2xl  (major sections)
```

### Grid Breakpoints

```
Mobile:    320px - 639px   (1-column, full-bleed)
Tablet:    640px - 1023px  (2-column)
Desktop:   1024px+         (3+ column, sidebar layouts)
```

---

## Component Touch Targets

**Minimum Requirements (WCAG AAA):**
- Buttons: 56px × 56px (mobile), 48px × 48px (desktop)
- Links: 44px × 44px minimum (with padding)
- Icon buttons: 56px × 56px (includes padding)
- Checkboxes/Radio: 48px × 48px touch zone
- Form fields: 56px height (mobile), 44px height (desktop)

**Spacing Between Targets:**
- Minimum 8px gap between interactive elements (prevents fat-finger errors)
- 16px gap preferred for important buttons

---

## Micro-Interactions & Animation

### Motion Principles
- **Easing**: ease-out (deceleration) for entrances, ease-in for exits
- **Duration**: 150-300ms for micro-interactions, 300-500ms for page transitions
- **Purpose**: Every animation communicates state change or directs attention

### Standard Animation Curves

```css
/* Quick feedback (button press, toggle) */
transition: all 150ms cubic-bezier(0.4, 0, 0.2, 1);

/* Natural deceleration (modal entrance, list expansion) */
transition: all 300ms cubic-bezier(0.0, 0, 0.2, 1);

/* Bounce (celebratory, success state) */
transition: transform 400ms cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

### Accessibility & Motion
- Respect `prefers-reduced-motion` media query
- Fallback: Instant state change, no animation
- Never hide/show content via animation alone (always use fade + scale)

---

## Dark Mode & High-Contrast Variants

### Light Mode (Default)
- Background: #F5F7FA
- Text: #1A1F36 (navy-black)
- Borders: #D9E1ED (light gray)
- Contrast: 8.5:1 on all text

### Dark Mode (AMOLED-Optimized)
- Background: #0F1419 (true black for OLED burn-in prevention)
- Text: #F0F4F8 (off-white)
- Borders: #2D3748 (dark gray)
- Accent brightness: +15% (more vibrant on dark)
- Contrast: 9.2:1 on all text

### High-Contrast Mode (Accessibility)
- Background: Pure white #FFFFFF
- Text: Pure black #000000
- Accent: Deep navy #000080 or action blue #0070BA
- Borders: 2px solid (vs. 1px in standard mode)
- Remove gradients; use solid fills
- Contrast: 21:1 (maximum)

---

## Error & Success States

### Success State (Green #107C41)
- Visual: Checkmark icon, green left border on card
- Text: "Payment received from [Name]" (active verb, past tense)
- Haptic: 3x short vibration (0.1s each, 0.1s gap)
- Animation: Scale-up bounce on checkmark (400ms)
- Audio: Optional: Gentle chime sound (2kHz, 200ms)

### Pending State (Orange #FF8C42)
- Visual: Hourglass icon, orange left border, grayed-out amount
- Text: "Awaiting payment from [Name]" or "Processing..."
- Haptic: 1x long vibration (0.5s)
- Animation: Rotating hourglass (1 rotation per 2s, infinite)
- Audio: Optional: Soft "waiting" tone (periodic)

### Error State (Red #D9534F)
- Visual: X icon, red left border, shake animation
- Text: "Payment failed. [Specific reason]" (always provide reason)
- Haptic: 2x medium vibration (0.2s each, 0.1s gap)
- Animation: Horizontal shake (±4px, 3 cycles, 200ms total)
- Audio: Optional: Error buzz (300Hz-500Hz sweep, 200ms)

---

## Print-Ready Specifications

PayBridge interfaces must support **in-person printing** (desk stands, flyers):

- All text: 12pt minimum (300dpi)
- QR codes: 2" × 2" minimum (optimal smartphone scan distance: 6-12")
- Color: Always include text backup ("SCAN TO PAY" text beneath QR)
- Contrast: Ensure 7:1 ratio in print (may differ from screen due to paper type)
- Paper: Glossy A4 recommended (better phone camera focus)
- Border: 0.5" white margin around QR code (ISO/IEC 18004:2015)

---

## Performance Targets

- **First Contentful Paint (FCP)**: < 1.5s on 4G
- **Largest Contentful Paint (LCP)**: < 2.5s
- **Cumulative Layout Shift (CLS)**: < 0.1
- **Time to Interactive (TTI)**: < 3.5s
- **Bundle Size**: < 150KB (gzipped) for critical path

These targets ensure the app feels **instant** even on mid-range devices and slow networks.

---

## Next Steps

See these companion documents:
1. `02-COLOR-PALETTE-SYSTEM.md` — Detailed color tokens and usage
2. `03-COMPONENT-LIBRARY.md` — Reusable UI components
3. `04-SCREEN-LAYOUTS.md` — Complete screen designs
4. `05-ACCESSIBILITY-AUDIT.md` — WCAG compliance checklist
5. `06-SIMPLIFIED-MODE.md` — Feature phone adaptations
