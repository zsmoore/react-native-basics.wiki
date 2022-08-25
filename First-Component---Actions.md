Next we will start adding actions to our button component.  
  
This time we will be working on `expo-component-action`.  
  
A pattern we can do in react native is passing in functions as props.  
Let's use this to make an alert show up whenever our button is clicked.  
  
First we add a function prop to our Button props.
```
interface ButtonProps {
  buttonText: string
  onClick: () => void
}
```

Then we pass this function to the `onPress` of the `ReactButton`
`<ReactButton title={props.buttonText} onPress={props.onClick}/>`

Easy as that we hook up a click listener.  

To call this we go back to the app and let's do a simple Alert.
`<Button buttonText='Click me' onClick={() => Alert.alert("Pressed")}/>`

Now when we hot reload we can click on our button and see the alert. 

For this to work we need to run on an actual device as alerts do not work on web.  

We can run `yarn android` or `yarn ios` with a device connected.  
Alternatively you can use expo go on your own device, and scan the QR code in the terminal to display your app, without having to boot up emulators or install the app fully. 
This also has hot reload!

Let's say however, we don't want everyone to provide us an onClick as required.  
We can go back to our props type and make this an optional parameter and then default in our impl as so.  

```
interface ButtonProps {
  buttonText: string
  onClick?: () => void
}
```

```
<ReactButton title={props.buttonText} onPress={props.onClick != null ? props.onClick : () => {}}/>
```

This way our component can be shared and use cases can choose what to pass in.  
  

Next we can look at how we add state!