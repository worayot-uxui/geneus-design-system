# 🎨 Geneus DNA Pet Design Tokens

This document contains the consolidated Design Tokens for the **Geneus DNA Pet** project, derived from the Figma variable export.

---

## 🌈 1. Color Palette

### Base Colors (Shared)
| Category | Scale 50 | Scale 500 (Primary) | Scale 900 |
| :--- | :--- | :--- | :--- |
| **Primary** | `#DEF3F2` | **`#009D8F`** | `#005344` |
| **Secondary** | `#FEF3E9` | **`#F6851F`** | `#311B06` |
| **Tertiary** | `#FFE6F2` | **`#B3006F`** | `#3D002A` |

### System Colors
| Category | Scale 50 | Scale 500 | Scale 900 |
| :--- | :--- | :--- | :--- |
| **Error** | `#FDECEB` | `#EA4335` | `#380F0B` |
| **Warning** | `#FDF6EB` | `#E6A832` | `#38290C` |
| **Info** | `#DFF2FA` | `#008CCF` | `#001C29` |
| **Grey** | `#F7F7F7` | `#383938` | - |

### Backgrounds & Shades
* **Background 00:** `#FFFFFF`
* **Background 01:** `#F7F7F7`
* **Background 02:** `#F7F9FB`
* **Shade White:** `#FFFFFF`
* **Shade Black:** `#000000`

---

## 🔤 2. Typography (Localized)

| Property | **Mobile-Eng** | **Mobile-Thai** |
| :--- | :--- | :--- |
| **Font Family** | `Outfit` | `SF Thonburi` |
| **Weight: Medium** | `Medium` | `Bold` |
| **Weight: Light** | `Light` | `regular` |

### Font Sizing & Line Height
| Token | Size (px) | Line Height (px) |
| :--- | :--- | :--- |
| `h1` | 28px | 58px |
| `h2` | 24px | 42px |
| `h3` | 20px | - |
| `text-1` | 24px | 30px |
| `body` | 16px | 24px |
| `small-text` | 14px | 21px |
| `mini-text` | 12px | 18px |

---

## 📐 3. Layout & Spacing

### Padding (Gap)
* `padding-0`: 0px
* `padding-4`: 4px
* `padding-8`: 8px
* `padding-16`: 16px
* `padding-24`: 24px
* `padding-32`: 32px
* `padding-64`: 64px

### Corner Radius
* `Rounded-12`: 12px
* `Rounded-24`: 24px
* `Rounded-999`: 999px (Circle/Pill)

---

## 🛠️ Tech Team Note
This file is used for synchronizing design properties between Figma and the development environments (AWS, ExpressJS, and React).
- **Mode Eng:** Use for international audiences.
- **Mode Thai:** Apply `SF Thonburi` with the specified weight overrides.
