# VS Code Setup

We recommend to use VS Code for the project, as it is very flexible and will work for both backend and frontend. It also has a variety of plugins that will assist in the developing of the project.

## Recommended Extensions

### Linting and Syntax Highlighting

We highly recommend you use these plugins, as we'll be using linters for Python and JS to encourage good programming practices, and the Django extension provides better support for Django.

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django)
- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

### Appearance

You might want to consider using these, as they improve the look and feel of VS Code and add some assistance.
- [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)
- [Material Theme](https://marketplace.visualstudio.com/items?itemName=Equinusocio.vsc-material-theme)
- [Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces)
- [Settings Sync](https://marketplace.visualstudio.com/items?itemName=Shan.code-settings-sync)

## Recommended Settings

### Automatically Running the Django Server
Make sure you've created a python virtual environment (see the main README of the project), and set it your project's python interpreter by pressing Ctrl+Shift+P and selecting "Python: Select Interpreter", then selecting your virtual environment (it should be in the current folder, and the name should contain "venv"). Then, add this to `.vscode/launch.json` (or create if it doesn't exist).:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Django",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}\\autoscheduler\\manage.py",
            "args": [
                "runserver",
                "--noreload"
            ],
            "django": true
        }
    ]
}
```
Pressing `F5` will automatically run the Django server. This also will allow you to set breakpoints and step through the program with a debugger.

To automatically lint your JavaScript and TypeScript code, create a file in the `.vscode` directory called `settings.json`, just like you did for `launch.json`. Populate it with the code below:
```
module.exports = {
  env: {
    es6: true,
    node: true,
  },
  extends: [
    'airbnb',
  ],
  globals: {
    Atomics: 'readonly',
    SharedArrayBuffer: 'readonly',
  },
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 2018,
    sourceType: 'module',
  },
  plugins: [
    'react',
    '@typescript-eslint',
    'import',
  ],
  rules: {
    "import/no-extraneous-dependencies": "off",
    "react/jsx-filename-extension": [1, {"extensions": [".jsx", ".tsx"]}],
  },
  globals: {
    "document": false
  },
  settings: {
    "import/parsers": {
      "@typescript-eslint/parser": [".ts", ".tsx"],
    },
    "import/resolver": {
      "typescript": {
        "alwaysTryTypes": true
      }
    }
  },
};
```
Now, VSCode will automatically lint your code whenever you save a file. It will also automatically fix small issues like indentation.