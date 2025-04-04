# Container

| Template ID | Required |
| --- | --- |
| `oggeh-container` | Yes |

A template for displaying the content inside our custom element `<oggeh-content>`.

## Example:
```html
<oggeh-content get="app" render="meta">
  <template id="oggeh-container">
    <div class="footer-logo">
      <a href="/">
          <img src="/img/footer/footer-logo.png" alt="{{ title }}">
      </a>
    </div>
    <div class="industry-info">
      <p>{{ description }}</p>
    </div>
  </template>
</oggeh-content>
```