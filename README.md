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

### Legacy YFM colors

Import the legacy stylesheet after the base YFM styles to apply Gravity UI colors to tables and term definition backgrounds. The six tokens apply within `.g-root` and respect the `.yfm_only-light` modifier.

```javascript
import '@diplodoc/transform/dist/css/yfm.css';
import '@diplodoc/themes/dist/gravity/yfm-legacy.css';
```
