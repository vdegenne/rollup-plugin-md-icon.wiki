The plugin comes with 3 different transformers:

## `minifySymbolsLink(html: string)`:  
Takes in `html` and returns the html with the link `[id="symbols"]` reduced to only the icons you use in your code.

<br>

## `replaceSymbolsLink(html: string, replaceWith: string)`:  
Takes in `html` and replaces the link `[id="symbols"]` with the `replaceWith` string.

<br>

## `removeSymbolsLink(html: string)`:  
Returns `html` with link `[id="symbols"]` removed.