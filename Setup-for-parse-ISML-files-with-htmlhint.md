**ISML** files can be parsed with the [`htmlhint`](https://github.com/htmlhint/HTMLHint) tool.

***


In atom, errors can be viewed via UI with the [`linter`](https://github.com/steelbrain/linter) extension. <br> Just simply install the package and in turn the official extension to support the `htmlhint` tool.

## Install extensions

**via CLI**:
-  `$ apm install linter`
-  `$ apm install linter-ui-default`
-  `$ apm install linter-htmlhint`

**via Atom UI**:
1.  in Settings View using <kbd>Cmd+</kbd> on macOS or <kbd>Ctrl+</kbd>, on other platforms
2.  Click the Install tab on the left side
3.  Enter `linter-htmlhint` in the search box and press <kbd>Enter</kbd> 

## Settings

Once the above packages are installed, the following [`linter-htmlhint`](https://github.com/AtomLinter/linter-htmlhint) package configuration is required:

![Hero settings htlhint](https://user-images.githubusercontent.com/15775323/71942332-222a5100-31bd-11ea-8b46-4f8d178fb4ec.png)

## File Options

Setup for `.htmlhintrc` file in SFCC environment.

```json
{
    "alt-require": true,
    "attr-lowercase": false,
    "attr-no-duplication": true,
    "attr-unsafe-chars": true,
    "attr-value-double-quotes": true,
    "attr-value-not-empty": false,
    "doctype-first": false,
    "doctype-html5": true,
    "href-abs-or-rel": false,
    "id-class-ad-disabled": true,
    "id-class-value": false,
    "id-unique": true,
    "inline-script-disabled": false,
    "inline-style-disabled": false,
    "space-tab-mixed-disabled": "space",
    "spec-char-escape": false,
    "src-not-empty": true,
    "style-disabled": false,
    "tag-pair": false,
    "tagname-lowercase": true,
    "title-require": false
}
```
