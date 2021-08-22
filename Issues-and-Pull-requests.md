The following page contains the details of the issues created and pull requests made during the GSOC period 2021 for the project `CiceroMark<->OOXML`.

The issues and pull requests are a result of discussions done in meeting and working on those discussions.

## Issues
* [Transfomers](https://github.com/accordproject/markdown-transform/issues/397): Add the transformers for CiceroMark<->OOXML.
* [Testing Library-Mocha](https://github.com/accordproject/markdown-transform/issues/403): Change from `jest` to `mocha` in `markdown-docx`.
* [Formatter](https://github.com/accordproject/markdown-transform/issues/405): Setup a formatter configuration consistent with the current ESlint configuration.
* [Refactor](https://github.com/accordproject/markdown-transform/issues/407): Refactor the tests in `markdown-docx`.
* [Template Signature](https://github.com/accordproject/markdown-transform/issues/433): Need for a template identifier in the `ciceromark`.
* [Clause Styling](https://github.com/accordproject/markdown-transform/issues/434): Styling for the `clause`.
* [Remove Container Content Control](https://github.com/accordproject/markdown-transform/issues/439): Removal of the top level `w:sdt` tag.
* [Refactor Transformer CiceroMark<->OOXML](https://github.com/accordproject/markdown-transform/issues/451): Refactor the transformer written.

## Pull Requests
* [Basic Setup](https://github.com/accordproject/markdown-transform/pull/399): Class Definition and basic functions declaration.
* [Text and Emphasis Transformers](https://github.com/accordproject/markdown-transform/pull/401): Add text and emphasis transformers(CiceroMark<->OOXML).
* [Export Typo](https://github.com/accordproject/markdown-transform/pull/402): Require statement update.
* [Heading Transformer](https://github.com/accordproject/markdown-transform/pull/404): Add heading transformer(CiceroMark<->OOXML).
* [Mocha Testing](https://github.com/accordproject/markdown-transform/pull/406): Replace `jest` with `mocha` for testing in `markdown-docx`.
* [Refactor Tests](https://github.com/accordproject/markdown-transform/pull/408): Refactor the tests in `markdown-docx`.
* [Eslint Config Update](https://github.com/accordproject/markdown-transform/pull/409): Update the `ecmaVersion` to 2018.
* [Variable Transformer](https://github.com/accordproject/markdown-transform/pull/410): Add variable transformer(CiceroMark<->OOXML).
* [Counter-Api Variables](https://github.com/accordproject/markdown-transform/pull/411): Return counter containing frequency pf variables in CiceroMark JSON.
* [Remove Argument `ooxml`](https://github.com/accordproject/markdown-transform/pull/412): Remove Argument `ooxml` in `toOOXML()`
* [Softbreak Transformer](https://github.com/accordproject/markdown-transform/pull/413): Add softbreak transformer(CiceroMark<->OOXML)
* [Strong Transformer](https://github.com/accordproject/markdown-transform/pull/417): Add strong transformer(CiceroMark<->OOXML)
* [Rewrite transformer CiceroMark->OOXML](https://github.com/accordproject/markdown-transform/pull/418): Rewrite `CiceroMark->OOXML` transformer for handling nesting logic.
* [Rewrite transformer OOXML->CiceroMark](https://github.com/accordproject/markdown-transform/pull/421): Rewrite `OOXML->CiceroMark` transformer to keep it in sync with the newly written `CiceroMark->OOXML` transformer.
* [Add CiceroMark<->OOXML](https://github.com/accordproject/markdown-transform/pull/424): Add CiceroMark<->OOXML conversion in markdown- transform and in markdown-cli for markus-usage.
* [Merge class Methods](https://github.com/accordproject/markdown-transform/pull/425): Make the CiceroMark<->OOXML follow syntax similar to `markdown-html` and transform using class methods instead of using different classes.
* [Inline Code transformer](https://github.com/accordproject/markdown-transform/pull/426): Add transformer to convert `inline-code` nodes from CiceroMark<->OOXML.
* [Use DEFINED_NODES](https://github.com/accordproject/markdown-transform/pull/427): Declare the nodes transformed in a separate file and export from there.
* [Thematic Break Transfomer](https://github.com/accordproject/markdown-transform/pull/428): Add `thematic break` transformer for CiceroMark<->OOXML
* [Remove return variable frequency api](https://github.com/accordproject/markdown-transform/pull/429): Refactor code and remove the counter for variables.
* [Codeblock transformer](https://github.com/accordproject/markdown-transform/pull/430): Add transformer for `codeblock` converting CiceroMark<->OOXML.
* [Clause transformer](https://github.com/accordproject/markdown-transform/pull/432): Add `clause` transformer.
* [Link Transformer](https://github.com/accordproject/markdown-transform/pull/436): CiceroMark<->OOXML transformer for `link` node.
* [Optional Transfomer](https://github.com/accordproject/markdown-transform/pull/441): Add transformation logic for `optional` nodes.
* [Conditional Transformer](https://github.com/accordproject/markdown-transform/pull/453): Transformation logic CiceroMark<->OOXML for `conditional` nodes.
* [Formula Transformer](https://github.com/accordproject/markdown-transform/pull/454): Transforms `formula` nodes from CiceroMark<->OOXML. (Currenly open as of August 22, 23:10 IST)
