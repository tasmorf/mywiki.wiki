So, what's Android? It might seem trivial, but I think it is indeed a fair question, since several (especially non-technical people) don't seem to have this cleared out in their heads. Well, I believe [Wikipedia](https://en.wikipedia.org/wiki/Android_(operating_system)) can answer that question better than anyone. Obviously you don't need to read the whole of the article, but it's definitely worth skimming through. 

The rest of the subsections here will only cover things from Android's history that actually interfere with the development of apps.

## Applications are (mostly) written in Java (AD)

The Android OS is based on a Linux distribution written in C/C++, but applications are mostly written in Java. [Here](https://www.quora.com/Why-are-Android-apps-written-in-Java-but-the-OS-is-written-in-C++)'s a simple explanation as to the why. Since this is the language of choice for the vast majority of Android development, we will be using Java for this guide as well. Additionally, you should be aware that there are indeed other languages that come into play when you develop an Android app (even when you use Java as your main development language):
- C and C++ can be used in conjunction with Java code, in order to write native code (and use libraries written in those languages). To do that you need to use the [Android NDK](https://developer.android.com/ndk/index.html). I repeat that this is not recommended for the vast majority of app development, and the support for the NDK is not as good as the support for the Java SDK.
- The current official build system for Android is called Gradle (we will cover this later), and it uses Groovy for the build files.
- In order to define UI layouts for different screens of your app, you will be using XML.
- A new language has been introduced in order to simplify Android development even further, called [Kotlin](https://kotlinlang.org/). It can work seamlessly with existing Java code, making the transition to it pretty simple. Since it doesn't have a huge adoption yet, we won't be covering it in the guide presently. This might change int he future though.

Android has a powerful framework that allows you to run [Web Apps](https://developer.android.com/guide/webapps/index.html) within their browser. Some people even have 'apps' that you can download from the Play Store, that simply contain a WebView serving their Web App. I'd argue this is not a great idea. In general Web Apps tend to introduce several problems of their own, aggravated by shortcomings in the Android framework itself. Again, since this is a guide for Android developers, we will only be covering simple cases where you might want to display a web page within your native app, and not whole web apps.

Finally, there are several cross-platform solutions out there, that allow you to write code in different languages that either translates in native code, or makes a web app 'feel' more native.
- [Xamarin](https://www.xamarin.com/) in C#
- [NativeScript](https://www.nativescript.org/) and [React Native](https://code.facebook.com/posts/1014532261909640/react-native-bringing-modern-web-techniques-to-mobile/) in Javascript
- [PhoneGap](https://build.phonegap.com/) and [Sencha](https://www.sencha.com/) for web apps with a  native 'feel'

This list is definitely not exhaustive. Unfortunately, all of these come of course with a major disadvantage. If you use any of these tools, and a new feature comes in for the Android OS, you have to wait until it is actually supported by these tools before you use it. Furthermore, there's comparatively little support for developing using these tools, as opposed to the immense Android community that's out there.

## It has lots of versions (MD)

Although you are probably already aware of this if you live in the current century, there are several versions of Android, and each version is named after a tasty sweet (in alphabetical order). It's worth visiting [this](https://www.android.com/intl/en_uk/history/) in order to review what major features were introduced in each version, so that you have an idea about how old some of these are. [Wikipedia](https://en.wikipedia.org/wiki/Android_version_history) has way more extensive information, along with release dates, and what's currently supported by manufacturers.

We will cover 'Backwards compatibility' in a later section more extensively, but here's already a concept that some of you might not be familiar with. Because of the multitude of OS versions available out there on different devices, one of the most important things we need to be careful of while developing for Android is maintaining code that will work correctly in all the supported versions of the OS.

## It is supported by multiple devices (AD)

The Android OS can be found in a huge range of devices like:
- [Phones and tablets](https://www.android.com/intl/en_uk/phones/) Just for fun it's worth downloading [the list of devices supported by Google Play](https://support.google.com/googleplay/answer/1727131?hl=en-GB)
- [Watches](https://www.android.com/intl/en_uk/wear/)
- [TVs](https://www.android.com/intl/en_uk/tv/) 
- [Car systems](https://www.android.com/intl/en_uk/auto/) 
- Pretty much [anything that can run code](http://www.makeuseof.com/tag/6-unusual-devices-you-will-find-android-installed-on/) 
Again, as you can imagine, supporting devices of all those different sizes and capabilities can prove to be quite a bit of a challenge, and is completely different than any other piece of development you might have done before.

## You will probably need to also use Google Play Services (MD)

Here's a piece of information that will help you understand quite a few things about Android: ***Android itself is Open Source, but Google Play Services belong to Google and are used commercially***. That if you try really hard, and disable a lot of features, and remove a lot of apps, you can have a vanilla Android phone with only open-source software. Practically though, as you will see later, your app will need to use the Google Play Services on way or another, which would make your app unable to work on a phone without it. So, what's Google Play Services? It is essentially 2 things: An [app](https://play.google.com/store/apps/details?id=com.google.android.gms&hl=en) that constantly runs in the background of most Android phones, and also a [library](https://developers.google.com/android/guides/overview)that is used by several apps that want to connect to this app. What does this app (and library) provide (among others)?
- Google Analytics integration
- Google Plus (and SSO) integration
- Google Maps integration
- Firebase integration
- .. and more
Because of all of this, we will actually dedicate a few sections on how to integrate with some parts of the library, just so you can get a feel of what it involves.

## You mostly get Applications through the Play Store (AD)

Even if you don't use Play Services in your app though, there's one more dependency on Google that you can't really avoid: the Google Play Store belongs to Google, and is by far the largest market for android apps. That means that you can develop an android app however you want, but in order to release to the Play Store, you will have to adhere to their [Terms or Service](https://play.google.com/about/play-terms.html) Now if you have a problem with that, there are always [alternative stores](http://www.digitaltrends.com/mobile/android-app-stores/) out there, but they command a really small piece of the market. 

Because of the above, the section about releasing your app will only use the Google Play Store as an example, and we will not be spending time with the other stores. This is probably the most complicated case either way, and there are almost certainly other guides for the rest of the app stores.