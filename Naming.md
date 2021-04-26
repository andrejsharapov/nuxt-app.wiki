# Naming

## Files and Component

- Folders - _kebab-case_
- Files - _kebab-case.format_
- Components - _kebab-case_
- Variables - _camelCase_

example

```bash
|-- folder-name
|---- sub-folder-name
|------ component-name.format
|---- file-name.format
```

## Variables

```js
export default {
  data: () => ({
    varName: null,
  }),
}
```

## Import and HTML

```bash
<template>
  <history-back />
</template>

import componentName from 'component-name'

export default {
  components: {
    componentName,
  },
}
```
