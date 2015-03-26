#### High level overview

The Mozilla Stumbler Android client contains a library within it that power all the stumbling.  You can now use it for your own stumbling needs.  Add our AAR file as a module to your project and you can start stumbling.

The stumbling mode is different than what you see in the normal Android client.  Our regular Mozilla Stumbler will do what we call 'active' stumbling.  We scan for wifi routers, cell towers and a GPS provided lat/long highly frequently in 'active' mode.  This causes high power drain and is unsuitale for embedding for most cases.

When we embed the stumbler into Firefox for Android, the stumbler can be run in a 'passive' mode.  In passive mode, the stumbler
listens for GPS fixes and when we have that - the stumbler will scan for all visible wifi routers and cell towers.   By only activating when another Android application has acquired the GPS fix - the power consumption of our library is reduced drastically.   A typical phone will already have cell antennas powered up, and Android itself is typically scanning for wifi routers constantly anyway.

## Just show me the code!

We have an application [DemoStumbler](https://github.com/mozilla/DemoStumbler/) which should build easily that has everything you need to stumble passively.

## Code

[ ![Download](https://api.bintray.com/packages/crankycoder/libMozStumbler/libMozStumbler/images/download.svg) ](https://bintray.com/crankycoder/libMozStumbler/libMozStumbler/_latestVersion)

The latest released library is always available in bintray in the [libMozStumbler](https://bintray.com/crankycoder/libMozStumbler/libMozStumbler/view) repository.

Update your gradle build to include the libmozstumbler maven repository:

```javascript
repositories {
   maven { url "http://dl.bintray.com/crankycoder/libMozStumbler" }
}
```

Then add a dependency on the library:

```javascript
dependencies {
    ...
    compile 'org.mozilla.mozstumbler:stumbler:1.7.10'
}
```

That's it for pulling in the library.  We always version the library with the same version tag as an actual Mozstumbler Client release.

Now lets look at the code you'll need to get up and running.

Ignoring the import statments for a moment, starting the passive stumbling service is fairly straight forward.  You need to configure a set of internal services that the stumbler requires to start running.  These are basically objects which are injected into a service locator so that any potential caller can find a reference to an object given a name.

```java
// Setup ServiceConfig and ServiceLocator
ServiceConfig svcConfig = new ServiceConfig();
svcConfig.put(IHttpUtil.class,
        ServiceConfig.load("org.mozilla.mozstumbler.service.core.http.HttpUtil"));
svcConfig.put(ISystemClock.class,
        ServiceConfig.load("org.mozilla.mozstumbler.svclocator.services.SystemClock"));
svcConfig.put(ILogger.class,
        ServiceConfig.load("org.mozilla.mozstumbler.svclocator.services.log.ProductionLogger"));

ServiceLocator.newRoot(svcConfig);
// The hex value below is an application specific API key
Intent i = PassiveServiceReceiver.createStartIntent("69702f37-5b49-4fbb-856d-87cbd379911b",
        "Just Another User-Agent");
startService(i);
```

## Configuration in your AndroidManifest

We schedule jobs to upload data into Ichnaea using two XML descriptors in your `AndroidManifest.xml` file.

```xml
        <receiver android:name="org.mozilla.mozstumbler.service.uploadthread.UploadAlarmReceiver"/>
        <service android:name="org.mozilla.mozstumbler.service.uploadthread.UploadAlarmReceiver$UploadAlarmService"/>
```

Once you've got those two lines of XML in, and the code listed above that - your application should be able to start stumbling in the background.

The [DemoStumbler](https://github.com/crankycoder/DemoStumbler/) project is a good example which shows you all the code you need, an XML file that is configured correctly and some extra goodies in your Gradle build so that even the Android SDK will install correctly.

Note that the AAR file in the DemoStumbler is only meant for demonstration purposes.  You should obtain a copy of the AAR file either directly from the Stumbler git repository. 

# Compiling the latest library from source

You can find the latest code here: https://github.com/mozilla/MozStumbler/tree/dev/libraries/stumbler

One you are in the `libraries/stumbler` directory, issuing `make` will build you a usable Android Library Package (AAR file).  You can use the AAR directly, but we do recommend just using Maven.  It's a lot easier. Trust us.
 
# Things to come
 * MLS geolocate API support
 * GPS-free and TCP/IP free geolocation based on local data and device visible cell tower and wifi radios

# Miscellaneous details:

The primary JCenter repository is here:
 * http://jcenter.bintray.com/com/crankycoder/stumbler/

The more up to date repository is in bintray, but it should get sync'd
to jcenter on a nightly basis.
 * http://dl.bintray.com/crankycoder/libMozStumbler/org/mozilla/mozstumbler/stumbler/
 * http://dl.bintray.com/crankycoder/libMozStumbler/com/crankycoder/stumbler/

The jcenter repository lags the dl.bintray.com repositories by about
24 hours, so this may have changed by the time you read this.