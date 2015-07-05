If you are having problems with gradle, make sure this code is in the build.gradle script. It simply specifies the version of gradle that is being used (1.2.3 by default).

    > buildscript {
    >     repositories {
    >         mavenCentral()
    >     }
    >     dependencies {
    >         classpath 'com.android.tools.build:gradle:1.2.3'
    >     }
    > }