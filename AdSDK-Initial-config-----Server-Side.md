集成AD SDK1.4.0以上版本。

在Mopub中，创建一个Banner广告位，作为应用的AppId，关闭刷新时间，关闭MarketPlaced。\n

这个Banner广告位作为初始化配置的广告位。

1. 初始化APS配置：

1.1 创建Lineitem：

Custom event class： com.mopub.mobileads.ApsConfigCustomBanner

Custom event data： {Json}

Sample:

``` Gson
{
	"appId": "aaaaaaaaaaaaaa",
	"date": "20200306",
	"slotKey": [{
		"mopubId": "aaaaaaaaaaaaaaaaaaa1111",
		"slotId": "aaaaaaaaaaaaaaaaaaa1111",
		"timeout": "1000"
	}, {
		"mopubId": "aaaaaaaaaaaaaaaaaaa2222",
		"slotId": "aaaaaaaaaaaaaaaaaaa2222",
		"timeout": "500"
	}, {
		"mopubId": "aaaaaaaaaaaaaaaaaaa3333",
		"slotId": "aaaaaaaaaaaaaaaaaaa3333",
		"timeout": "300"
	}]
}
```
Json结构：

数据结构-主结构
|  键元素 |   值内容   |   说明   |
| ------------- | ------------- | -------------- |
| appId | aaaaaaaaaaaaaa | APS上的App ID |
| date | 20200306 | 修改配置的日期，如果需要更改，一定要改变这个值 |
| slotKey | 数组 | 每一个集成APS的广告位，都需要创建一个子元素 |

数据结构-子元素
|  键元素 |   值内容   |   说明   |
| ------------- | ------------- | -------------- |
| mopubId | aaaaaaaaaaaaaaaaaaa1111 | 对应的Mopub广告位ID |
| slotId | aaaaaaaaaaaaaaaaaaa1111 | 对应APS上的广告位ID |
| timeout | 500 | 此广告位的APS超时时间，如果超出了就不会等待APS返回值 |

1.2 事件打点：


Load_aps_banner_failed: Banner load failed.

Load_aps_banner_success: Banner load success.

Load_aps_banner_success_timeout: Banner result callback timeout.


Load_aps_mrec_failed: Mrec load failed.

Load_aps_mrec_success: Mrec load success.

Load_aps_mrec_success_timeout: Mrec result callback timeout.


Load_aps_full_failed: Interstitial load failed.

Load_aps_full_success: Interstitial load success.

Load_aps_full_success_timeout: Interstitial result callback timeout.

No parameters.

1.3 注意点
1. 更改/删除，需要新的配置，而不是不配置。