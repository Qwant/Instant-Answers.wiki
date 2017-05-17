On Qwant, we give the possibility to some IAs to be displayed vertically when the user is on the Web tab. To enable your IA to display vertically on the Web tab, you must set the **canBeDisplayedVertically** option to _true_. This can be done when you generate your IA or by editing the main app file:

###### `src/modules/module_name/public/module_name.js`
```node
/**
 * (NEEDED)
 * canBeDisplayedVertically : This attribute is used for the "web" tab only. If your IA can be displayed
 * vertically, like this https://www.qwant.com/?q=m%C3%A9t%C3%A9o%20nice&t=web, toggle it as true.
 * If not, like this https://www.qwant.com/?q=2*5&t=web, toggle it as false.
*/

canBeDisplayedVertically: true
```

This option will tell our front to display our IA vertically on the Web tab. What it means is that it will append your IA on the right sidebar of the web tab and wrap your layout in a **.ia_container--vertical** CSS class.

Your **template** will NOT be different for both displays. If you want your IA to display vertically, you will have to handle that only by overloading your CSS style with the **.ia_container--vertical** class.

##### Mobile/Tablet responsiveness

We also want our IA to be responsive so our mobile users can use the IAs without them disturbing their navigation. This is done simply by precising a @media rule in your stylesheet:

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