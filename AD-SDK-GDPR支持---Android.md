1. 集成ADSDK 1.5.3以上版本

2. 在AndroidManifest中，添加跳转链接
```
     <meta-data
            android:name="consent_note"
            android:value="http://www.emoji-keyboard.com/" />
```

2. 在显示前，查看接口AdSdkAdManager.getInstance().isEnableGdpr(true);

3. 显示Privacy：AdSdkAdManager.getInstance().showPrivateDialog(this)

4. 显示Consent Dialog：AdSdkAdManager.getInstance().showPrivateDialog(this)

5. 在About界面或者其他设置界面，添加显示ConsentDialog入口，不能只有自动弹出入口