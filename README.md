# @diplodoc/themes

### A library that themes css tokens of diplodoc using gravity-ui themes

## Usage

To use it, just import one of the theme files and use the mixin.

File icons use `--yfm-color-file-icon`, which defaults to `--yfm-color-text` in each Gravity theme.
Override the icon token on `.yfm` to change file icons without changing the text color.

```
@import '@diplodoc/themes/dist/gravity/light.css';

// or

@import '@diplodoc/themes/lib/gravity/light.scss';

...
...
...

//your styles
```
