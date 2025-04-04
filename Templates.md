# Templates

The native [Content Template](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) element is required for displaying the dynamically loaded content.

## Definitions

1. **Token**: A deeply nested property at the JSON response of [OGGEH API](https://docs.oggeh.com/#reference-section).
2. **Placeholder**: A special marker for displaying the above token inside double-curly braces. Example: `{{ subject }}`

## Container

| Template ID | Required |
| --- | --- |
| `oggeh-container` | Yes |

A template for displaying the content inside our custom element `<oggeh-content>`.

### Example:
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

## Repeat

| Template ID | Required |
| --- | --- |
| `oggeh-repeat` | No |

A template for repeated parts of the content, works when using a `<slot>` tag inside the required `oggeh-container` template.

### Example:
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

## Page Blocks

### Text Block

| Template ID | Required |
| --- | --- |
| `oggeh-text` | No |

A template for displaying teh content of a single text block.

#### Example:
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

### Media Block (photo)

| Template ID | Required |
| --- | --- |
| `oggeh-photos` | No |

A template for displaying teh content of a single media block with photos.

#### Example:
```html
<template id="oggeh-photos">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      <div id="single-carousel-{{ block_id }}" class="single-carousel carousel slide" data-ride="carousel">
        <ol class="carousel-indicators">
          <li data-oggeh-repeat data-target="#single-carousel-{{ block_id }}" data-slide-to="{{ * }}" class="{{ active = 0 }}"></li>
        </ol>
        <div class="carousel-inner" role="listbox">
          <div data-oggeh-repeat class="item {{ active = 0 }}">
            <div class="single-item">
              <div class="img-holder">
                <img src="{{ regular.url }}" alt="{{ caption.title }}">
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
```

<details>
  <summary><i>Example API Response Object</i></summary>

  ```json
  {
      "type": "media",
      "col": 7,
      "row": 1,
      "size_x": 6,
      "size_y": 1,
      "title": "Test Media Single Photo Block",
      "media": [
          {
              "id": 7,
              "code": "xxx",
              "ext": "jpg",
              "type": "photo",
              "thumbnail": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/thumbs/xxx.jpg"
              },
              "regular": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/photos/xxx.jpg"
              },
              "maximum": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/medium/xxx.jpg"
              },
              "original": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/large/xxx.jpg"
              },
              "tags": [],
              "caption": {
                  "title": "",
                  "description": ""
              }
          }
      ]
  }
  ```
</details>

### Media Block (audio)

| Template ID | Required |
| --- | --- |
| `oggeh-audio` | No |

A template for displaying teh content of a single media block with audio.

#### Example:
```html
<template id="oggeh-audio">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      <ul class="brochures-list">
        <li data-oggeh-repeat>
          <a href="{{ url }}" target="_blank" rel="noopener noreferrer">
            <span class="flaticon-interface-1"></span>{{ caption.title }}
            <i class="fa fa-caret-right pull-right" aria-hidden="true"></i>
          </a>
        </li>   
      </ul>  
    </div>
  </div>
</template>
```

<details>
  <summary><i>Example API Response Object</i></summary>

  ```json
  {
      "type": "media",
      "col": 7,
      "row": 2,
      "size_x": 6,
      "size_y": 1,
      "title": "Test Audio Block",
      "media": [
          {
              "id": 1,
              "code": "xxx",
              "ext": "mp3",
              "type": "audio",
              "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/aud/xxx.mp3",
              "thumbnail": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/thumbs/9D12A1F5-9E83-591D-357D-ADD00B59E849.png"
              },
              "regular": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/photos/9D12A1F5-9E83-591D-357D-ADD00B59E849.png"
              },
              "maximum": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/medium/9D12A1F5-9E83-591D-357D-ADD00B59E849.png"
              },
              "original": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/large/9D12A1F5-9E83-591D-357D-ADD00B59E849.png"
              },
              "tags": [],
              "caption": {
                  "title": "Test Audio 1",
                  "description": ""
              }
          },
          {
              "id": 2,
              "code": "0D28B005-EEB2-665A-3BCC-C0599E914E1D",
              "ext": "mp3",
              "type": "audio",
              "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/aud/0D28B005-EEB2-665A-3BCC-C0599E914E1D.mp3",
              "thumbnail": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/thumbs/79EB8C59-1941-21A2-5839-0754009C6431.png"
              },
              "regular": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/photos/79EB8C59-1941-21A2-5839-0754009C6431.png"
              },
              "maximum": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/medium/79EB8C59-1941-21A2-5839-0754009C6431.png"
              },
              "original": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/large/79EB8C59-1941-21A2-5839-0754009C6431.png"
              },
              "tags": [],
              "caption": {
                  "title": "Test Audio 2",
                  "description": ""
              }
          }
      ]
  }
  ```
</details>

### Media Block (videos)

| Template ID | Required |
| --- | --- |
| `oggeh-videos` | No |

A template for displaying teh content of a single media block with videos.

#### Example:
```html
<template id="oggeh-videos">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      <div data-oggeh-repeat="" class="video-gallery-area">
        <div class=" video-gallery-bg">
          <div class="video-gallery">
            <img src="{{ maximum.url }}" alt="{{ caption.title }}">    
            <div class="overlay-gallery">
              <div class="box">
                <div class="content">
                  <a class="video-popup" href="{{ url }}" alt="{{ caption.title }}" target="_blank" rel="noopener noreferrer">
                    <img src="/img/resources/play-btn.png" alt="{{ caption.title }}">
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
```

<details>
  <summary><i>Example API Response Object</i></summary>


  ```json
  {
      "type": "media",
      "col": 1,
      "row": 3,
      "size_x": 6,
      "size_y": 1,
      "title": "Test Video Block",
      "media": [
          {
              "id": 1,
              "code": "xxx",
              "ext": "mp4",
              "type": "video",
              "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/vid/xxx.mp4",
              "thumbnail": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/thumbs/xxx.png"
              },
              "regular": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/photos/xxx.png"
              },
              "maximum": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/medium/xxx.png"
              },
              "original": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/large/xxx.png"
              },
              "tags": [],
              "caption": {
                  "title": "Test Video 1",
                  "description": ""
              }
          },
          {
              "id": 2,
              "code": "xxx",
              "ext": "mp4",
              "type": "video",
              "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/vid/xxx.mp4",
              "thumbnail": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/thumbs/xxx.png"
              },
              "regular": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/photos/xxx.png"
              },
              "maximum": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/medium/xxx.png"
              },
              "original": {
                  "url": "https://storage.googleapis.com/cdn.oggeh.com/files/xxx/img/large/xxx.png"
              },
              "tags": [],
              "caption": {
                  "title": "Test Video 2",
                  "description": ""
              }
          }
      ]
  }
  ```
</details>

### Attachments Block

| Template ID | Required |
| --- | --- |
| `oggeh-files` | No |

A template for displaying teh content of a single attachments block.

#### Example:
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

### Table Block

| Template ID | Required |
| --- | --- |
| `oggeh-table` | No |

A set of templates for displaying teh content of a single table block.

#### Example:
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

### Form Block

| Template ID | Required |
| --- | --- |
| `oggeh-form` | No |

A set of templates for displaying teh content of a single form block.

#### Example:
```html
<!-- Form header template -->
<template id="oggeh-form-header">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}
    </div>
    <div class="field-input">
      <{{ subtype }}>{{ value }}</{{ subtype }}>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form paragraph template -->
<template id="oggeh-form-paragraph">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}
    </div>
    <div class="field-input">
      <{{ subtype }}>{{ value }}</{{ subtype }}>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form horizontal line template -->
<template id="oggeh-form-hr">
  <div class="form-group col-md-12">
    <hr>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form text input template -->
<template id="oggeh-form-text">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      <input type="{{ subtype }}" name="{{ name }}" placeholder="{{ placeholder }}" {{ required }}>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form textarea template -->
<template id="oggeh-form-textarea">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      <textarea name="{{ name }}" placeholder="{{ placeholder }}" {{ required }}>{{ value }}</textarea>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form select template -->
<template id="oggeh-form-select">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      <select name="{{ name }}" placeholder="{{ placeholder }}" {{ required }}>
        {{ options }}
      </select>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form select option template -->
<template id="oggeh-form-select-option">
  <option value="{{ value }}">{{ label }}</option>
</template>
<!-- Form checkbox input template -->
<template id="oggeh-form-checkbox">
  <div class="form-group col-md-12">
    <div class="field-input">
      <input type="checkbox" id="{{ name }}" name="{{ name }}" {{ required }}>
      <label for="{{ name }}">{{ label }}</label>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form checkbox group input template -->
<template id="oggeh-form-checkbox-group">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      {{ options }}
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form checkbox group option input template -->
<template id="oggeh-form-checkbox-group-option">
  <div class="checkbox-option">
    <input type="checkbox" name="{{ name }}" id="{{ name }}-{{ value }}" value="{{ value }}" {{ required }}>
    <label for="{{ name }}-{{ value }}">{{ label }}</label>
  </div>
</template>
<!-- Form radio input template -->
<template id="oggeh-form-radio-group">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      {{ options }}
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form radio input option template -->
<template id="oggeh-form-radio-group-option">
  <div class="radio-option">
    <input type="radio" name="{{ name }}" id="{{ name }}-{{value }}" value="{{value }}" {{ required }}>
    <label for="{{ name }}-{{value }}">{{ label }}</label>
  </div>
</template>
<!-- Form date input template -->
<template id="oggeh-form-date">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      <input type="date" name="{{ name }}" placeholder="{{ placeholder }}" {{ required }}>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Form file input template -->
<template id="oggeh-form-file">
  <div class="form-group col-md-12">
    <div class="field-label">
      {{ label }}<span>{{ required }}</span>
    </div>
    <div class="field-input">
      <input type="file" name="{{ name }}" placeholder="{{ placeholder }}" {{ required }}>
    </div>
    <small>{{ description }}</small>
  </div>
</template>
<!-- Main form container template -->
<template id="oggeh-form">
  <div class="grid-item col-lg-{{ size_x }}">
    <div class="content">
      <h3>{{ title }}</h3>
      <div class="form">
        <form data-oggeh-form-post>
          <div class="row">
            <slot></slot>
          </div>
          <div class="form-button">
            <button type="submit">Submit</button>
          </div>
        </form>
        <div data-oggeh-form-success class="alert alert-success alert-dismissible hidden" role="alert">
            <p>Thank you. We will get back to you at the earliest.</p>
            <button type="button" class="close" data-dismiss="alert" aria-label="Close">
                <span aria-hidden="true">&times;</span>
            </button>   
        </div>
        <div data-oggeh-form-error class="alert alert-danger alert-dismissible hidden" role="alert">
            <p>Unexpected error! Please try again later...</p>
            <button type="button" class="close" data-dismiss="alert" aria-label="Close">
                <span aria-hidden="true">&times;</span>
            </button>
        </div>
      </div>
    </div>
  </div>
</template>
```

<details>
  <summary><i>Example API Response Object</i></summary>


  ```json
  {
      "type": "form",
      "col": 7,
      "row": 4,
      "size_x": 6,
      "size_y": 4,
      "title": "Test Form Block",
      "form": [
          {
              "label": "Header",
              "type": "header",
              "subtype": "h3"
          },
          {
              "label": "Summary",
              "type": "paragraph",
              "subtype": "p"
          },
          {
              "type": "hr",
              "description": "Helper text"
          },
          {
              "label": "Text Field",
              "name": "text-1742931886202",
              "placeholder": "Enter text",
              "required": "true",
              "type": "text",
              "subtype": "text",
              "description": "Helper text"
          },
          {
              "label": "Text Area",
              "name": "textarea-1742931895615",
              "placeholder": "Enter text",
              "type": "textarea",
              "description": "Helper text"
          },
          {
              "label": "Select",
              "name": "select-1742931903400",
              "placeholder": "Select option",
              "type": "select",
              "options": [
                  {
                      "value": "option-1",
                      "label": "Option 1"
                  },
                  {
                      "value": "option-2",
                      "label": "Option 2"
                  }
              ],
              "description": "Helper text"
          },
          {
              "label": "Radio",
              "name": "radio-group-1742931918310",
              "type": "radio-group",
              "options": [
                  {
                      "value": "option-1",
                      "label": "Option 1"
                  },
                  {
                      "value": "option-2",
                      "label": "Option 2"
                  }
              ],
              "description": "Helper text"
          },
          {
              "label": "Toggle",
              "name": "checkbox-1742931931544",
              "toggle": "true",
              "type": "checkbox",
              "description": "Helper text"
          },
          {
              "label": "Checkbox",
              "name": "checkbox-group-1742931945344",
              "type": "checkbox-group",
              "options": [
                  {
                      "value": "option-1",
                      "label": "Option 1"
                  },
                  {
                      "value": "option-2",
                      "label": "Option 2"
                  }
              ],
              "description": "Helper text"
          },
          {
              "label": "Date",
              "name": "date-1742931955217",
              "type": "date",
              "description": "Helper text"
          },
          {
              "label": "File",
              "name": "file-1742931961471",
              "type": "file"
          }
      ],
      "token": "de2dc3b00d4145e366e780c76f22de82"
  }
  ```
</details>
