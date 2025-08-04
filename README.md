# Fonts Host

This static site serves custom fonts using Vercel static hosting.

## Usage

Example CSS usage:

```css
@font-face {
  font-family: '72 Bold';
  src: url('/fonts/72-Bold.ttf') format('truetype');
  font-weight: bold;
  font-style: normal;
}
```

Once deployed to Vercel, replace `/fonts/...` with your actual deployment URL like:

```css
src: url('https://your-project.vercel.app/fonts/72-Bold.ttf');
```
