## Content

[1. Remove old mopub module](#1-remove-old-mopub-module)

[2. Update build gradle version](#2-update-build-gradle-version)

[3. Copy aar file](#3-copy-aar-file)

[4. Add aar file](#4-add-aar-file)

[5. Add mavl sdk support](#5-add-mavl-sdk-support)

[6. Extension](#6-extension)

[7. Problems](#7-problems)

## Guide

### 1. Remove old mopub module

Remove mopub module from setting.gradle

```Groovy
- include ':mopub-sdk', ':mopub-sdk:mopub-sdk-base', ':mopub-sdk:mopub-sdk-banner',
-        ':mopub-sdk:mopub-sdk-interstitial', ':mopub-sdk:mopub-sdk-rewardedvideo',
-        ':mopub-sdk:mopub-sdk-native-static', ':mopub-sdk:mopub-sdk-native-video'
```

### 2. Update build gradle version

```Groovy
buildscript {

    repositories {
        google()
        maven {
            url "https://plugins.gradle.org/m2/"
        }
        jcenter()
        maven { url "https://jitpack.io" }
        mavenCentral()
    }

    dependencies {
        classpath 'com.android.tools.build:gradle:3.0.0'

        classpath 'com.google.gms:google-services:3.1.1'
    }
}
```

### 3. Copy aar file

Copy mavl-mopub-sdk-release-\*.\*.\*.aar file into project folder, such as: libs folder

### 4. Add aar file

Add mavl-mopub-sdk-release-\*.\*.\*.aar supported in build.gradle

```Groovy
repositories {
    jcenter()
    flatDir {
        dirs './libs'
    }
}
android {
    dependencies {
        
        implementation(name: 'mavl-mopub-sdk-release-*.*.*', ext: 'aar')

    }
}
```

### 5. Add mavl sdk support

#### 5.1 Add in app/build.gradle

```Groovy
android {
    dependencies {
        
        ...
    
        // for mopub sdk -- begin        

        // Required: version
        implementation 'com.mopub.volley:mopub-volley:2.0.0'

        // for google firebase analytics
        // Required: version: 15.0.1+
        implementation 'com.google.firebase:firebase-core:15.0.2'
        // Can use the version 17.1.1 of firebase-ads.
        implementation 'com.google.firebase:firebase-ads:15.0.1'
        implementation 'com.google.firebase:firebase-config:15.0.2'

        // Required: version
        implementation ("com.facebook.android:audience-network-sdk:5.1.0") {
            transitive = true
            exclude group: 'com.google.android.exoplayer', module: 'exoplayer'
            exclude group: 'com.google.android.gms', module: 'play-services-ads'
        }

        // Required: version
        implementation 'com.google.android.exoplayer:exoplayer:2.8.2'

        // Required: libs
        implementation 'com.android.support:support-annotations:27.1.1'

        // Required: version: 26.+ ~ 27.+
        implementation 'com.android.support:support-v4:27.1.1'

        // Required: libs
        implementation 'com.android.support:recyclerview-v7:27.1.1'

        // Required: libs
        implementation 'com.google.code.gson:gson:2.8.0'

        // for mopub sdk -- end

        ...
    
    }
}
```

#### 5.2 Add google Gson file

#### 5.3 Add in manifest

```xml
<meta-data
            android:name="com.facebook.sdk.ApplicationId"
            android:value="@string/facebook_app_id" />

<!-- adsdk_app_id: 此应用ADSDK的AppID，请向变现运营索取-->
<meta-data
            android:name="com.ad.sdk.appid"
            android:value="@string/adsdk_app_id"/>
```

#### 5.4 Add in AppApplication

```Java
@Override
public void onCreate() {
            AdSdkManager.getInstance()
                .initialize(getApplicationContext(),
                        () -> AdSdkLog.v("zzz onInitializationFinished "));
}

@Override
public void onLowMemory() {
    super.onLowMemory();
    MavlSdkManager.getInstance().handleLowMemory();
    // If use the config logic to load ad, should release ad resources when the memory is low.
    for (QrAdConfig config: QrAdConfig.values()) {
        AdLoadHelper.destroyAd(config);
    }
}
```

#### 5.5 Add in proguard file

```Proguard
-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}

-keep class com.google.gson.** { *; }

#============= For Mavl SDK ===================
-keep class com.mavlink.** {
    *;
}

## Add it for log event
-keep class com.google.firebase.** { *; }
#============= End Mavl SDK ===================

-keep class com.mopub.** {
    *;
}

-keep class com.facebook.**{
    *;
}

##---------------Begin: proguard configuration for Google Play Service  ----------
-keep class * extends java.util.ListResourceBundle {
    protected Object[][] getContents();
}

-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
    public static final *** NULL;
}

-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
    @com.google.android.gms.common.annotation.KeepName *;
}

-keepnames class * implements android.os.Parcelable {
    public static final ** CREATOR;
}
##---------------End: proguard configuration for Google Play Service  —————
```

### 6. Extension

#### 6.1 Flurry supported

If add flurry supported, do as following, if not, ignore step 6.1.

##### 6.1.1 copy flurry-support-release-\*.\*.\*.aar file into project

``` groovy
android {
    dependencies {
        
        ...
    	// Add for flurry supported.
        
        implementation (name: 'flurry-support-release-*.*.*', ext: 'aar')

    	// End for flurry supported.
        ...
    
    }
}
```

##### 6.1.2 Add in proguard

``` Proguard
##------------------------Start for Flurry--------------------
-keep class com.flurry.** {
	*;
}
-dontwarn com.flurry.**
-keepattributes *Annotation*,EnclosingMethod,Signature
-keepclasseswithmembers class * {
		 public <init>(android.content.Context, android.util.AttributeSet, int);
}
# Google Play Services library

-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**

-keep class * extends java.util.ListResourceBundle {
		 protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
		 public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
		 @com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
		 public static final ** CREATOR;
}

##------------------------End for Flurry--------------------
```

#### 6.2  Appmonet supported

If add Appmonet supported, do as following, if not, ignore step 6.2.

##### 6.2.1 Add in download link

Add in project/build.gradle
``` Groovy
allprojects {
    repositories {
        ...

        // add the private bintray repository
        maven {
            url  "http://appmonet.bintray.com/MonetBidder"
            // Apply the download account from account manager
            credentials {
                username '***************'
                password '***************'
            }
        }
    }
}
```

Add in app/build.gradle

``` Groovy
android {
    dependencies {
        
        ...
    	// Add for appmonet
        implementation 'com.monet:appmonet-mopub:3.3.0@aar'
        ...
    
    }
}
```

##### 6.2.2 Add in AppApplication

``` java
@Override
public void onCreate() {
    AppMonetConfiguration config = new AppMonetConfiguration.Builder()
                    .applicationId(getResources().getString(R.string.appmonet_appid))
                    .disableBannerListener(true)
                    .build();
    AppMonet.init(this, config);	
}
```

##### 6.2.3 Add in proguard

``` Proguard
##---------------------------Start for AppMonet--------------------------------
-keep public class com.monet.** {
   public protected *;
   native <methods>;
}

-keep public class android.support.v4.content.ContextCompat{public *;}
-keep public class android.webkit.JavascriptInterface
-keepclassmembers class fqcn.of.javascript.interface.for.webview {public *;}

## AppMonet Interstitial
-keep public class android.support.v7.app.AppCompatActivity{public *;}
-keep class android.support.v4.content.LocalBroadcastManager{*;}
-keep class android.support.v7.widget.** {*;}
-keep class android.support.v7.app.ActionBar{*;}

-keep class com.monet.bidder.core.*{
   *;
}

##---------------------------End for AppMonet----------------------------------
```

##### 6.2.4 Add in AndroidManifest.xml

``` xml

<application>
...
<meta-data android:name="appmonet.application.id"
        android:value="@string/appmonet_appId" />
...
</application>
```


#### 6.3 AerServ supported

If add AerServ supported, do as following, if not, ignore step 6.3.

##### 6.3.1 Copy aerserv-support-release-\*.\*.\*.aar and unity-ads file into project

Add in app/build.gradle

``` Groovy

android {
    dependencies {
        
        ...
        // Add for AerServer
        compile (name: 'aerserv-support-release-1.0.1', ext: 'aar')

        // add for vungle
        compile 'com.google.android.gms:play-services-basement:12.0.1'
        compile 'com.google.android.gms:play-services-location:12.0.1'
        // end for vungle

        // add for Unity
        compile (name: 'unity-ads', ext: 'aar')
        // end for Unity

        // Add for AerServer
        ...
    }
}
```

##### 6.3.2 Add AerServ App id into AndroidManifest.xml

``` xml
<meta-data android:name="aerserver.app.id"
            android:value="@string/aerserv_id" />
```

##### 6.3.2 Register activity

The AerServ AD is bind with activity, so should be register activity before requesting AerServ AD.

In Activity
``` java

@Override
protected void onCreate(Bundle savedInstanceState) {

    ...

    MavlSdkManager.getInstance().initialize(this);
    MavlSdkManager.getInstance().registerActivity(this);
    
    ...
}

@Override
protected void onDestroy() {

    ...

    MavlSdkManager.getInstance().unRegisterActivity(this);

    ...
}

```
##### 6.3.2 Add proguard content

``` proguard
#============= Add for AerServer SDK ===================
-keepattributes *Annotation*

-keep public class * extends android.app.Activity

-keep public class * extends android.app.Application

-keep public class * extends android.app.Service

-keep public class * extends android.content.BroadcastReceiver

-keep public class * extends android.content.ContentProvider

-keep public class * extends android.view.View {
    public <init>(android.content.Context);
    public <init>(android.content.Context, android.util.AttributeSet);
    public <init>(android.content.Context, android.util.AttributeSet, int);
    public void set*(...);
}

-keepclasseswithmembers class * {
    public <init>(android.content.Context, android.util.AttributeSet);
}

-keepclasseswithmembers class * {
    public <init>(android.content.Context, android.util.AttributeSet, int);
}

-keepclassmembers class * extends android.content.Context {
   public void *(android.view.View);
   public void *(android.view.MenuItem);
}

-keepclassmembers class * implements android.os.Parcelable {
    static ** CREATOR;
}

-keepclassmembers class **.R$* {
    public static <fields>;
}

-keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
}

-keep class android.support.v7.** {
    public protected *;
}

-dontwarn com.google.android.gms.**
-keep class com.google.android.gms.** { *; }

-dontwarn javax.xml.**

# AerServ SDK

-keep class com.aerserv.** { *; }
-keepclassmembers class com.aerserv.** { *; }


# Moat
-dontwarn com.moat.**
#============= End for AerServer SDK ===================


# For Adcolony
-dontwarn android.webkit.**
-dontwarn com.adcolony.**
-keep class com.adcolony.sdk.* { *; }

# For Admob
-keep class com.google.android.gms.ads.** { *; }

# For Applovin
-dontwarn com.applovin.**
-keep class com.applovin.** { *; }

# For Unity Ads
-dontwarn com.unity3d.ads.**
-keep class com.unity3d.ads.** { *; }

# For Vungle
-dontwarn com.vungle.**
-dontnote com.vungle.**
-keep class com.vungle.** { *; }
-keep class javax.inject.*

# GreenRobot
-dontwarn de.greenrobot.event.util.**

# RxJava
-dontwarn rx.internal.util.unsafe.**
-keepclassmembers class rx.internal.util.unsafe.*ArrayQueue*Field* {
   long producerIndex;
   long consumerIndex;
}
-keepclassmembers class rx.internal.util.unsafe.BaseLinkedQueueProducerNodeRef {
   rx.internal.util.atomic.LinkedQueueNode producerNode;
}
-keepclassmembers class rx.internal.util.unsafe.BaseLinkedQueueConsumerNodeRef {
   rx.internal.util.atomic.LinkedQueueNode consumerNode;
}
-keep class rx.schedulers.Schedulers { public static <methods>; }
-keep class rx.schedulers.ImmediateScheduler { public <methods>; }
-keep class rx.schedulers.TestScheduler { public <methods>; }
-keep class rx.schedulers.Schedulers { public static ** test(); }

# Retrofit
-dontwarn okio.**
-dontwarn retrofit2.Platform$Java8

# for GSON (Vungle)
-keepattributes Signature
-keep class sun.misc.Unsafe { *; }
-keep class com.google.gson.examples.android.model.** { *; }

# Retrofit
-dontwarn okio.**
-dontwarn retrofit2.Platform$Java8

# for GSON (Vungle)
-keepattributes Signature
-keep class sun.misc.Unsafe { *; }
-keep class com.google.gson.examples.android.model.** { *; }

```

#### 6.4 Smatto supported

If add Smatto supported, do as following, if not, ignore step 6.4.

#### 6.4.1 Add supported libs.

copy smatto-support-release-*.*.*.aar and somaandroid-9.1.4-release.aar files into project

``` groovy
android {
    dependencies {
        
        ...
    	// Add for Smatto supported.
        
        implementation (name: 'smatto-support-release-*.*.*', ext: 'aar')
        implementation (name: 'somaandroid-9.1.4-release', ext:'aar')

    	// End for Smatto supported.
        ...
    
    }
}
```

#### 6.4.2 Add in proguard

``` groovy
# Start for smatto
-assumenosideeffects class android.util.Log {
    public static *** d(...);
    public static *** v(...);
    public static *** i(...);
}

-keep public class  com.smaato.soma.** { *; }

-dontwarn com.smaato.soma.SomaUnityPlugin*
-dontwarn com.millennialmedia**
-dontwarn com.facebook.**

# End for smatto
```

#### 6.5 APS supported

If add APS supported, do as following, if not, ignore step 6.5.

#### 6.5.1 Add supported libs.

copy amazon-support-release-*.*.*.aar and DTBAndroidSDK-8.2.1.aar files into project

``` groovy
android {
    dependencies {
        
        ...
        // Add for APS

        compile(name: 'amazon-support-release-*.*.*', ext: 'aar')
        implementation 'com.amazon.android:aps-sdk:8.2.1@aar'

    	// End for Smatto supported.
        ...
    
    }
}
```
#### 6.5.2 Add proguard
``` groovy
-keep class com.amazon.device.ads.** { *; }
-keep class com.adsdk.aps.** { *; }
```

#### 6.6 Fyber supported

If add Fyber supported, do as following, if not, ignore step 6.6.

#### 6.6.1 Add supported libs.

Add Fyber support from link: https://developer.inner-active.com/docs/integrating-android

**提示：使用7.5.0版本**// Feb. 25, 2020, updated

copy fyber-support-release-1.*.*.aar files into project

``` groovy
android {
    dependencies {
        
        ...
        // Add for Fyber
        compile(name: 'fyber-support-release-1.*.*', ext: 'aar')
    	// End for Fyber supported.
        ...
    
    }
}

```

#### 6.7 Ogury supported

If add Ogury supported, do as following, if not, ignore step 6.7.

#### 6.7.1 Add supported libs.

copy mopubevents-4.1.2.aar + ogury-4.3.6.aar files into project

``` groovy
android {
    dependencies {
        
        ...
        // Add for Ogury
        compile(name: 'mopubevents-4.1.2', ext: 'aar')
        compile(name: 'ogury-4.3.6', ext: 'aar')
    	// End for Ogury supported.
        ...
    
    }
}

```
#### 6.7.2 Initial Ogury SDK.

Add follows code into Application.onCreate().

```
    private final static String Ogury_App_ID = "OGY-xxxxxxxxxxxx";
    private void initOgurySDK() {
        Presage.getInstance().start(Ogury_App_ID, Context.this);
    }
```

#### 6.8 Criteo supported

If add Criteo supported, do as following, if not, ignore step 6.8.

#### 6.8.1 Add supported libs.

copy criteo-support-release-1.0.1-202002181514.aar + CriteoPublisherSdk_Android_v3.4.0_release.aar files into project

``` groovy
android {
    dependencies {
        
        ...
        // Add for Criteo
        implementation (name:'CriteoPublisherSdk_Android_v3.4.0_release', ext:'aar')
        implementation (name:'criteo-support-release-1.0.1-202002181514', ext:'aar')
    	// End for Criteo supported.
        ...
    
    }
}
```
#### 6.8.2 Add in proguard

``` groovy
# Start for Criteo
-keep public class com.criteo.mediation.mopub.** { *; }
# End for Criteo
```

### 7. Problems

#### 7.1 升级com.loopj.android:android-async-http:1.4.9, 之后async http接口有变化，需要进行适配。

#### 7.2 如果在项目中使用 ZXing SDK.  在main source build.gradle中使用以下FB引用方式

``` Groovy
    /**
     *  starting from version 4.26 of the Facebook SDK you can scan QR codes, so any version below that will not include the com.google.zxing 	group.
     *  https://developers.facebook.com/docs/android/change-log-4x#4_26_0
     */
    implementation ("com.facebook.android:facebook-android-sdk:4.28.0") {
        transitive = true
        exclude group: 'com.google.zxing', module: 'core'
    }
```