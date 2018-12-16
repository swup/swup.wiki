## Inccorect link attributes
Swup is by default set to do the transition for any link with `href` attribute starting with the current domain, `/` or `#`. People often use different `href` attributes like `about.html`.
```html
<!-- this is fine -->
<a href="http://example.com/about">
<a href="http://example.com/about.html">
<a href="/about">
<a href="/about.html">
<a href="#about">

<!-- this is not fine -->
<a href="about.html">
```
Default behavior can be changed with [LINK_SELECTOR](https://github.com/gmrchk/swup#link-selector) option.




## Missing style for `transition-*` class
Swup waits for any element with class `transition-[something]` to finish the transition. Styles with the hidden state, normal state, and the duration need to be defined for such elements, like in the example below where the element fades out/in.
```css
.transition-fade {
    transition: .4s;
    opacity: 1;
}
html.is-animating .transition-fade{
    opacity: 0;
}
```
In case the styles are missing and the element does not transition to any other state, swup will still wait for the element to finish the transition. However, the transition will never finish (as it never even starts) and swup gets stuck at `willReplaceContent` event of the lifecycle.




## Overusing `transition-*` class
Swup waits for any element with class `transition-[something]` to finish the transition. While there is an unlimited number of elements that can have this class, only one is actually required. People tend to use a class with a format of `transition-[something]` on any element that is animating, which is not necessary and often leads to bugs. For example, misspelled class name would lead to styles not being defined for that element (see issue above).

It is recommended to use one element with class with a format `transition-[something]` to set a transition duration for swup and make any other transition happen independently.
```css
.fade {
    transition: .4s;
    opacity: 1;
}
html.is-animating .fade{
    opacity: 0;
}
```
The styles in the example above will still animate the element for the transition, but swup won't wait for the elements to finish the transition. If the main transition (the transition of the one element with class `transition-*`) has at least similar timing to all the others, there should be no issue with using this approach. 
