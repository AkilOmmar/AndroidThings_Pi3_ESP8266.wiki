# WELCOME TO ANDROID THINGS ALONG WITH RASPBERRY PI 3

- 1 Overview of project
- 2 Setup Of Basics
	- 2.1 Installing Android Studio 
	- 2.2 Setup Raspberry Pi 3
	- 2.3 Creating the first android studio project
- 3 Creating the IOT Project 
	- 3.1 Proof Of Concepts
		- 3.1.1 Raspberry PI with Android Things POC (Push Button And Led) **(WIP)**
		- 3.1.2 ESP8266 POC **(WIP)**
- Annex

# 1. Overview of Project

The main objective of this project is to have the first overview over Android Things using Android Studio IDE in Windows 8.1 working along with Raspberry Pi 3, including a basic IOT Wifi connectivity using ESP8266 module to turn on/off a led

![IOT Basic Project](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/IOTBasicLearningProject.png)

The official android web page for [Android Things](https://developer.android.com/things/preview/index.html)

# 2. Setup Of Basics
## 2.1 Installing Android Studio

Download from [Developer Android](https://developer.android.com/studio/index.html)

## 2.2 Setup Raspberry Pi 3

- First we need to create a project in the Android Things Console targeting the Raspberry 3 in [Android Things Console](https://partner.android.com/things/console/)

![Android Things Console Pi3 Project](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidThingsConsole_Pi3Project.png)

- Then we need to click in **Create a Starter Build**
Using default populated data, just click in create build configuration

![Create Build Configuration](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/CreateBundle_EmptyBundle.png)

- Click in Download now and will start building , don't panic it may need a couple of minutes to finish, after finished a Zip file will be downloaded (Around 270 MB), and will have a name acording to your project including some Build Number, Date, etc. Example: *Raspberry Pi 3 with ESP8266_Raspberry Pi 3_0_OIR1.170720.017_userdebug_build.zip*

![Create Build Configuration](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/CreateBundle_BundleCreated_ReadyToDownload.png)

- This is the file you will need to load into your raspberry pi 3 micro sd card. In order to do this you will need to follow the instructions from raspberry pi webpage in [Installing Images Using Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

Basically you need to have Wind32DiskImager to prepare the microSD and flash in there the image you downloaded (Inside the zip file)

- After this you can insert the microSD into your Raspberry Pi 3 and turn it on. If everything went ok, you should see the Android Things Logo in the screen and the Pi will be ready to connect to it.

![Android Things Logo On Raspberry](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidThins_ImageOnRaspberryPi3.jpg)

- You need to connect a Ethernet cable to your raspberry pi so you can get the IP to connect in the screen. You can try a ping to see if the raspberry is reachable throught the network as expected.

![Android Things Ethernet IP On Raspberry](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidThings_Rapsberry_Ethernet_IP.jpg)

- After you have the ip you can connect to the raspsberry pi and configure the WiFi module to avoid the need of ethernet cable, so you need to execute the following commands.

In android studio, click in SDK Manager and go to the SDK Tools tab and make sure the Android SDK Platform Tools is installed (should be installed by default, but better be sure). Take note of the Android SDK Location in my case *C:\Users\gdlommen\AppData\Local\Android\Sdk*

Open a CMD/Bash/PowerShell and go to the Android SDK Location

		cd C:\Users\MyUser\AppData\Local\Android\Sdk\platform-tools

In this path you must see the adb.exe tool, which is the [android debug bridge](http://www.vogella.com/tutorials/AndroidCommandLine/article.html). Lets try a basic test which is to connect to the rapsberry pi IP we took from the android things screen.

		.\adb.exe connect IP-address

You get a response of that command as : connected to IP-address:5555

The following command will configure you Raspberry Wifi Module to connect to MyWiFiName@MyPassword.

		.\adb.exe shell am startservice -n com.google.wifisetup/.WifiSetupService -a WifiSetupService.Reset

		.\adb.exe shell am startservice -n com.google.wifisetup/.WifiSetupService -a WifiSetupService.Connect -e ssid MyWiFiName -e passphrase MyPassword

any troubleshooting can be done using the following command.

		.\adb.exe logcat | findstr "Wifi"

With this command you can clear logcat in case is required.

		.\adb.exe  logcat -c

So a basic sucessfull run in the CMD can look like this:

	.\adb.exe shell am startservice -n com.google.wifisetup/.WifiSetupService -a WifiSetupService.Reset
	Starting service: Intent { act=WifiSetupService.Reset cmp=com.google.wifisetup/.WifiSetupService }

	.\adb.exe shell am startservice -n com.google.wifisetup/.WifiSetupService -a WifiSetupService.Connect -e ssid 'MyWifi\-SSID' -e passphrase '1D667B1D9B89UgyV'
	Starting service: Intent { act=WifiSetupService.Connect cmp=com.google.wifisetup/.WifiSetupService (has extras) }

	10-10 15:52:42.180  1489  1489 V WifiWatcher: Network state changed to CONNECTED
	10-10 15:52:42.181  1489  1489 V WifiWatcher: SSID changed: "MyWifi-SSID"
	10-10 15:52:42.182  1489  1556 I WifiConfigurator: Successfully connected to MyWifi-SSID

So now to allow the wifi to connect instead of ethernet, just unplug the ethernet cable and wait for the Wifi to connect and display IP on screen (you may need to reboot the Raspberry Pi)

		.\adb.exe shell reboot -p

Once the wifi connection is done you will see a screen like the following.

![Android Things Wifi IP On Raspberry](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidThings_Rapsberry_Wifi_IP.png)

*Toubleshoting: If suddenly the android things seems like is not booting/running in your raspberry after some changes. You may need to create another build using [Android Things Console](https://partner.android.com/things/console/) for a previus version (example 0.4.1-devpreview instead of 0.5.1-devpreview) and upload the iso file into the microSD again. Or wait for a new devpreview release with some fixes*

## 2.3 Create first Android Studio Project

You can use the template provided by android things web page too [New Project Template](https://github.com/androidthings/new-project-template)

- We would need to create a new project in Android Studio, we must target to meet the following requirements:

 1. Update your SDK tools to version 25.0.3 or higher The updated SDK tools enable you to build and test apps for Things.
 2. Update your SDK with Android 8.0 (API 26) or higher The updated platform version provides new APIs for Things apps.
 3. Create or update your app project In order to access new APIs for Things, you must create a project or modify an existing project that targets Android 8.0 (API level 26) or higher.

- I will create a new project, without using the template, to understand more deeply the changes you need to apply to make it work.

 1. So first we open Android Studio and click in start a new Android Studio Project
 2. Then populate Application Name, Company Domain, Package name and project location. I Included c++ support.
 3. Next , in the Phone and Table section select the API 26 or higher, which is the required for Android Things.
 4. Next, an empty activity will do with any name, will be good to leave it as MainActivity
 5. Next the c++ standard, you can select the newest one in my case i select c++11 with exceptions support and runtime type information support, click Finish and wait until the new project is created.

![New Android Project Without Changes for Android Things](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidStudio_InitialProject_BeforeChangesForThings.png)

- Once you have your project ready to work, we will need to do some tuning to make it able to work with Android Things.

1.  First we need to do some changes in our AndroidManifest.xml

	<?xml version="1.0" encoding="utf-8"?>
	<manifest xmlns:android="http://schemas.android.com/apk/res/android"
		package="com.akilommar.templatebasicsfor_androidthings">

		<application
			android:allowBackup="true"
			android:icon="@mipmap/ic_launcher"
			android:label="@string/app_name"
			android:roundIcon="@mipmap/ic_launcher_round"
			android:supportsRtl="true"
			android:theme="@style/AppTheme">
			<!--1.  We need to specify tp use the android things library -->
			<uses-library android:name="com.google.android.things"/>
			<activity android:name=".MainActivity">
				<!-- Launch activity as default from Android Studio -->
				<intent-filter>
					<action android:name="android.intent.action.MAIN" />
					<category android:name="android.intent.category.LAUNCHER" />
				</intent-filter>
				<!--2.  We need to add this filter to make to autostart on boot by default in main when
				 Android Things starts (IOT_LAUNCHER)-->
				<intent-filter>
					<action android:name="android.intent.action.MAIN"/>
					<category android:name="android.intent.category.IOT_LAUNCHER"/>
					<category android:name="android.intent.category.DEFAULT"/>
				</intent-filter>
			</activity>
		</application>

	</manifest>

2. Then we need to update the build.gradle (Module: app) file to include a dependency to Android Things devpreview (We might need to change this in the future once the release is done)


		apply plugin: 'com.android.application'
		android {
			compileSdkVersion 26
			buildToolsVersion "26.0.2"
			defaultConfig {
				applicationId "com.akilommar.templatebasicsfor_androidthings"
				minSdkVersion 26
				targetSdkVersion 26
				versionCode 1
				versionName "1.0"
				testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
				externalNativeBuild {
					cmake {
						cppFlags "-std=c++11 -frtti -fexceptions"
					}
				}
			}
			buildTypes {
				release {
					minifyEnabled false
					proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
				}
			}
			externalNativeBuild {
				cmake {
					path "CMakeLists.txt"
				}
			}
		}

		dependencies {
			// Added this dependency to gradle to use the Android Things Dev Preview
			provided 'com.google.android.things:androidthings:0.5.1-devpreview'
			// Starting from here, is generated by default on project creation
			compile fileTree(dir: 'libs', include: ['*.jar'])
			androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
				exclude group: 'com.android.support', module: 'support-annotations'
			})
			compile 'com.android.support:appcompat-v7:26.+'
			compile 'com.android.support.constraint:constraint-layout:1.0.2'
			testCompile 'junit:junit:4.12'
		}


3. Now we can build the project

4. To install into the Raspberry pi 3, first turn on the raspberry Pi 3 (Assuming you have configured to work perfectly using the same network as your laptop Android Studio is connected to)

5. From Android Studio Open the Android Device Monitor.

![Opening Android Device Monitor](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidStudio/OpeningAndroid_Device_Monitor.png)

![Android Device Monitor Empty](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidStudio/AndroidDeviceMonitor_Empty.png)

6. Now you will have to use again de adb to connect to the raspberry pi 3, using the wifi IP.

		.\adb.exe connect <WifiIP>
		connected to <WifiIP>:5555

7. Now in your Android Device Monitor, you will be able to see the Raspberry Pi data with name google-iot_rpi3-<WifiIP>:5555 and with status online

![Android Device Monitor Connected Pi3](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidStudio/AndroidDeviceMonitor_ConnectedToPi3.png)

8. Now in android Studio when you click in Run App you will see the Pi3 device ready to be used under the connected devices section

![Android Run Connected Pi3](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidStudio/RunApp_Pi3Connected.png)

9. So just click ok to run your app.

In case you got this error: 

		Error running app: Instant Run requires 'Tools | Android | Enable ADB integration' to be enabled.

Just click in Tool --> Android --> Enable ADB Integration

Be sure all the time the pi3 is displayed in the Android Device Monitor all the time, if connection is lost reconnect before you can run the app.

So the basic "Hello World" running in the raspberry Pi 3 looks like the following.

![Hello World Running on Pi3](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/doc/images/AndroidStudio/HelloWorld_runningPi3.jpg)

# 3 Creating the IOT Project 
## 3.1 Proof Of Concepts
### 3.1.1 Raspberry PI with Android Things POC (Push Button And Led)
1. **WORK IN PROGRESS**

![Raspberry Pi 3 POC Schematic](https://raw.githubusercontent.com/AkilOmmar/AndroidThings_Pi3_ESP8266/master/rpi3_androidthings_basic_schematic/RPI3_AndroidThings_Basic_Schematic.png)

# ANNEX
## Drivers for Sensors to use in the Raspberry Pi 3
There is a small number of sensors working with this Android Things but we hope it continues growing, you can take a look at the currently available in [Android Things Contribution Drivers](https://github.com/androidthings/contrib-drivers)
