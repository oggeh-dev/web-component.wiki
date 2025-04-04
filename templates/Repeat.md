# Repeat

| Template ID | Required |
| --- | --- |
| `oggeh-repeat` | No |

A template for repeated parts of the content, works when using a `<slot>` tag inside the required `oggeh-container` template.

## Example:
```html
<oggeh-content get="app" render="social">
  <template id="oggeh-container">
    <ul class="footer-social-links">
      <slot></slot>
    </ul>
  </template>

  <template id="oggeh-repeat">
    <li>
      <a href="{{ url }}">
        <i aria-hidden="true" class="fa fa-{{ provider }}"></i>
      </a>
    </li>
  </template>
</oggeh-content>
```