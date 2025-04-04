# Text Block

| Template ID | Required |
| --- | --- |
| `oggeh-text` | No |

A template for displaying teh content of a single text block.

## Example:
```html
<template id="oggeh-text">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      {{ html }}
    </div>
  </div>
</template>
```

<details>
  <summary><i>Example API Response Object</i></summary>

  ```json
  {
      "type": "rte",
      "html": "Test text block content",
      "col": 1,
      "row": 1,
      "size_x": 6,
      "size_y": 1,
      "title": "Test Text Block"
  }
  ```
</details>