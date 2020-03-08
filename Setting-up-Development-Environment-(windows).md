### _**Welcome to the dengue-stop wiki for windows !**_


# Installation
1. Setup react native environment

2. Clone repository to your developing environment

   `git clone https://github.com/scorelab/dengue-stop.git`

3. Run this command in side the project folder to install node modules

   `npm install`

4. Run the react native android project by following command after opening your android emulator or setting up your android device.


   `react-native run-android`

## **Tip :**

1. If your android SDK is not in the default location, please follow below steps.

   * Go to your repository's android folder.
   * Create a new file named **local.properties**
   * Open that file and add your android SDK path into it.

      Ex : `sdk.dir=D:\\SDKs\\AndroidSDK`

2. If you are getting error called **"unable to load scripts from assets** follow these steps."

   * Got to the android directory of the project & execute below command.

     `gradlew.bat clean`
   * You will get **index.android.js** and **index.ios.js** files.
   * Go to the root directory and execute below command.

     `react-native bundle --platform android --dev false --entry-file index.android.js --bundle-output 
     android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res`
   * You will able to execute/load the application now.







