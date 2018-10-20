1. Configuration similarly to [pandoc's configuration](http://pandoc.org/README.html#pandocs-markdown)
2. Support three main markdown flavors:
    1.  `commonmark`
    2.  `markdown_github`
    3.  `markdown_pandoc`
3. [Smart punctuation][smart-punctuation] should be configurable.
4. Support the following extensions:
    * checkboxes: https://www.npmjs.com/package/markdown-it-checkbox
    * emoji: https://www.npmjs.com/package/markdown-it-emoji
    * Optional:
        * https://www.npmjs.com/package/markdown-it-toc
        * https://www.npmjs.com/package/markdown-it-smartarrows
        * https://www.npmjs.com/package/markdown-it-abbr


Topic | Pandoc Feature | importance | markdown-it support
----- | -------------- | ---------- | -------------------
Headers | [blank_before_header][] | low | yes
Headers | [header_attributes][]  | low  | [plugin?](https://www.npmjs.com/package/markdown-it-attrs)
Headers | [auto_identifiers][]  | low  | [plugin?](https://www.npmjs.com/package/markdown-it-named-headers)
Headers | [implicit_header_references] | low | ???
Images  | [implicit_figures] | | [plugin](https://github.com/arve0/markdown-it-implicit-figures)
Blockquote | [blank_before_blockquote] | low | no support
Code | [fenced_code_blocks] | high | built in
Code | [backtick_code_blocks] | high | built in
Code | [fenced_code_attributes] | medium | built in^1, [plugin?](https://www.npmjs.com/package/markdown-it-attrs)
Code | [inline_code_attributes] | medium | no support
Line blocks | [line_blocks] | medium | ???
Lists | [fancy_lists] | medium | ???
Lists | [startnum] | medium | built in
Lists | [definition_lists] | medium | [plugin][npm_deflist]
Lists | [example_lists] | medium | ???
Tables | [table_cpations] | medium | ???
Tables | [simple_tables] | medium | ???
Tables | [multiline_tables] | medium | ???
Tables | [grid_tables] | medium | ???
Tables | [pipe_tables] | high | built in
Metadata | [pandoc_title_block] | low | ???
Metadata | [yaml_metadata_block] | low | Plugins: [js-yaml-front-matter](https://github.com/dworthen/js-yaml-front-matter/)
Escapes | [all_symbols_escapable] | medium | built in
Emphasis | [intraword_underscores] | high | built in
Emphasis | [strikeout] | high | built in
Emphasis | [superscript], [subscript] | high | Plugins: [npm_sup], [npm_sub]
Math | [tex_math_dollars] | high | [plugin](https://www.npmjs.com/package/markdown-it-math)
Math | [latex_macros] | medium | ???
Raw HTML | [raw_html] | high | built in
Raw HTML | [markdown_in_html_blocks] | high | built in^2
Links | [shortcut_reference_links] | medium | built in
Footnotes | [footnotes] | high | [plugin][npm_footnote]
Footnotes | [inline_notes] | high | [plugin][npm_footnote]
Citations | [citations] | medium | ???
Divs      | [fenced_divs] | high | [plugin](https://github.com/markdown-it/markdown-it-container/issues/23#issuecomment-389160929)
Spans     | [bracketed_spans] | high | [???](https://github.com/pnewell/markdown-it-span/issues/2)

For a list of plugins that are officially recommended by `markdown-it`, see [markdown-it#syntax-extensions](https://github.com/markdown-it/markdown-it#syntax-extensions).

^1: markdown-it does not support complex fenced code attributes like  `{#mycode .haskell .numberLines startFrom="100"}`, only simple `haskell`

^2: There needs to be a new line between html and markdown content, for more information see text below http://spec.commonmark.org/0.21/#example-139

[npm_sup]: https://www.npmjs.com/package/markdown-it-sup
[npm_sub]: https://www.npmjs.com/package/markdown-it-sub
[npm_deflist]: https://www.npmjs.com/package/markdown-it-deflist
[npm_footnote]: https://www.npmjs.com/package/markdown-it-footnote

[blank_before_header]: http://pandoc.org/README.html#extension-blank_before_header
[smart-punctuation]: http://pandoc.org/README.html#smart-punctuation
[header_attributes]: http://pandoc.org/README.html#extension-header_attributes
[auto_identifiers]: http://pandoc.org/README.html#extension-auto_identifiers
[implicit_header_references]: http://pandoc.org/README.html#extension-implicit_header_references
[implicit_figures]: http://pandoc.org/MANUAL.html#extension-implicit_figures
[blank_before_blockquote]: http://pandoc.org/README.html#extension-blank_before_blockquote
[fenced_code_blocks]: http://pandoc.org/README.html#extension-fenced_code_blocks
[backtick_code_blocks]: http://pandoc.org/README.html#extension-backtick_code_blocks
[fenced_code_attributes]: http://pandoc.org/README.html#extension-fenced_code_attributes
[fenced_divs]: http://pandoc.org/MANUAL.html#extension-fenced_divs
[bracketed_spans]: http://pandoc.org/MANUAL.html#extension-bracketed_spans
[inline_code_attributes]: http://pandoc.org/README.html#extension-inline_code_attributes
[line_blocks]: http://pandoc.org/README.html#extension-line_blocks
[fancy_lists]: http://pandoc.org/README.html#extension-fancy_lists
[startnum]: http://pandoc.org/README.html#extension-startnum
[definition_lists]: http://pandoc.org/README.html#extension-definition_lists
[example_lists]: http://pandoc.org/README.html#extension-example_lists
[table_cpations]: http://pandoc.org/README.html#extension-table_cpations
[simple_tables]: http://pandoc.org/README.html#extension-simple_tables
[multiline_tables]: http://pandoc.org/README.html#extension-multiline_tables
[grid_tables]: http://pandoc.org/README.html#extension-grid_tables
[pipe_tables]: http://pandoc.org/README.html#extension-pipe_tables
[pandoc_title_block]: http://pandoc.org/README.html#extension-pandoc_title_block
[yaml_metadata_block]: http://pandoc.org/README.html#extension-yaml_metadata_block
[all_symbols_escapable]: http://pandoc.org/README.html#extension-all_symbols_escapable
[intraword_underscores]: http://pandoc.org/README.html#extension-intraword_underscores
[strikeout]: http://pandoc.org/README.html#extension-strikeout
[superscript]: http://pandoc.org/README.html#extension-superscript
[subscript]: http://pandoc.org/README.html#extension-subscript
[tex_math_dollars]: http://pandoc.org/README.html#extension-tex_math_dollars
[latex_macros]: http://pandoc.org/README.html#extension-latex_macros
[raw_html]: http://pandoc.org/README.html#extension-raw_html
[markdown_in_html_blocks]: http://pandoc.org/README.html#extension-markdown_in_html_blocks
[shortcut_reference_links]: http://pandoc.org/README.html#extension-shortcut_reference_links
[footnotes]: http://pandoc.org/README.html#extension-footnotes
[inline_notes]: http://pandoc.org/README.html#extension-inline_notes
[citations]: http://pandoc.org/README.html#extension-citations