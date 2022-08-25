Next we need to start writing native code.  
Native modules allow you to hook in the OS, call functions, produce events where the native os reports back to the app, etc.
  
We will work on `native-modules-native-code` branch.  
  
[https://reactnative.dev/docs/native-modules-intro](Doc Links)  
  
Native code needs to go through a react native provided construct to communicate across the react-native -> native bridge.  
  
Let's start with android.  
  
Most of this is boilerplate but we still need to wire it up regardless.  
Going through our folders we are looking at `/android/app/src/main/java/com/nativemodules`
  
Our entry point into a native module in android is a sort of entry point class that looks as the following  
```
package com.nativemodules
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.bridge.ReactContext
import com.facebook.react.bridge.ReactContextBaseJavaModule
import com.facebook.react.bridge.ReactMethod

class ComputeModule(
  reactContext: ReactApplicationContext
) : ReactContextBaseJavaModule(reactContext) {
  override fun getName() = "ComputeModule" 
}
```

This is our boilerplate which sets up the module with a name.  
  
In order to add function entry points we create methods and annotate them with `@ReactMethod`
`@ReactMethod fun computeTimes2(count: int, callback: Callback) = callback.invoke(count * 2)`
Our example here is pretty simple but this class can call into other classes, hit native apis, call into more native code, etc.  
  
Something unique here is that we can't return values from these methods.  All of these are async so we need to leverage callbacks to communicate back across the bridge.
  
Once we have a module created we need to wire it up to a package  
```
package com.nativemodules;

import android.view.View
import com.facebook.react.ReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.uimanager.ReactShadowNode
import com.facebook.react.uimanager.ViewManager

class MyAppPackage : ReactPackage {
  override fun createViewManagers(
    reactContext: ReactApplicationContext
  ): MutableList<ViewManager<View, ReactShadowNode<*>>> = mutableListOf()

  override fun createNativeModules(
    reactContext: ReactApplicationContext
  ): MutableList<NativeModule> = listOf(ComputeModule(reactContext)).toMutableList()
}
```
A package here is just a collection of modules.  
  
Then we need to wire them into the app in the MainActivity file.  
```
        @Override
        protected List<ReactPackage> getPackages() {
          @SuppressWarnings("UnnecessaryLocalVariable")
          List<ReactPackage> packages = new PackageList(this).getPackages();
          // Packages that cannot be autolinked yet can be added manually here, for example:
          // packages.add(new MyReactNativePackage());
          packages.add(new MyAppPackage());
          return packages;
        }
```
Here we just add our package to the existing app package list and it is good to go.  
  
Next is to hook in iOS.  
  
In iOS we write our native modules in objective-C.  
  
Similarly we have a lot of boilerplate here.  
We create a header file called `ComputeModule.h`
```
//
//  ComputeModule.h
//  NativeModules
//
//  Created by Zachary Moore on 8/25/22.
//

#ifndef ComputeModule_h
#define ComputeModule_h
#import <React/RCTBridgeModule.h>
@interface ComputeModule : NSObject <RCTBridgeModule>
@end

#endif /* ComputeModule_h */
```

Similarly here we extend a react native concept.  
  
Next we go implement this header in `ComputeModule.m`
```
#import <Foundation/Foundation.h>
#import "ComputeModule.h"

@implementation ComputeModule

RCT_EXPORT_MODULE(ComputeModuleiOS)

@end
```

On iOS we leverage a bit more of Obj-C magic to register things without explicitly hooking them up.  
  
To add a method we use the `RCT_EXPORT_METHOD` Macro  
Similarly we need to leverage callbacks  
```
RCT_EXPORT_METHOD(compute: (NSNumber *)toCompute
                  callback:(RCTResponseSenderBlock)callback) {
  callback(@[@([toCompute floatValue] * 2)]);
}
```

This makes our whole file look like this
```
#import <Foundation/Foundation.h>
#import "ComputeModule.h"

@implementation ComputeModule

RCT_EXPORT_METHOD(compute: (NSNumber *)toCompute
                  callback:(RCTResponseSenderBlock)callback) {
  callback(@[@([toCompute floatValue] * 2)]);
}

RCT_EXPORT_MODULE(ComputeModuleiOS)

@end
```

And now we have code for ios and android native modules.
