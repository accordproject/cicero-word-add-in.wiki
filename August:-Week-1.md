- Add a feature to upload one's own custom template. [#19](https://github.com/accordproject/cicero-word-add-in/pull/19)

- Render lists by converting the whole segment to OOXML. [#18](https://github.com/accordproject/cicero-word-add-in/pull/18)

- Make project compatible with the latest Cicero release (version: `0.21.0`) [#20](https://github.com/accordproject/cicero-word-add-in/pull/20)

- Start working on saving templates in [`CustomXmlPart`](https://docs.microsoft.com/en-us/javascript/api/office/office.customxmlparts?view=word-js-preview). This will allow us to: [#21](https://github.com/accordproject/cicero-word-add-in/pull/21)
    1. Reattach event listeners to content controls (contract variables) so that they can be retained if the document is shared.
    2. Parse the document to stay consistent with the template.