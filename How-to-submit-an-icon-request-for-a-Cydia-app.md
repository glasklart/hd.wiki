If you want to make an issue for a Cydia app, you need to add this information to the [new issue](https://github.com/glasklart/hd/issues/new):
```
**App Name:** 
**Bundle ID:** 
**Version:** 
**iTunes ID:** none (Cydia app)
**Original Artwork:**
<img src="###PLEASE FILL THIS OUT###" width="180" height="180" />
**Accepted Artwork:**
\#\#\# THIS IS FOR GLASKLART MAINTAINERS DO NOT MODIFY THIS LINE OR WRITE BELOW IT.
CONTRIBUTIONS AND COMMENTS SHOULD BE IN A SEPARATE COMMENT. \#\#\#
```

     **App Name:** 
     **Bundle ID:** 
     **Version:** 
     **iTunes ID:** none (Cydia app)
     **Original Artwork:**
     <img src="###PLEASE FILL THIS OUT###" width="180" height="180" />
     **Accepted Artwork:**
     \#\#\# THIS IS FOR GLASKLART MAINTAINERS DO NOT MODIFY THIS LINE OR WRITE BELOW IT. CONTRIBUTIONS AND COMMENTS SHOULD BE IN A SEPARATE COMMENT. \#\#\#
To find the needed information, you can use [AppInfo](http://cydia.saurik.com/package/com.mileskabal.appinfo/) from Cydia.

Open AppInfo and choose the app you're requesting an icon for.  Example:

![img_3441 - copy](https://cloud.githubusercontent.com/assets/3090247/10035410/60b549c6-615f-11e5-9b38-736d20bf936d.PNG)

Locate the line that says `Id`.  That is the Bundle ID and it will be used in the
next step.

Please provide the highest resolution artwork you can find, this will make it a lot easier to make a nice Glasklart icon.

### How to manually find out the right Bundle ID?
Sometimes - we don't know why - AppInfo is showing the wrong Bundle ID. In this case, you have to find out the right Bundle ID "by hand".

The first step is always to connect your jailbroken device to you computer. For the following example, we are using Windows - but the steps are nearly the same for OSX.

If you have connected your device to your computer use a file manager for iOS devices like [iFunbox](http://www.i-funbox.com/) or [iPhoneBrowser](https://code.google.com/p/iphonebrowser/). There are many more Programs out there, a simple Google search should do the trick.

In this example, we are searching the Bundle ID for "Winterboard" with iFunbox. With your device connected, start iFunbox and click on iFunbox Classic in the left top of the program window. You should see something like this:

![aufnahme1](https://cloud.githubusercontent.com/assets/2068130/4565037/797e9bd4-4f1c-11e4-9519-451652804b61.png)

Now we take a closer look into the folders `User Applications`and `System Applications`. In this example we find a folder named `WinterBoard` in the `System Applications` folder - this must be the right one! Open this folder and you see this:

![aufnahme2](https://cloud.githubusercontent.com/assets/2068130/4565101/faab53f0-4f1c-11e4-9119-1f24f5f0f9c3.png)

You see a file that is called `Info.plist` - save this file to your computer and open it with a plist editor or with you favorite text editor - you see something like this:

![aufnahme3](https://cloud.githubusercontent.com/assets/2068130/4565178/8d5203c0-4f1d-11e4-8f1c-9606635fdea3.png)

Now search for the key `CFBundleIdentifier` and voila, the entry is `com.saurik.WinterBoard`. This is the Bundle ID that needs to be filled out when you request a Cydia icon.
