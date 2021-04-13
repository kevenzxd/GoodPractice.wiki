
主要参考： https://juejin.cn/post/6932485276124233735#heading-2

遇到的坑：
1. 
错误信息：
* What went wrong:
Execution failed for task ':mavl-adsdk-unity:publishReleasePublicationToAdSdkRepository'.
> Failed to publish publication 'release' to repository 'AdSdk'
   > Could not PUT 'https://oss.sonatype.org/service/local/staging/deploy/maven2/io/github/kevenzxd/adsdk-android/1.0.0/adsdk-android-1.0.0.aar'. Received status code 400 from server: Bad Request

原因：
主要是由于sonatype更改了上传网址，更新之后，上传成功，

愿网址：
            def releasesRepoUrl = "https://oss.sonatype.org/service/local/staging/deploy/maven2/"
            def snapshotsRepoUrl = "https://oss.sonatype.org/content/repositories/snapshots/"
新网址：
            def releasesRepoUrl = "https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/"
            def snapshotsRepoUrl = "https://s01.oss.sonatype.org/content/repositories/snapshots/"