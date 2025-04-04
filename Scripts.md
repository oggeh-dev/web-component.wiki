# Scripts

One of the most important aspects of our web component is that it can delay the execution of all javascript files included in your template. So that any external plugins work seamlessly after loading all dynamic content. Add the following tag at the end of the `<body>` tag (_use your own javascript files_):

```html
<oggeh-content config="scripts">
  <script type="text/oggeh-defer" src="/js/script-1.js"></script>
  <script type="text/oggeh-defer" src="/js/script-2.js"></script>
  <script type="text/oggeh-defer" src="/js/script-3.js"></script>
</oggeh-content>
```

Note the required property `type="text/oggeh-defer"`. It's important to have that for all included javascript files. Otherwise, javascript will execute immediately.
