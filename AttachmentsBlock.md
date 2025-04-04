# Attachments Block

| Template ID | Required |
| --- | --- |
| `oggeh-files` | No |

A template for displaying the content of a single attachments block.

## Example:
```html
<template id="oggeh-files">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      <ul class="brochures-list">
        <li data-oggeh-repeat>
          <a href="{{ url }}" target="_blank" rel="noopener noreferrer">
            <span class="flaticon-{{ ext }}"></span>{{ caption.title }}
            <i class="fa fa-caret-right pull-right" aria-hidden="true"></i>
          </a>
        </li>   
      </ul>
    </div>
  </div>
</template>
```

> **Notes**: You can only use the data attribute `data-oggeh-repeat` with this media/attachments blocks and/or receive a list of content from OGGEH API (_see [Handling Search Results](https://github.com/oggeh-dev/web-component/wiki/SearchResults)_).

<details>
  <summary><i>Example API Response Object</i></summary>


  ```json
  {
      "type": "files",
      "col": 7,
      "row": 3,
      "size_x": 6,
      "size_y": 1,
      "title": "Test Files Block",
      "files": [
          {
              "id": 1,
              "code": "xxx",
              "ext": "pdf",
              "type": "file",
              "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/files/xxx.pdf",
              "tags": [],
              "caption": {
                  "title": "Test File 1",
                  "description": ""
              }
          },
          {
              "id": 2,
              "code": "xxx",
              "ext": "pdf",
              "type": "file",
              "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/files/xxx.pdf",
              "tags": [],
              "caption": {
                  "title": "Test File 2.",
                  "description": ""
              }
          }
      ]
  }
  ```
</details>