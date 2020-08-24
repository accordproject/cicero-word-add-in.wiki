1. Refactor the boilerplate code and removed unnecessary packages.
1. Finish up [#1](https://github.com/accordproject/cicero-word-add-in/pull/1) by adding information about the project.
1. Add a feature for loading the add-in on startup - [#3](https://github.com/accordproject/cicero-word-add-in/pull/3).
1. Fix side loading of add-in on the web version of MS Word - [#5](https://github.com/accordproject/cicero-word-add-in/pull/5).
1. Shift to **Windows 10 (version: 1903)** and **Office version: 18.2005.1191.0** so that MS Word uses Microsoft edge to render the add-in. Earlier it was using Internet Explorer which doesn't understand ES6 features and therefore, Accord Project's packages couldn't be imported.