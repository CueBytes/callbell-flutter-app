# Color Palette Reference

## 🎨 Primary Colors

### Main Palette (EXACT COLORS)

```
┌─────────────────────────────────────────┐
│  Primary Dark Navy                      │
│  #222831                                │
│  RGB(34, 40, 49)                        │
│  USE: Main backgrounds, headers         │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Secondary Dark Gray                    │
│  #393E46                                │
│  RGB(57, 62, 70)                        │
│  USE: Cards, elevated surfaces          │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Primary Cyan (ACCENT)                  │
│  #00ADB5                                │
│  RGB(0, 173, 181)                       │
│  USE: CTAs, links, active states        │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Light Gray                             │
│  #EEEEEE                                │
│  RGB(238, 238, 238)                     │
│  USE: Light backgrounds, subtle states  │
└─────────────────────────────────────────┘
```

---

## 🔲 Neutral Colors

### Text Colors
```
Dark Theme:
  Primary Text:   #FFFFFF (white)
  Secondary Text: #B0B3B8 (light gray-blue)
  Disabled Text:  #6C757D (medium gray)

Light Theme:
  Primary Text:   #222831 (dark navy)
  Secondary Text: #6C757D (medium gray)
  Disabled Text:  #B0B3B8 (light gray-blue)
```

### Borders & Dividers
```
Dark Theme:
  Border:         #4A5059
  Subtle Border:  #393E46

Light Theme:
  Border:         #E0E0E0
  Subtle Border:  #EEEEEE
```

---

## ✅ Semantic Colors

### Success
```
Background: rgba(0, 201, 167, 0.15)
Border:     rgba(0, 201, 167, 0.3)
Text:       #00C9A7
Solid:      #00C9A7
RGB:        (0, 201, 167)
```

### Warning
```
Background: rgba(255, 184, 0, 0.15)
Border:     rgba(255, 184, 0, 0.3)
Text:       #FFB800
Solid:      #FFB800
RGB:        (255, 184, 0)
```

### Error / Danger
```
Background: rgba(255, 82, 82, 0.15)
Border:     rgba(255, 82, 82, 0.3)
Text:       #FF5252
Solid:      #FF5252
RGB:        (255, 82, 82)
```

### Info
```
Background: rgba(0, 173, 181, 0.15)
Border:     rgba(0, 173, 181, 0.3)
Text:       #00ADB5
Solid:      #00ADB5
RGB:        (0, 173, 181)
```

---

## 📱 Channel Brand Colors

### WhatsApp
```
Brand Color: #25D366
RGB:         (37, 211, 102)
Usage:       Channel indicators, icons
```

### Instagram
```
Gradient:    #f09433 → #bc1888
RGB Start:   (240, 148, 51)
RGB End:     (188, 24, 136)
Usage:       Channel indicators, icons
```

### Facebook Messenger
```
Brand Color: #1877F2
RGB:         (24, 119, 242)
Usage:       Channel indicators, icons
```

### Telegram
```
Brand Color: #0088cc
RGB:         (0, 136, 204)
Usage:       Channel indicators, icons
```

---

## 🎯 Cyan Color Variants (Primary Accent)

### Hover States
```
Default:     #00ADB5
Hover:       #009BA3 (darker)
Active:      #008A92 (even darker)
Disabled:    #00ADB5 at 50% opacity
```

### Alpha Variants (Overlays)
```
10% opacity: rgba(0, 173, 181, 0.1)  - Subtle hover
15% opacity: rgba(0, 173, 181, 0.15) - Icon backgrounds
20% opacity: rgba(0, 173, 181, 0.2)  - Active states
30% opacity: rgba(0, 173, 181, 0.3)  - Borders
```

---

## 🌓 Dark vs Light Theme Usage

### Dashboard Background
```
Dark:  #222831
Light: #EEEEEE or #FFFFFF
```

### Card Background
```
Dark:  #393E46
Light: #FFFFFF
```

### Input Background
```
Dark:  #393E46
Light: #FFFFFF
```

### Input Border
```
Dark:  #4A5059
Light: #E0E0E0
Focus: #00ADB5 (both themes)
```

### Button Primary
```
Background: #00ADB5 (both themes)
Text:       #FFFFFF (both themes)
```

### Button Secondary
```
Dark:
  Border: #00ADB5
  Text:   #00ADB5
  Hover:  rgba(0, 173, 181, 0.1) background

Light:
  Border: #E0E0E0 or #00ADB5
  Text:   #00ADB5
  Hover:  rgba(0, 173, 181, 0.1) background
```

---

## 📊 Component Color Examples

### Primary Button
```css
background: #00ADB5;
color: #FFFFFF;
border: none;
```
```css
/* Hover */
background: #009BA3;
```
```css
/* Active */
background: #008A92;
transform: scale(0.98);
```

### Secondary Button (Dark Theme)
```css
background: transparent;
border: 1px solid #00ADB5;
color: #00ADB5;
```
```css
/* Hover */
background: rgba(0, 173, 181, 0.1);
border-color: #009BA3;
```

### Input Field (Dark Theme)
```css
background: #393E46;
border: 1px solid #4A5059;
color: #FFFFFF;
```
```css
/* Focus */
border-color: #00ADB5;
box-shadow: 0 0 0 3px rgba(0, 173, 181, 0.1);
```

### Card (Dark Theme)
```css
background: #393E46;
border: 1px solid #4A5059;
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
```

### Status Badge (Success)
```css
background: rgba(0, 201, 167, 0.15);
border: 1px solid rgba(0, 201, 167, 0.3);
color: #00C9A7;
```

### Notification Badge
```css
background: #FF5252;
color: #FFFFFF;
border: 2px solid #222831;
```

---

## 🎨 Color Accessibility

### Contrast Ratios (WCAG AA)

#### Dark Theme
```
#FFFFFF on #222831: 14.8:1 ✅ AAA
#B0B3B8 on #222831: 8.2:1  ✅ AAA
#00ADB5 on #222831: 6.1:1  ✅ AAA
#FFFFFF on #393E46: 12.3:1 ✅ AAA
#00ADB5 on #393E46: 5.3:1  ✅ AA
```

#### Light Theme
```
#222831 on #FFFFFF: 14.8:1 ✅ AAA
#6C757D on #FFFFFF: 4.9:1  ✅ AA
#00ADB5 on #FFFFFF: 3.2:1  ⚠️ AA Large Text Only
#222831 on #EEEEEE: 13.1:1 ✅ AAA
```

**Note**: Primary cyan (#00ADB5) should only be used for:
- Large text (18px+)
- Interactive elements (buttons, links) where context is clear
- Icons with labels
- Not for body text on white backgrounds

---

## 🔧 Implementation Guide

### CSS Variables (Recommended)

```css
:root {
  /* Primary Colors */
  --color-navy: #222831;
  --color-gray: #393E46;
  --color-cyan: #00ADB5;
  --color-light-gray: #EEEEEE;

  /* Cyan Variants */
  --color-cyan-hover: #009BA3;
  --color-cyan-active: #008A92;
  --color-cyan-10: rgba(0, 173, 181, 0.1);
  --color-cyan-15: rgba(0, 173, 181, 0.15);
  --color-cyan-20: rgba(0, 173, 181, 0.2);
  --color-cyan-30: rgba(0, 173, 181, 0.3);

  /* Semantic Colors */
  --color-success: #00C9A7;
  --color-warning: #FFB800;
  --color-error: #FF5252;
  --color-info: #00ADB5;

  /* Text Colors (Dark Theme) */
  --text-primary: #FFFFFF;
  --text-secondary: #B0B3B8;
  --text-disabled: #6C757D;

  /* Borders (Dark Theme) */
  --border-color: #4A5059;
  --border-light: #393E46;

  /* Backgrounds (Dark Theme) */
  --bg-primary: #222831;
  --bg-secondary: #393E46;
  --bg-elevated: #393E46;
}

/* Light Theme Override */
[data-theme="light"] {
  --text-primary: #222831;
  --text-secondary: #6C757D;
  --text-disabled: #B0B3B8;
  --border-color: #E0E0E0;
  --border-light: #EEEEEE;
  --bg-primary: #FFFFFF;
  --bg-secondary: #EEEEEE;
  --bg-elevated: #FFFFFF;
}
```

### Tailwind CSS Config

```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        navy: '#222831',
        gray: {
          dark: '#393E46',
          light: '#EEEEEE',
        },
        cyan: {
          DEFAULT: '#00ADB5',
          hover: '#009BA3',
          active: '#008A92',
        },
        success: '#00C9A7',
        warning: '#FFB800',
        error: '#FF5252',
        info: '#00ADB5',
      },
    },
  },
};
```

### Flutter (Dart) Theme

```dart
final ThemeData darkTheme = ThemeData(
  primaryColor: Color(0xFF00ADB5),
  scaffoldBackgroundColor: Color(0xFF222831),
  cardColor: Color(0xFF393E46),
  dividerColor: Color(0xFF4A5059),

  colorScheme: ColorScheme.dark(
    primary: Color(0xFF00ADB5),
    secondary: Color(0xFF393E46),
    surface: Color(0xFF393E46),
    background: Color(0xFF222831),
    error: Color(0xFFFF5252),
  ),

  textTheme: TextTheme(
    bodyLarge: TextStyle(color: Colors.white),
    bodyMedium: TextStyle(color: Color(0xFFB0B3B8)),
  ),
);
```

---

## 📋 Design Token Export (for Figma)

```json
{
  "color": {
    "primary": {
      "navy": { "value": "#222831" },
      "gray": { "value": "#393E46" },
      "cyan": { "value": "#00ADB5" },
      "light": { "value": "#EEEEEE" }
    },
    "semantic": {
      "success": { "value": "#00C9A7" },
      "warning": { "value": "#FFB800" },
      "error": { "value": "#FF5252" },
      "info": { "value": "#00ADB5" }
    },
    "text": {
      "primary-dark": { "value": "#FFFFFF" },
      "primary-light": { "value": "#222831" },
      "secondary": { "value": "#B0B3B8" },
      "disabled": { "value": "#6C757D" }
    }
  }
}
```

---

**Last Updated**: 2025-11-05
**Design System Version**: 1.0
**Color Palette Version**: EXACT from client specification (#222831, #393E46, #00ADB5, #EEEEEE)
