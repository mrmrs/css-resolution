# css-resolution

Functional CSS for resolution

## Filesize

| File | Size |
|------|------|
| `dist/resolution.css` | 1 bytes |
| `dist/resolution.min.css` | 0 bytes (20 Gzipped) |

## Install

```sh
npm install css-resolution
```

## Usage

### Import

```css
@import "css-resolution";
```

### CDN

```html
<link rel="stylesheet" href="https://unpkg.com/css-resolution/dist/resolution.min.css">
```

### Direct

```html
<link rel="stylesheet" href="path/to/css-resolution/dist/resolution.min.css">
```

## Classes

| Class   | Value                    |
|---------|--------------------------|


### Responsive

Responsive variants are available for each class with the following suffixes:

| Suffix | Media Query              |
|--------|--------------------------|
| `-s`   | `min-width: 32em`        |
| `-m`   | `min-width: 48em`        |
| `-l`   | `min-width: 96em`        |

Example: `.example-m` applies the property at the medium breakpoint and above.

## Building

```sh
npm run build
```

Processes `src/resolution.css` with [Lightning CSS](https://lightningcss.dev) and outputs to `dist/`.

- `dist/resolution.css` — formatted
- `dist/resolution.min.css` — minified

## License

MIT
