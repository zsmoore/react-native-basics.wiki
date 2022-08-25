Let's open up the code to see what's going on.

I recommend downloading [VSCode](https://code.visualstudio.com/) as its a great editor to do so.  
  
Opening up the folder, the main file we want to look at is `App.tsx`  
This is a typescript file powering our app at the moment.  It is pretty basic but let's take a look.  
  
```
import { StatusBar } from 'expo-status-bar';
import { StyleSheet, Text, View } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text>Open up App.tsx to start working on your app!</Text>
      <StatusBar style="auto" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});
```

We can see that we have a main App() function as well as a stylesheet const.

[React has 2 ways of building.](https://reactjs.org/docs/components-and-props.html#function-and-class-components)
1 - Using classes
2 - Using functions

Functions are the newest recommended way of using react so we will use these.  
We can see that our function looks slightly different from the one see in our react snippet earlier.  
```
class HelloMessage extends React.Component {
  render() {
    return <div>Hello {this.props.name}</div>;
  }
}
```

Rather than using divs and web concepts, react native has it's own component library such as `View` and `Text`.  
This also means that any react components are incompatible with react native.  If we want to use general JS/TS libraries we can but they need to not render using basic react or use concepts that do not translate to react native.  
This is also why we see react native specific libraries published.  
i.e. [react-native-calendar](https://www.npmjs.com/package/react-native-calendars)  
  
Let's look at our code.
`<View style={styles.container}>`
The first thing we see is a View container component.  
What we also see is that we pass in a prop into the component.  
Prop's can be though of as arguments into a component which can modify how it behaves.  
  
In this case we pass in styles, which is essentially css for our view.  
We can also see we use our syntax to access programmatic variables via `{}`.  

Next we see
`<Text>Open up App.tsx to start working on your app!</Text>`  

We pass in the text for the component to render.  
We can also similarly pass in props to text if desired such as  
`<Text numberOfLines={1}>Open up App.tsx to start working on your app!</Text>`  

Using the IDE we can look at these component's defined props
```
export interface TextProps extends TextPropsIOS, TextPropsAndroid, AccessibilityProps {
    /**
     * Specifies whether fonts should scale to respect Text Size accessibility settings.
     * The default is `true`.
     */
    allowFontScaling?: boolean | undefined;

    children?: React.ReactNode;
    ...
```  

We can modify the text here and see our hot reload take place.  
`<Text>Test</Text>`  
If we have our web server up and running, it will refresh and show the changes.  

Next let's create our first component.