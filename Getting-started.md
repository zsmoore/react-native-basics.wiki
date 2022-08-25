React as well as react native provides great ways to bootstrap an app very quickly.

There are 2 ways to create a react native app.
1. With expo
2. With react native CLI  

Expo is a collection of tools to remove a lot of the bootstrapping from the already lightweight cli.  
This approach is best for apps that will not need any native support.  I.e. connecting to phone microphone etc.  
Expo even allows you to boot up your app in the browser without a need for any emulators.

Apps that only need to fetch and display data should start with expo and we will too.

We will work on the `expo` branch for the final setup here.  

To get started we will use yarn for our tool and package manager.  
[Yarn](https://yarnpkg.com/) is a facebook created package manager which builds on concepts from [npm](https://www.npmjs.com/).  
We can think of them as very similar with yarn having an expanded feature set.  

To create our expo app we run
`yarn create expo-app FirstProject`

However, we want to use typescript in our project so we won't go with a basic template so we use
`yarn create expo-app --template`
  
This brings up
```
? Choose a template: › - Use arrow-keys. Return to submit.
❯   Blank - a minimal app as clean as an empty canvas
    Blank (TypeScript)
    Navigation (TypeScript)
    Blank (Bare)
```
We select the blank Typescript template and give a name
`? What is your app named? › first-project`

And we already have a project up.

Before looking at the code we can run
`yarn web`
To boot up the app in a browser  

In your terminal we will see that we have started up process which will hot reload our project based on changes to the source files as well as allow us to reload the app, debug the app, etc. 

The last thing to do is remove the git tracking from our sub project since expo boots up the app with git integrated.  
We do  
`cd first-project && rm -rf .git/` to do so.