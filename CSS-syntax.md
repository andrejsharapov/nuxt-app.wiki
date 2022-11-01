# CSS syntax

## Supported languages/preprocessors

```bash
CSS -> SCSS -> Sass -> Stylus -> PostCSS (in lower priority)
```

## Linting

You need to use ESLint and stylelint to lint our JS, CSS, and Sass.  
Its configuration can be found in [`.eslintrc.js`](https://github.com/andrejsharapov/nuxt-app/blob/master/.eslintrc.js) and [`stylelint.config.js`](https://github.com/andrejsharapov/nuxt-app/blob/master/stylelint.config.js).  
You can run stylelint from the command line via `yarn run lint:js && lint:style`, or integrate it with your IDE.
