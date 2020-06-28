- Loop over the parsed sample data from the text to mark variables. [65d00d5](https://github.com/accordproject/cicero-word-add-in/commit/65d00d5fd65dc00d178e0de3b69f351bb93c372f)
- Render the sample text by recursively going over the nodes in `CiceroMark`. [2b31f7f](https://github.com/accordproject/cicero-word-add-in/commit/2b31f7f13f048f86a85e04a9e98d0a9f88d5557a). Use the following map to identify entities of the document.
```js
const definedNodes = {
  computedVariable: 'org.accordproject.ciceromark.ComputedVariable',
  heading: 'org.accordproject.commonmark.Heading',
  item: 'org.accordproject.commonmark.Item',
  list: 'org.accordproject.commonmark.List',
  listVariable: 'org.accordproject.ciceromark.ListVariable',
  paragraph: 'org.accordproject.commonmark.Paragraph',
  softbreak: 'org.accordproject.commonmark.Softbreak',
  text: 'org.accordproject.commonmark.Text',
  variable: 'org.accordproject.ciceromark.Variable',
};
```
- Attach the event listener to capture whenever the value of a variable is changed. The way it is done needs some investigation because it is attached recursively since this was the only way we could achieve consistent results. [d682b0c](https://github.com/accordproject/cicero-word-add-in/commit/d682b0ccdd0eb84ae5f48a85a8f622f5de6ee248)

- A prototype of this week's changes:

![prototype](https://i.ibb.co/xHgpdcw/prototype.gif)
