
# Dependencias de desarrollo adicionales

Estas dependencias complementan el entorno de desarrollo del proyecto Angular, proporcionando herramientas de análisis estático, formato de código, configuración de entorno y automatización de tareas Git.

- `@eslint/js`: Configuración oficial de reglas recomendadas de ESLint para JavaScript.
- `@ngx-env/builder`: Herramienta para gestionar variables de entorno en aplicaciones Angular mediante un builder compatible con Angular CLI.
- `angular-eslint`: Integración de ESLint con Angular para analizar componentes, plantillas y código TypeScript.
- `eslint`: Analiza el código fuente para detectar errores, malas prácticas y problemas de consistencia.
- `eslint-config-prettier`: Desactiva reglas de ESLint que entran en conflicto con Prettier.
- `husky`: Permite ejecutar scripts automáticamente mediante hooks de Git, por ejemplo antes de un commit.
- `lint-staged`: Ejecuta tareas de linting y formato únicamente sobre los archivos preparados para el commit.
- `typescript-eslint`: Integra TypeScript con ESLint mediante un parser y reglas específicas para este lenguaje.

## Instalación

```bash
npm install -D @eslint/js @ngx-env/builder angular-eslint eslint eslint-config-prettier husky lint-staged typescript-eslint
```

## Consideraciones

- **ESLint y TypeScript ESLint:** requieren configuración para definir las reglas de análisis del proyecto.
- **Angular ESLint:** debe configurarse para analizar correctamente los componentes y las plantillas Angular.
- **Prettier:** `eslint-config-prettier` evita conflictos de reglas, pero no instala Prettier; el proyecto ya dispone de él.
- **Husky y lint-staged:** necesitan configuración adicional para ejecutar tareas automáticamente al realizar commits.
- **@ngx-env/builder:** requiere configuración en el proyecto Angular para utilizar sus funcionalidades.
