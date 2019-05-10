在重新打开很久之前的一个项目的时候，发生了一个build error：

No toolchains found in the NDK toolchains folder for ABI with prefix: mips64el-linux-android。

在查询之后，得到的是需要手动把ndk包中的toolchains中的相应包移动在系统的ndk文件夹中，不过在官网下载最新NDK的包之后，并没有发现影响的toolchains 文件夹，

所以再次确认当前项目环境
AS：3.3.2
Application build.gradle: classpath 'com.android.tools.build:gradle:2.2.0'
gradle-wrapper.properties: distributionUrl=https\://services.gradle.org/distributions/gradle-2.14.1-all.zip

查看之后，发现之前的项目build版本是比较低的，所以更新他们

classpath 'com.android.tools.build:gradle:3.2.0'
distributionUrl=https\://services.gradle.org/distributions/gradle-4.10.1-all.zip

在进行sync之后，问题解决。

