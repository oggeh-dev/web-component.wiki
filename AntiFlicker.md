# Anti-Flicker

Loading content dynamically might result in what we call a flicker effect. That means noticing the page content progressively injected into the page as it loads.

Your can choose to prevent such behavior and show the content once it's ready. Add the following tag at the beginning of the `<body>` tag:

```html
<oggeh-content config="anti-flicker"></oggeh-content>
```
