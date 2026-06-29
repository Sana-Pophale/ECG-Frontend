---
name: VitalTrace Design System
colors:
  surface: '#fcf8fb'
  surface-dim: '#dcd9dc'
  surface-bright: '#fcf8fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f5'
  surface-container: '#f0edef'
  surface-container-high: '#eae7ea'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#434654'
  inverse-surface: '#303032'
  inverse-on-surface: '#f3f0f2'
  outline: '#737685'
  outline-variant: '#c3c6d6'
  surface-tint: '#0c56d0'
  primary: '#003d9b'
  on-primary: '#ffffff'
  primary-container: '#0052cc'
  on-primary-container: '#c4d2ff'
  inverse-primary: '#b2c5ff'
  secondary: '#006c47'
  on-secondary: '#ffffff'
  secondary-container: '#82f9be'
  on-secondary-container: '#00734c'
  tertiary: '#7b2600'
  on-tertiary: '#ffffff'
  tertiary-container: '#a33500'
  on-tertiary-container: '#ffc6b2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b2c5ff'
  on-primary-fixed: '#001848'
  on-primary-fixed-variant: '#0040a2'
  secondary-fixed: '#82f9be'
  secondary-fixed-dim: '#65dca4'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005235'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59b'
  on-tertiary-fixed: '#380d00'
  on-tertiary-fixed-variant: '#812800'
  background: '#fcf8fb'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
  alert-red: '#FF5630'
  surface-bg: '#F5F5F7'
  glass-stroke: rgba(255, 255, 255, 0.4)
  ecg-grid: '#EBECF0'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  data-viz-lg:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '500'
    lineHeight: 40px
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  mono-data:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style

This design system is engineered for high-stakes medical monitoring, blending the clinical rigor of healthcare with the technical sophistication of Edge AI. The brand personality is **authoritative, precise, and reassuring**. It aims to evoke a sense of "calm intelligence"—where complex cardiac data is distilled into actionable, life-saving insights without overwhelming the user.

The aesthetic follows a **Corporate / Modern** framework infused with **Glassmorphism**. This combination uses a clean, high-density layout characteristic of professional medical software, while employing translucent layers and subtle blurs to create visual hierarchy and a "futuristic" IoMT feel. The interface should feel like a premium medical instrument: precise, responsive, and unfailingly reliable.

## Colors

The palette is anchored by **Medical Blue**, a color synonymous with trust and stability in clinical environments. **Vitality Green** serves as the primary success indicator for normal sinus rhythms and healthy metrics. **Alert Red** is reserved strictly for anomalies and critical cardiac events to prevent "alarm fatigue."

- **Primary (#0052CC):** Used for primary actions, active navigation states, and branding.
- **Secondary (#36B37E):** Used for "Normal" status indicators and positive health trends.
- **Alert (#FF5630):** High-visibility color for tachycardia, arrhythmia, or hardware disconnection alerts.
- **Background (#F5F5F7):** A clinical off-white that reduces eye strain during long monitoring sessions compared to pure white.

## Typography

**Inter** is utilized across all levels to ensure maximum legibility of alphanumeric medical data. The system prioritizes a "Data-First" hierarchy. 

- **Data Visualization:** For heart rate (BPM) and SpO2 percentages, use `data-viz-lg` with a medium weight to emphasize metrics over labels.
- **Clarity:** Use `label-caps` for section headers and table headers to provide clear structural anchors.
- **Numbers:** Ensure tabular lining is enabled for numerical data to prevent shifting when values (like heart rate) update in real-time.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop dashboards to ensure that critical monitoring panels remain in predictable locations. On mobile, it transitions to a **Fluid** 4-column layout.

- **Desktop:** 12-column grid, 24px gutters, and 40px margins.
- **Tablet:** 8-column grid, 16px gutters, and 24px margins.
- **Mobile:** 4-column grid, 16px gutters, and 16px margins.
- **Rhythm:** All margins and paddings must be multiples of the 4px base unit to maintain clinical precision in the interface.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** combined with **Glassmorphism**. 

1. **Floor:** The background (`#F5F5F7`) acts as the canvas.
2. **Cards (Glass):** Primary containers use a white semi-transparent background (90% opacity) with a `20px` backdrop blur. This separates the "instrument" from the background.
3. **Overlays/Modals:** Use a `32px` blur with a subtle ambient shadow (15% opacity, Medical Blue tint) to indicate temporary diagnostic tools or settings.
4. **Interactive Elements:** Use a subtle 1px inner stroke (`glass-stroke`) to give buttons and inputs a physical, tactile definition without relying on heavy shadows.

## Shapes

The shape language is **Rounded**, signaling approachability and modern technology. Standard containers use a 0.5rem (8px) radius, while high-level "vitality" cards use 1rem (16px) to appear softer and more integrated into a wellness-tech aesthetic. 

- **Buttons & Inputs:** 8px radius.
- **Feature Cards:** 16px radius.
- **Charts:** Graphs and wave visualizers should use rounded line-joins to feel organic and fluid, mirroring the human pulse.

## Components

### Buttons & Inputs
- **Primary Action:** Solid `#0052CC` with white text. 8px roundedness.
- **Secondary Action:** Ghost style with `#0052CC` 1px border.
- **Inputs:** Clean white fill with `#EBECF0` border. On focus, the border transitions to Primary Blue with a soft 2px outer glow.

### Cards & Data Viz
- **Monitoring Cards:** Utilize the glassmorphic style with a mandatory title label in `label-caps`. 
- **ECG Waveforms:** Rendered in Primary Blue on a light-grey grid background. The stroke weight should be 2px for clarity.
- **Status Chips:** Use secondary green or alert red backgrounds at 10% opacity with 100% opacity text for clear, high-contrast status reporting.

### Navigation
- **Sidebar:** Minimalist dark-themed (`#1D1D1F`) sidebar on desktop to provide high contrast against the light content area, keeping navigation distinct from data.
- **Bottom Bar (Mobile):** High-blur glassmorphic background with 24px icons.

### Additional Components
- **Trend Indicators:** Small arrow icons (up/down/stable) paired with percentage change text to indicate health progression.
- **Real-time Pulse Dot:** A small green dot that pulses (scale animation) in sync with the detected heart rate to provide immediate visual feedback of active monitoring.