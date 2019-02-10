### tsconfig.json

Relative paths are always relative to the config file they are in, so putting any
in tsconfig.base.json would not work for other projects.

Sample:

```json
{
    "extends": "./node_modules/yeanay-commons/base/tsconfig.base",

    "compilerOptions": {
        "rootDir": ".",
        "sourceRoot": ".",
        "outDir": "./lib"
    },
    "include": [
        "./src/**/*",
        "./*"
    ],
    "exclude": ["./src/**/__tests__/*"]
}
```
