So, what's Android? It might seem trivial, but I think it is indeed a fair question, since several (especially non-technical people) don't seem to have this cleared out in their heads. Well, I believe [Wikipedia](https://en.wikipedia.org/wiki/Android_(operating_system)) can answer that question better than anyone. Obviously you don't need to read the whole of the article, but it's definitely worth skimming through. 

The rest of the subsections here will only cover things from Android's history that actually interfere with the development of apps.

## Applications are (mostly) written in Java (AD)

The Android OS is based on a Linux distribution, but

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