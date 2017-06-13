On Qwant, we want our IA to be responsive so our mobile users can use the IAs without them disturbing their navigation. This is done simply by precising a @media rule in your stylesheet:

###### `src/modules/your_ia_name/public/css/your_ia_name.css`
```css
@media (max-width : 1000px) {
// styles for tablet display
}

@media (max-width : 800px) {
// styles for small resolutions
}

@media (max-width : 640px) {
// styles for mobile display
}
```