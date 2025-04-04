# Table Block

| Template ID | Required |
| --- | --- |
| `oggeh-table` | No |

A set of templates for displaying the content of a single table block.

## Example:
```html
<!-- Table header cell template -->
<template id="oggeh-table-header-cell">
  <th scope="col">{{ [*] }}</th>
</template>
<!-- Table body cell template -->
<template id="oggeh-table-body-cell">
  <td {{ scope="row" = 0 }}>{{ [*] }}</td>
</template>
<!-- Main table container template -->
<template id="oggeh-table">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      <div class="table-outer">
        <table class="cart-table">
          <thead class="cart-header clearfix">
            <tr>
              <slot name="head"></slot>
            </tr>
          </thead>
          <tbody>
            <slot name="body"></slot>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>
```

<details>
  <summary><i>Example API Response Object</i></summary>


  ```json
  {
      "type": "table",
      "col": 1,
      "row": 4,
      "size_x": 6,
      "size_y": 2,
      "title": "Test Table Block",
      "table": [
          [
              "Column A",
              "Column B",
              "Column C"
          ],
          [
              "Value 1",
              "Value 2",
              "Value 3"
          ],
          [
              "Value 4",
              "Value 5",
              "Value 6"
          ]
      ]
  }
  ```
</details>