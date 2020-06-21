- Since loading a single template from https://templates.accordproject.org/ was not working on the desktop version of MS Word (find more details on [this thread](https://accord-project.slack.com/archives/C013P8W7RB3/p1592312614001400)), the community decided to load compiled archives as a workaround.

- Experiment with [Content Controls](https://docs.microsoft.com/en-us/javascript/api/word/word.contentcontrol?view=word-js-preview) to "map" the data to the contract variables. A basic prototype is as follows:
![Content controls](https://i.ibb.co/b37R7tJ/content-control.gif)

- Some features weren't available with the version of the Office API we were using (i.e. [1.1](https://docs.microsoft.com/en-us/office/dev/add-ins/reference/requirement-sets/word-api-1-1-requirement-set)). Upgraded that to - [beta version](https://docs.microsoft.com/en-us/office/dev/add-ins/reference/requirement-sets/word-preview-apis).

- Enable IntelliSense for the methods/properties of Office/MS Word APIs.

