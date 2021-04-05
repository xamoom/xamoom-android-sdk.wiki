Here you will learn how to setup Gradle and which dependencies are needed to work with the SDK.

## Installation
```kotlin
You should download the project and import it to your working project:
implementation project(':xamoomsdk')
```

## Gradle requirements

To work with our SDK you have to use the Google Services with version 3.0.0 and the Gradle build version should be 3.1.3.

```kotlin
buildscript {
    ext.kotlin_version = '1.3.72'
    repositories {
        jcenter()
        maven {
            url 'https://maven.google.com/'
            name 'Google'
        }
        google()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.3'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        classpath 'com.google.gms:google-services:3.0.0'
    }
}

allprojects {
    repositories {
        jcenter()
        maven {
            url 'https://maven.google.com/'
            name 'Google'
        }
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```

## Setup

To work properly with our SDK some modifications in app.gradle are needed. First of all add "kotlin-kapt" on the top of the file. 

```kotlin
apply plugin: 'kotlin-kapt'
```

To work with google-services add the "google-services" on the bottom of the file.

```kotlin
apply plugin: 'com.google.gms.google-services'
```

As mentioned the minimum Android SDK version has to be at least 18. The compileSdkVersion should be at least 26. Also enable Multidex.

```kotlin
    compileSdkVersion 26

    defaultConfig {
        ..
        minSdkVersion 18
        multiDexEnabled true
    }
```

### Dependencies

Since gradle 3.+ we have to add every single dependency of our SDK and the ones of third party libraries. This looks like this.

```kotlin
dependencies {
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation "com.android.support:support-v4:$supportLibraryVersion"
    implementation "com.android.support:appcompat-v7:$supportLibraryVersion"
    implementation "com.android.support:design:$supportLibraryVersion"
    implementation 'com.android.support.constraint:constraint-layout:1.0.2'
    implementation 'androidx.multidex:multidex:2.0.1'
    implementation 'com.jakewharton:butterknife:8.5.1'
    implementation 'androidx.core:core:1.1.0'
    implementation 'androidx.legacy:legacy-support-v13:1.0.0'
    implementation 'androidx.recyclerview:recyclerview:1.0.0'
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'com.google.android.material:material:1.0.0'
    implementation 'com.google.android.gms:play-services-analytics:11.8.0'
    implementation 'com.google.android.gms:play-services-maps:11.8.0'
    implementation 'com.google.android.gms:play-services-location:11.8.0'
    implementation 'com.google.firebase:firebase-core:11.8.0'
    implementation 'com.google.firebase:firebase-messaging:11.8.0'
    implementation 'com.google.dagger:dagger:2.15'
    implementation 'com.google.dagger:dagger-android:2.15'
    implementation 'com.google.dagger:dagger-android-support:2.15'
    implementation 'com.google.android.exoplayer:exoplayer-core:2.6.1'
    implementation 'com.xamoom.android:morpheus:0.5.2'
    implementation 'com.xamoom.android:htmltextview:1.0.9'
    implementation 'com.squareup.retrofit2:converter-scalars:2.1.0'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.picasso:picasso:2.3.2'
    implementation 'com.nineoldandroids:library:2.4.0'
    implementation 'com.github.bumptech.glide:glide:3.7.0'
    implementation 'org.altbeacon:android-beacon-library:2.15'
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
    implementation 'com.mapbox.mapboxsdk:mapbox-android-sdk:7.2.0'
    implementation 'com.jakewharton.timber:timber:4.7.1'
    implementation 'com.github.PhilJay:MPAndroidChart:v3.1.0' 
    kapt 'com.google.dagger:dagger-compiler:2.15'
    kapt 'com.jakewharton:butterknife-compiler:8.5.1'
    annotationProcessor 'com.google.dagger:dagger-compiler:2.15'
    annotationProcessor 'com.google.dagger:dagger-android-processor:2.15'
    annotationProcessor 'com.jakewharton:butterknife-compiler:8.5.1'
}
```

### Youtube APIKEY
Our SDK is able to play Youtube videos. To properly show and play them you have to create your own Youtube APIKEY [here](https://developers.google.com/youtube/android/player/).

## Next Steps
* [API Calls](https://github.com/xamoom/xamoom-android-sdk/wiki/API-Calls)