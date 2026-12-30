# Chromatic

A simple RGB colour palette generator that creates harmonious colour combinations using mathematical colour theory.

## Features

- Choose a colour using a colour picker or HEX input.
- Automatically generate three complementary palette colours.
- View HEX, RGB and HSL values.
- Copy HEX colour codes.
- Save multiple palettes using Local Storage.
- Load or delete previously saved palettes.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage

## How to Use

1. Open `index.html` in your browser.
2. Select your preferred base colour.
3. Generate your three-colour palette.
4. Copy colour codes or save the palette.
5. Access your saved palettes whenever you return.

## Colour Generation

- **Colour 1:** Original selected colour.
- **Colour 2:** Analogous colour, shifted by 30°.
- **Colour 3:** Contrasting highlight colour, calculated using the opposite of the average hue.

## Storage

Palettes are saved in your browser using `localStorage`. No account or backend is required.

---

Made for exploring colour harmony and creating beautiful website palettes.
