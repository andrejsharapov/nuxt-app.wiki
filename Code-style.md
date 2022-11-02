This article is a list of rules for writing concise examples that will be understandable by as many people as possible. This section explains the general guidelines to keep in mind while writing code examples.

<details open>
<summary>Table of contents</summary>

- [Files naming](#files-naming)
- [Lint](#lint)
- [HTML and Pug in Vue templates](#html-and-pug-in-vue-templates)
  - [Naming html](#naming-html)
  - [Restrictions on content models](#restrictions-on-content-models)
  - [Attributes](#attributes)
- [CSS syntax](#css-syntax)
  - [Use preprocessors](#use-preprocessors)
  - [CSS comments](#css-comments)
  - [Double quotes around values](#double-quotes-around-values)
  - [Selectors](#selectors)
  - [Capitalization](#capitalization)
- [Styling JavaScript code](#styling-javascript-code)
  - [Component import](#component-import)
  - [Component naming](#component-naming)
  - [Variables](#variables)
- [Styling Vue code](#styling-vue-code)
  </details>

## Files naming

- [x] Folders - _kebab-case_
- [x] Files - _kebab-case.format_
- [x] Components - _kebab-case_
- [x] JS variables - _camelCase_

```properties
# Example
|-- parent-folder
|---- child-folder
|------ component-name.format
|---- file-name.format
```

## Lint

On this project use [Prettier](https://prettier.io/) as a code formatter to keep the code style consistent. You can consult our [configuration file](https://github.com/andrejsharapov/nuxt-app/blob/master/.prettierrc) to learn about the current rules, and read the [Prettier documentation](https://prettier.io/docs/en/index.html). Prettier formats all the code and keeps the style consistent. Nevertheless, there are a few additional rules that you need to follow:

<!-- - [x] -
- [x] -
- [x] For CSS format you can run stylelint from the command line via `yarn run lint:style`, or integrate it with your IDE. -->

<!-- You need to use ESLint and Stylelint to lint our JS, CSS, and Sass.
Its configuration can be found in [`.eslintrc.js`](https://github.com/andrejsharapov/nuxt-app/blob/master/.eslintrc.js) and [`stylelint.config.js`](https://github.com/andrejsharapov/nuxt-app/blob/master/stylelint.config.js).
You can run stylelint from the command line via `yarn run lint:js && lint:style`, or integrate it with your IDE. -->

## HTML and Pug in Vue templates

Write example codes using a specific CSS methodology such as [BEM](https://getbem.com/naming/).

### Naming html

```html
<template>
  <!-- bad -->
  <ComponentName />

  <!-- good (use kebab-case) -->
  <component-name />
</template>
```

### Restrictions on content models

```php
<template>
  <!-- bad -->
  <span>{{
    dataVar }}</span
  >

  <!-- good -->
  <span>{{ dataVar }}</span>

  <!-- good -->
  <span>
    {{ dataVar }}
  </span>
</template>
```

### Attributes

- You should put all attribute values in double quotes. It is tempting to omit quotes since HTML5 allows this, but markup is neater and easier to read if you do include them.

```php
<!-- bad -->
<img src=images/logo.jpg alt=A circular globe icon class=no-border>

<!-- good -->
<img src="images/logo.jpg" alt="A circular globe icon" class="no-border" />
```

- Don't write out boolean attributes in full; you can just write the attribute name to set it. For example, you can write:

```php
<!-- bad -->
<video width="400" height="300" controls="controls" loop="loop" poster="path/src">

<!-- bad -->
<video width="400" height="300" controls="" loop="" poster="path/src">

<!-- good -->
<video width="400" height="300" controls loop poster="path/src">
```

## CSS syntax

<!-- https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/CSS -->

### Use preprocessors

We document the vanilla CSS language and preprocessors more-less.

```bash
CSS -> SCSS -> Sass -> Stylus -> PostCSS (in lower priority)
```

### CSS comments

Use CSS-style comments to comment code that isn't self-documenting. Also note that you should leave a space between the asterisks and the comment.

```css
/* This is a CSS-style comment */
```

If you are using studio use [VS Code CSS Comments](https://marketplace.visualstudio.com/items?itemName=ashhitch.vs-code-css-comments) extension to make things easier.

### Double quotes around values

Where quotes can or should be included, use them, and use double quotes. For example:

```js
input[type="search"] {
  background-color: #fff;
  background-image: url("../path/src/img.png");
}
```

### Selectors

When a rule has multiple selectors, put each selector on a new line.

```js
/* bad */
h1, h2, h3 {
  font-family: sans-serif;
  text-align: center;
}

/* good */
h1,
h2,
h3 {
  font-family: sans-serif;
  text-align: center;
}
```

```js
/* bad */
p { color: white; background-color: black; padding: 1rem; }

/* good */
p {
  color: white;
  background-color: black;
  padding: 1rem;
}
```

### Capitalization

```js
/* bad */
color: #E5E5E5;

/* good */
color: #e5e5e5;
```

## Styling JavaScript code

<!-- https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/JavaScript -->

### Component import

Do not add language mode in import.

```js
// bad
import componentName from 'component-name.vue';

// good
import componentName from 'component-name';
```

### Component naming

```js
import componentName from 'component-name'; // use camelCase in import

export default {
  components: {
    componentName, // use camelCase
  },
};
```

### Variables

```js
export default {
  data: () => ({
    varName: null, // use camelCase
  }),
};
```

## Styling Vue code

On this project use [vue style guide](https://v2.vuejs.org/v2/style-guide/) as a code formatter to keep the code style consistent.

> **Note**  
> There are a few additional rules that you should pay special attention to:

- Be sure to specify the `key=""` if `v-for` was written above:

```html
<!-- bad -->
<div v-for="">@content</div>

<!-- good -->
<div v-for="" :key="">@content</div>
```

- Don't forget to specify REQUIRED values in props:

```html
<!-- bad -->
<script>
  export default {
    props: {
      propsName: {
        Type: String, // Type is capitalized and no default specified
      },
    },
  },
</script>

<!-- good -->
<script>
  export default {
    props: {
      propsName: {
        type: String,
        default: '',
      },
    },
  },
</script>
```

- We write props in the component through `kebab-case`, not through PascalCase || camelCase:

```html
<script>
  export default {
    data: () => ({
      newProps: '',
    }),
  },
</script>

<!-- bad -->
<template>
  <my-component :newProps="data" />
</template>

<!-- good -->
<template>
  <my-component :new-props="data" />
</template>
```
