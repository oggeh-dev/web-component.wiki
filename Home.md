# Getting Started

1. First, you need to configure your App API Key at the `<head>` tag:
```html
<script>
  window.oggeh = window.oggeh || {
    api_key: "YOUR_OGGEH_APP_API_KEY", // Required
    // api_secret: "YOUR_OGGEH_APP_API_SECRET", // Use only in mobile/desktop/nodejs apps
    // sandbox_key: "YOUR_OGGEH_APP_SANDBOX_KEY", // Use only in a development environment
    // domain: "YOUR_OGGEH_HOSTNAME", // Use only in mobile/desktop/nodejs apps
  };
</script>
```
2. Next, you need to install our web component after the above script, also at the `<head>` tag:
```html
<script src="https://unpkg.com/@oggeh/web-component/dist/oggeh.min.js"></script>
```
3. Finally, use the custom element for loading your dynamic content anywhere at the `<body>` tag (_see [Templates](https://github.com/oggeh-dev/web-component/wiki/Templates)_).

## Supported Properties

1. `config`: Accepts one of the following values:

  | Value | Required Propetries | Description | Example |
  | --- | --- | --- | --- |
  | `anti-flicker` | | Hides page until all content is loaded | `<oggeh-content config="anti-flicket"></oggeh-content>` |
  | `router` | | Enforcing history state (_SPA mode_) | `<oggeh-content config="router"></oggeh-content>` |
  | `scripts` | `type="text/oggeh-defer"` | Defer template javascript after loading all content | `<oggeh-content config="scripts"></oggeh-content>` |
2. `get` (_required_): Accepts one of the following values:

  | Value | Required Propetries | Optional Propetries | Example |
  | --- | --- | --- | --- |
  | `app` | `render` (_options: `meta`, `nav`, `slider`, `locations`, `contact`, `social`_ ) | | `<oggeh-content get="app" render="nav"></oggeh-content>` |
  | `model` | | `start-key` | `<oggeh-content get="mode" start-key=""></oggeh-content>` |
  | `pages` | | `start-key` | `<oggeh-content get="pages" start-key="" limit=""></oggeh-content>` |
  | `page` | | `key`, `scope` (_options: `subject`, `header`, ..., `childs`_) | `<oggeh-content get="page" key=""></oggeh-content>` |
  | `page-related` | | `key`, `model` (_options: `*`, `product`, `event`, or a custom model key_) | `<oggeh-content get="page-related" key="" model=""></oggeh-content>` |
  | `search-results` | `keyword` | | `<oggeh-content get="search-results" keyword=""></oggeh-content>` |
  | `news` | | `start-date`, `limit` | `<oggeh-content get="news" start-date="" limit="4"></oggeh-content>` |
  | `news-article` | | `timestamp`, `scope` (_options: `subject`, `header`, ..., `childs`_) | `<oggeh-content get="news-article" timestamp=""></oggeh-content>` |
  | `news-related` | | `timestamp`, `limit` | `<oggeh-content get="news-related" timestamp=""></oggeh-content>` |
3. `custom`: Accepts a custom method defined at the global `oggeh` object (_see [Custom Methods](https://github.com/oggeh-dev/web-component/wiki/CustomMethods)_).

## Supported Events

| Event | Description | Example |
| --- | --- | --- |
| `oggeh.ready` | Triggers when a single tag is done with loading content | `document.addEventListener('oggeh.ready', console.log)` |
| `oggeh.navigate` | Triggers when history state changes (_SPA mode_) | `document.addEventListener('oggeh.navigate', console.log)` |
| `oggeh.error` | Triggers when a single tag fails to load content | `document.addEventListener('oggeh.error', console.log)` |

## Additioan Features

1. [Router](https://github.com/oggeh-dev/web-component/wiki/Router)
2. [Scripts](https://github.com/oggeh-dev/web-component/wiki/Scripts)
3. [Anti-Flicker](https://github.com/oggeh-dev/web-component/wiki/AntiFlicker)

## API Documentation

See [API Reference](https://docs.oggeh.com/#reference-section) for additional details on available values for _select_ attribute on each API Method.
