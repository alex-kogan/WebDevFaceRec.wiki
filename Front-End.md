# Front End

## Notes
* A react app is build on JS and returns an **HTML** block of code
  * In the HTML block, wrapping code in `{ }` will result in interpreting it as **Java Script**
* This means that components should return HTML code in the same manner
* Components with no state _can_ be created as pure functions
  * States are needed when a component interacts with other elements i.e. changes something in the page **(to be verified)**
* Export at the end of a component so it can be imported where needed
* When importing actual file name should be mentioned
  * `'./'` means current folder