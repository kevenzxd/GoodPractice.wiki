## 升级Mavl AAR版本之后注意点

在升级Mavl AAR版本为1.1.2之后，FB广告的行为有些改变，增加了Facebooknativebanner的样式。

请大家在发版本之前，检查应用中，是否有banner样式的原生广告，如果有的话，跟赵庸联系，把相应的mopub id提供给她，并且替换一个新的广告ID。

不需要查看的应用列表为：messenger, messenger pro, textfun, getins, antivirus, workout

## Native Layout的定义问题
1. native layout的定义问题
    由于我们使用的native layout为通用型布局，那么我们定义的时候，需要符合所有广告网络的政策需求
    1.1 [Google Policies](https://support.google.com/admob/answer/6329638): 
    Image elements
1. 1. *         Publishers are allowed to scale the image down without modifying the aspect ratio
1. 1. *         Publishers are allowed to crop the image symmetrically by up to 20% in only one dimension (height or width)
1. 1. *     Text elements
1. 1. *         Truncation
1. 1. *           Title text (required): Ensure that there is no truncation of text up to 30 characters
1. 1. *           Body text (optional): Ensure that there is no truncation of text up to 90 characters
1. 1. *         Font size must be consistent with other surrounding elements in the app
1. 1. *     Other elements
1. 1. *         The app store icon (image), price text, and star/review elements are optional for app install ads and video app install ads.
1. 1. *         The URL is optional for content ads.
1. 1. *         Buttons in both app install and content ads consist of an .SVG icon and a text element. At least one of these is required to be visible. Both the .SVG icon and text element can be visible in the same ad at the same time, if desired.
1. 1. *     Additional policies
1. 1. *         Only the ad titles, URLs, CTA, and image assets can be clickable (no clickable "white" space).
1. 1. *         The background of the ad must be not clickable. If you use the image element as the background of the ad, the image must be not clickable.
1. 1. *         MediaView is required to render the main video or image asset in an ad. You can use ImageView to render the logo and app icon assets.