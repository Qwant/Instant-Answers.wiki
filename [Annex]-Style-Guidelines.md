## Dimensions

Instant Answers can have different formats depending on the page or the device they appear on.

Each Instant Answer only has one HTML template and one CSS file, but they can use specific classes to have different styles on each device / page.

## Typography

- Font family: **Asap, 'Segoe UI', 'Helvetica', 'Droid Sans', sans-serif**
- Font size: max. **48px** for the main result, min. **14px** or more for the result's annotations / secondary texts (avoid using em / rem units at all cost)
- Colors: **#353c52** for the main result, **#5c6f84** or darker for the secondary texts

## Images, icons

- Images must be provided as **svg** (if possible), or in 1x- and 2x-resolution **PNG** (for graphics), or 1x- and 2x-resolution **JPG** for photos.
- PNGs and JPGs must be crushed with https://tinypng.com/ / https://tinyjpg.com/
- All decorative images must be used as **CSS backgrounds**
- Significant images (ex: the flags for a flag IA) must be shown with an `<img alt="...">` tag.
- If you're not sure how to make icons that suit Qwant's theme, you can use a placeholder image and our team will replace it with a proper icon before publishing it.

## Layout

- Use tables only if the IA is used to display tabular data (text / numbers organized in lines / columns, etc.);
- For general layout, privilegiate floating divs or inline-block divs.

## Browser compatibility

- Your CSS (and JS) must be compatible with **IE10+**, **Edge**, and the 3 most recent stable versions of **Chrome** / **Firefox** / **Opera** / **Safari** / **Safari Mobile**.
- If you're not sure if a CSS (or JS) feature is supported, you can consult http://caniuse.com/
- You can use prefixed CSS properties **if they're needed by a browser**

## CSS classes

All the CSS classes of your IA must be prefixed by **"ia__(the name of your IA)__"**.

Example:
`.ia__country_flags__image { ... }`

Your CSS code must not target anything outside of the IA container

Examples:
entire pages body with `body{...}`, all links with `a{...}`...

## Pixel ratio
If you use 1x- and 2x- background images, the "2x" ones must be used via this media query:

```css
@media only screen and (-webkit-min-device-pixel-ratio: 2), 
       only screen and (min--moz-device-pixel-ratio: 2),
       only screen and (-o-min-device-pixel-ratio: 2 / 1),
       only screen and (min-device-pixel-ratio: 2),
       only screen and (min-resolution: 192dpi),
       only screen and (min-resolution: 2dppx) {
    background-image: url(...) no-repeat;
    background-size: ...;
  }
}
```