
此文档只为支持ADSDK1.5.1以上版本

## Content

[1. 添加项目的AppId](#1-%E6%B7%BB%E5%8A%A0%E9%A1%B9%E7%9B%AE%E7%9A%84appid)



## Guide

### 1. 添加项目的AppId

AppID：获取方式：
1.1 在Mopub中，创建一个Banner广告位
1.2 关闭Banner的自动刷新
1.3 添加App必须有的Lineitem，这个Lineitem配置在最后一层。
配置方式：
Custom event class: com.mopub.mobileads.ConfigDoneCustomBanner
Custom event data: {}

### 2. 配置第三方ID控制

#### 2.1 APS 支持：

配置方式：
Custom event class: com.mopub.mobileads.ApsConfigCustomBanner
Custom event data: {"appId":"aps_app_id","mopubId":"mopub_unit_id","slotId":"aps_slot_id","timeout":"500"}
参数说明：
appId： app在APS中的ID。
mopubId： 此APS广告位，对应的Mopub Unit ID。
slotId： 此APS广告位的Slot ID。




