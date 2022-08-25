Our app is pretty simple right now.  
  
Let's add a simple button into the UI with a new component rather than inline.  

We will work on the `expo-component` branch for this.
  
We can create a new file called Button.tsx inside a lib folder.  

Let's start with something basic.
```
import { Text } from "react-native"

export default function Button() {
  return (
    <Text>Click</Text>
  )
}
```
  
And then we go back to our main App and pull it in like so.  
```
import Button  from './lib/Button';

export default function App() {
  return (
    <View style={styles.container}>
      <Button/>
```

What we do here in Button.tsx is export as default rather than a regular export.  
This means we can import and call it whatever, as there is only one default export for the file.  
We call our Button component in the return just like any other component and see it show up in our UI!  

This isn't very exciting however, so let's add some props to our component.  
Since we are using typescript we can give a clear contract on what our component expects.  
  
Back in Button let's create an interface and allow the caller to give us the text for the button.  
Let's also actually update the component to use a Button from react native.  
  

First we define our props.
```
interface ButtonProps {
  buttonText: string
}
```

Then we update our function to take in these props
`export default function Button(props: ButtonProps) {`

Then we use the props in the component, while also swapping the `Text` component out for a `Button`.  
Since our component is called button we alias the react-native one like so
`import { Button as ReactButton } from "react-native"`

Then we pass in the button title as a prop from our own props and now have a file that looks like so.  
```
import { Button as ReactButton } from "react-native"

interface ButtonProps {
  buttonText: string
}

export default function Button(props: ButtonProps) {
  return (
    <ReactButton title={props.buttonText}/>
  )
}
```

Going back to our app we update how we call our component like so
```
<Button buttonText='Click me'/>
```

We have now created a component with some props.  
Let's next make it more interactive.