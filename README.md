# 📅 Calendar Icons

366 calendar day icons (128×128 PNG) in multiple styles. Free to use as Notion page icons, app badges, or anywhere you need date-specific visuals.

## Styles

| Style | Description | Preview |
|-------|-------------|---------|
| `classic` | Traditional red & white calendar | 🔴⬜ |
| `dark` | Dark background, orange header | 🟠⬛ |
| `minimal` | Clean white, thin separator | ⬜➖ |
| `pixel` | 8-bit retro pixel art | 🟩⬛ |
| `autumn` | Warm gradient, earthy tones | 🍂🟫 |
| `pastel` | Soft colors, different per month | 🩷💜 |
| `svg` | SVG rounded stroke M/D layout | ✒️🎨 |
| `svg-padded` | Same with zero-padded month (01~12) | ✒️📐 |

## Usage

```
https://raw.githubusercontent.com/aki-terminal-leaf/calendar-icons/main/{style}/{MM}/{DD}.png
```

### Examples

```
# Classic — March 23
https://raw.githubusercontent.com/aki-terminal-leaf/calendar-icons/main/classic/03/23.png

# Dark — October 15
https://raw.githubusercontent.com/aki-terminal-leaf/calendar-icons/main/dark/10/15.png

# Pixel — January 1
https://raw.githubusercontent.com/aki-terminal-leaf/calendar-icons/main/pixel/01/01.png
```

### Notion API

```json
{
  "icon": {
    "type": "external",
    "external": {
      "url": "https://raw.githubusercontent.com/aki-terminal-leaf/calendar-icons/main/autumn/03/23.png"
    }
  }
}
```

## Structure

```
{style}/
  01/01.png ~ 01/31.png
  02/01.png ~ 02/29.png
  ...
  12/01.png ~ 12/31.png
```

Available styles: `classic`, `dark`, `minimal`, `pixel`, `autumn`, `pastel`, `svg`, `svg-padded`

February includes 29 (leap day).

## License

Public domain (CC0). Use freely.
