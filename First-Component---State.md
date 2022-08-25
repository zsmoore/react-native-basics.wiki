Next we will discuss how to make components stateful.  

For this we will use the branch `expo-component-state`.  

We now move into more reacty land.  Where we need to learn about [react hooks](https://reactjs.org/docs/hooks-intro.html) to add more advanced functionality.
  
The main hook we want to look at is the useState hook.  

useState allows us to maintain state and optimize how our component re-renders.  
Our components only re-render when it is deemed necessary, mostly only when state changes.
If we reference data from the UI portion of our code without using props or state we could be re-rendering unnecessarily.  
  
Let's expand our onClick functionality to count the number of button presses the user has performed when there is no onClick passed in.

To do this we first need to initialize state for component, specifically a count.
`const [count, setCount] = useState(0);`
Here our state function takes in an initializer, and spits out a variable for us to use as well as one for us to set with.
These variables are tracked by the framework carefully and we should not reference or modify state in any other way.  
  
Lets create a function that will increase our state by one whenever it is called, using these variables.  
We can create a simple function inline to do so.  
`onPress={props.onClick != null ? props.onClick : () => {setCount(count + 1)}}`  
  
Next, we need to do something with this count.  
We can do so using the effect hook react provides.  
Effect hooks allow you to listen, and react to a piece of state.  
  
The effect hook takes in a function as well as a list of dependent state variables.  
This similarly is used by the framework to minimize re-renders.  
  
Let's log each time our count is updated.  
```
useEffect(() => {
    console.log(`${count}`);
  }, [count]);
```

This will be called each time the count is changed and log our count.  
  
We can `yarn web`, open dev tools and see the change.  
  
Now this isn't very helpful since we don't show the console to the user.  
Let's leverage the state and effect hooks to have our button show how many times the user has clicked the button.  
  
We can add some more state
`const [buttonCountText, setButtonCountText] = useState(`I was pressed ${count} times`);`

And update our effect hook to modify this state  
`setButtonCountText(`I was pressed ${count} times!`);`  
  
And then update our UI return to consumer this state 
`title={props.buttonText + buttonCountText}`  

Now our entire file is as follows
```
import { Button as ReactButton } from "react-native"
import { useState, useEffect } from "react"

interface ButtonProps {
  buttonText: string
  onClick?: () => void
}

export default function Button(props: ButtonProps) {
  const [count, setCount] = useState(0);
  const [buttonCountText, setButtonCountText] = useState(`I was pressed ${count} times`);
  useEffect(() => {
    setButtonCountText(`I was pressed ${count} times!`);
  }, [count]);

  return (
    <ReactButton 
     title={props.buttonText + buttonCountText}
     onPress={props.onClick != null ? props.onClick : () => {setCount(count + 1)}}/>
  )
}
```

And just like that we have our very first stateful component!
