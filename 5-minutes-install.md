# 5 minutes install

These are the instructions for how to build a SchedJoules calendar store app within 5 minutes. This tutorial is meant for Android Studio.  The following commands assume that your SchedJoules workspace is located in `~/SchedJoules`.

# Before you start the clock

Before you begin please make sure you've

* properly set up Android Studio,
* received your SchedJoules API Token,
* found your Play Store license key.

Also make sure you have a working internet connection.

# Step 1: Clone the SDK

First, clone the SchedJoules Android SDK and all submodules into your workspace. The clone URL is `https://github.com/schedjoules/Android-SDK.git`.

### On the command line

Just go to your workspace and clone the repository. Don't forget to update the submodules as well.

```
cd
mkdir SchedJoules
cd SchedJoules
git clone https://github.com/schedjoules/Android-SDK.git
cd Android-SDK
git submodule init
git submodule update
```

# Step 2: Android Studio import

In Android Studio select `Import project (Eclipse ADT, Gradle, etc.)`:

![alt text](https://raw.githubusercontent.com/TobiasRe/Android-SDK/master/5-minutes-install/as-import1.png "In Android Studio select Import project.")

Browse the SchedJoules `Android-SDK` folder and import. 

![alt text](https://raw.githubusercontent.com/TobiasRe/Android-SDK/master/5-minutes-install/as-import2.png "Browse the SchedJoules Android-SDK folder.")

Allow Gradle to configure the project settings:

![alt text](https://raw.githubusercontent.com/TobiasRe/Android-SDK/master/5-minutes-install/as-import3.png "Allow Gradle to configure the project settings.")

If Android Studio ask to change the language level, allow it.

![alt text](https://raw.githubusercontent.com/TobiasRe/Android-SDK/master/5-minutes-install/as-import4.png "Allow to change language level.")

Run the demo module. 

![alt text](https://raw.githubusercontent.com/TobiasRe/Android-SDK/master/5-minutes-install/as-import5.png "Run the demo module.")

# Step 2: Create your custom App

Now that the Demo App is running you are ready to create your own App with SchedJoules integration.
The easiest way is to create a new Android Module and copy the needed resources from the Demo Module.

## Create new Module

In Android Studio create a new Module: `File -> New Module`
Choose a Module name for your custom App and select a matching template.

## Copy files

From the demo app copy following files to your module:
* authenticator.xml
* syncadapter.xml
* schedjoules_constants.xml
* schedjoules_sdk.xml
* SecretProvider.java
* AndroidManifest.xml


# Step 3: Configure your App

After you created your App Module you need to configure a few things in order to get the SchedJoules functionality running.

## Set package name

Open the copied AndroidManifest.xml file and set your package name.
For example from `com.schedjoules.demo`to `com.yourcompany.customapp`

## Update SecretProvider

Open the SecretProvider.java file and set your `LICENSE_KEY`and `API_TOKEN`

# Congratulations

Congratulations, your SchedJoules calendar store app is now ready to run. Before you can publish it you still need to do a few things:


* properly obfuscate API Token and Play Store license key. These keys should not appear in plain text in your final build, so ensure you obfuscate them properly. Consider to use [DexGuard](http://www.saikoa.com/dexguard)
* upload In-App Products

