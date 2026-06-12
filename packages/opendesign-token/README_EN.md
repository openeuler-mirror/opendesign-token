<p align="center">opendesign Token</p>
<p align="center"><b>Multiple sets of theme tokens included</b></p>

## Installation

Use `npm`/`pnpm` to install.

```bash
# npm
npm i @opensig/opendesign-token

#pnpm
pnpm add @opensig/opendesign-token

```

## Using Theme Tokens

- Select a theme and import its token file.

```js
import '@opensig/opendesign-token/themes/e.token.css';
```

- If you need to use a light or dark theme, or toggle between light and dark modes, you can import the corresponding token files and control the theme by adding the `data-o-theme="[light|x-dark]"` attribute to the root container (typically the root html or body).

```js
// Light theme: data-o-theme=“e.light”
import "@opensig/opendesign-token/themes/e.light.token.css";
// Dark theme: data-o-theme=“e.dark
import "@opensig/opendesign-token/themes/e.dark.token.css";
```

`data-o-theme` options:

| Theme      | Light    | Dark   |
| --------- | ------- | ------ |
| Ascend    | a-light | a-dark |
| Kunpeng   | k-light | k-dark |
| openEuler | e-light | e-dark |
| MindSpore | m-light | m-dark |
| openUBMC  | u-light | u-dark |
| openGauss | u-light | u-dark |

## Using HarmonyOS Fonts

The opendesign system uses HarmonyOS fonts by default, supporting font weights of 400 and 600. You can import the corresponding font files into your project.

```js
import '@opensig/opendesign-token/fonts/css';
```

## Using Responsive Tokens

Once you import any theme token file, the responsive variables (`--o-r-*`, where `r` stands for responsive) will take effect automatically without requiring additional imports. These tokens automatically adapt their values based on the viewport width at different breakpoints.

Data sources: `tokens/responsive-token.json` (font sizes, line heights, and padding), `tokens/grid-token.json` (grid system)

### Font size/line height

```css
.title {
  font-size: var(--o-r-font_size-h1);
  line-height: var(--o-r-line_height-h1);
}
```

### Padding

```css
.section {
  padding: var(--o-r-gap-6) var(--o-r-gap-4);
}
```

### Grid

Use the built-in grid container classes:

```vue
<template>
  <div class="o-r-grid-container">
    <div class="child1"></div>
    <div class="child2"></div>
    <div class="child3"></div>
  </div>
</template>

<style>
  .child1 {
    width: var(--o-r-grid-3); // Occupies 3 grid columns
  }
</style>
```

## License

opendesign is released under the [MIT license](https://opensource.org/licenses/MIT).

## Changelog

### 0.0.11

- Added responsive grid section width (`--o-r-grid-section-width`) and responsive grid section horizontal padding (`--o-r-grid-section-padding`) tokens.

### 0.0.10

- Added responsive font size, line height, spacing, and grid tokens.

### 0.0.9

- Refreshed the default font to HarmonyOS Sans SC.

### 0.0.8

- Fix: Corrected a spelling error in the openEuler theme token naming: `o-color-mian1` -> `o-color-main1`

### 0.0.7

- Added font family and font weight tokens.

### 0.0.3

- Added HarmonyOS font definitions.

### 0.0.2

- Added the `-o-color-main2` gradient color token, along with `-o-color-main2-angle` to customize the gradient direction.

### 0.0.1

- Added theme tokens.
