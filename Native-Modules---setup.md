Now we will discuss what happens when you need to run a piece of native code.  
Remember this includes things like hooking into OS specific libraries or using native APIs.  
  
To do this we will make a new project using react-native-cli rather than expo.  
  
We will work on branch `native-module-setup` for this.  
  
Since we will be working more natively than expo there is a heavier setup.  
Follow directions [here](https://reactnative.dev/docs/environment-setup) to get all required dependents.  
  
To create our project we use npx and a typescript template.
`npx react-native init NativeModules --template react-native-template-typescript`  

Opening the project we see we now have some android and ios specific folders.  
  
We also see that we no longer have access to yarn web commands to run.  
This means we now need to run on emulators and devices without expo.

To run our app we can still use run android however, make sure you are hooked into android tools rather than just expo.  
You'll also see that running this command requires compilation rather than just a web bootup now.  
  
Once connected in we see a nice welcome to react native screen.  
  
Next let's talk about setting up native modules