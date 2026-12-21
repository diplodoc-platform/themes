# @diplodoc/themes

### A library that themes css tokens of diplodoc using gravity-ui themes

## Usage

To use it, just import one of the theme files and use the mixin.

```
@import '@diplodoc/themes/dist/gravity/light.css';

// or

@import '@diplodoc/themes/lib/gravity/light.scss';

...
...
...

//your styles
```

### Code highlighting

Opt into the Docs Viewer palette by including the color mixins on the corresponding Gravity UI
theme roots. The highlighting rules below scope the colors to the WYSIWYG editor in light
and dark mode.

```scss
@use '@diplodoc/themes/lib/gravity/highlight';

.g-root_theme_light {
    @include highlight.gravity-code-highlight-light();
}

.g-root_theme_dark {
    @include highlight.gravity-code-highlight-dark();
}

.g-root:is(.g-root_theme_light, .g-root_theme_dark) .g-md-editor.yfm {
    @include highlight.gravity-code-highlight();
}
```
