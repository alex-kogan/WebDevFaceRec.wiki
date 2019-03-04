# Front End
* there is code redundancy here in particular in the link navigation, TBD if to be corrected (3/3/2019)

## Notes
* A react app is build on JS and returns an **HTML** block of code
  * In the HTML block, wrapping code in `{ }` will result in interpreting it as **Java Script**
* This means that components should return HTML code in the same manner
* Components with no state _can_ be created as pure functions
  * States are needed when a component is update-able or receives information externally  
* Export at the end of a component so it can be imported where needed
* When importing actual file name should be mentioned
  * `'./'` means current folder


## Redux
* `this.props` holds both the state and the dispatchers of the App
* The action can receive an input based on the event triggered, it passes the type of action and the "payload" to the reducer
* The reducer updates the state based on the action preformed
* The dispatcher runs the actions triggered by different parts (tags) in the app (functions passed via props).
* Thunk detects when we try to dispatch a function and then passes to that function the dispatcher, one could also use the getState function if access to other states is required
* Both state and dispatcher are handled in the store. Containers have access to the store whereas components are simpler mostly visuals parts. Some are hybrid e.g. when they have an internal “state”
* The ImageLinkForm component receives the function to run on change of its `<input>` tag
  * `const ImageLinkForm = (`**{inputChange}**`) => {
      return (
        <div>
          <input className='f4 pa2 w-70 center' type='text' `**onChange={inputChange}**`/>
          <button className='f4 w-30 grow link ph3 pv2 dib white bg-light-purple'>Detect</button>
        </div>
      );
    }`
* When passing a "simple" function that has a parameter to a component, in the component once must access it via `{() => function(parameter)}`
* Container/ Component conventions can be found [here](https://redux.js.org/basics/usage-with-react) and code example from Redux [here](https://github.com/reduxjs/redux/tree/master/examples/todos) 