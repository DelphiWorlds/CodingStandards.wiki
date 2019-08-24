## Package management
Use npm, but use [yarn](https://yarnpkg.com) if possible because of the speed and performance improvements.

## Code style
[Standard](https://standardjs.com/) style is used for all code. Here are the most relevant rules:
* **2 spaces** - for indentation
* **Single quotes for strings** – except to avoid escaping
* **No unused variables** – this one catches tons of bugs!
* **No semicolons** – It's fine. Really!
* Never start a line with `(`, `[`, or `
  * This is the only gotcha with omitting semicolons – automatically checked for you!
  * More details
* **Space after keywords** `if (condition) { ... }`
* **Space after function name** `function name (arg) { ... }`
* Always use `===` instead of `==` – but `obj == null` is allowed to check `null || undefined`.
* Always handle the node.js `err` function parameter
* Always prefix browser globals with `window` – except `document` and `navigator` are okay
* Prevents accidental use of poorly-named browser globals like `open`, `length`, `event`, and `name`.

"Standard" plugins for your IDE can easily be found.

### Additional Style guide
Follow [AirBnB's comprehensive coding styleguide](https://github.com/airbnb/javascript) for best practices. We do not lint against this ruleset.

## Resources
* [Array iteration methods summarized](https://gist.github.com/mrmartineau/9e39954c0afe02f53b4c0c7814bc601b) - very useful resource
* [ES2015/ES6 `import`/`export` syntax](https://stackoverflow.com/a/34842087/91359)
* [DevHints](https://devhints.io/) - cheatsheets for many web technologies


