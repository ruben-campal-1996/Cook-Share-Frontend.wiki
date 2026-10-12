# Configuración Eslint

![ficheros a retocar](./static/images/eslint-config.png)

## eslint.config.js
```js
// @ts-check
const eslint = require('@eslint/js');
const { defineConfig } = require('eslint/config');
const tseslint = require('typescript-eslint');
const angular = require('angular-eslint');
const prettier = require('eslint-config-prettier');

module.exports = defineConfig([
  {
    files: ['**/*.ts'],
    extends: [
      eslint.configs.recommended,
      tseslint.configs.recommended,
      tseslint.configs.stylistic,
      angular.configs.tsRecommended,
    ],
    processor: angular.processInlineTemplates,
    rules: {
      '@angular-eslint/directive-selector': [
        'error',
        {
          type: 'attribute',
          prefix: 'app',
          style: 'camelCase',
        },
      ],
      '@angular-eslint/component-selector': [
        'error',
        {
          type: 'element',
          prefix: 'app',
          style: 'kebab-case',
        },
      ],
    },
  },
  {
    files: ['**/*.html'],
    extends: [angular.configs.templateRecommended, angular.configs.templateAccessibility],
    rules: {},
  },
  prettier,
]);

```

## Husky folder
Crear carpeta
```bash
npx husky init
```

### husky/pre-commit
```
npx lint-staged
```

## lint-staged.config.js

```js
export default {
  'src/**/*.ts': ['eslint --fix', 'prettier --write'],
  'src/**/*.html': ['eslint --fix', 'prettier --write'],
  'src/**/*.css': ['prettier --write'],
  'src/**/*.json': ['prettier --write']
};
```
![ejemplo eslint](./static/images/ejemplo-slint.png)
Gracias a esta configuración, verifico la integridad y limpieza de mi código. En caso de cualquier error, saltaría impidiendo el commit.

**NOTA:** El comando que usa ahora mismo para verificar la integridad del código es respecto a lo que está staged.