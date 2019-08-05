# Android2.2.1_HBuilder集成文档

<a name="IdYjW"></a>
## 创建应用

应用的创建流程及APPID/APPKEY的获取，请查看「[账号创建](http://flash.253.com/document/details?lid=292&cid=91&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)」文档<br />**注意：如果应用有多个包名或签名不同的马甲包，须创建多个对应包名和签名的应用，否则马甲包将报包名或签名校验不通过。**[]()

<a name="oXsaH"></a>
## 引用方式
```
const dcRichAlert = uni.requireNativePlugin('CLSDK-ShanYanSDKModule')
```

<a name="2cb0d146"></a>
# []()二.SDK使用说明
<a name="64eeb036"></a>
## []()1.初始化

使用一键登录功能前，必须先进行初始化操作，**必须放在主线程。**

方法原型

```java
init(options,callback)
```

参数描述<br />**options {Object} 相关选项**

| 属性 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appid | String | 是 | 闪验平台获取到的appid |
| appkey | String | 是 | 闪验平台获取到的appkey |

**callback {function (result)} 回调方法**

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| code | int | code为1022:成功；其他：失败 |
| result | String | 返回信息 |

示例代码

```java
dcRichAlert.init({
			appid: 'loXN4jDs',
			appkey: 'anOiEQaQ'
			},
			result => {
			console.log("callback---button--code===" + result.code + "result==" + result.result);
			}
				);
```

**注意：初始化不要放在申请权限方法内，否则用户拒绝权限会造成后续方法没有回调。**

<a name="43f0e755"></a>
## []()[]()2.预取号

在初始化成功回调里调用，可缩短拉起授权页时间，该方法会进行网络请求。

- **建议在判断当前用户属于未登录状态时使用，****已登录状态请不要调用该方法**
- 建议在执行一键登录的方法前，提前一段时间调用此方法，比如在启动页的onCreate（）方法中，或者app启动的application中的onCreate（）
- 预取号有效期：60s(电信)/30min(联通)/60min(移动)。SDK内部已判断预取号是否有效，客户端不必处理。
- 此方法需要1~2s的时间取得临时凭证，不建议和拉起授权页方法一起串行调用
- 不建议频繁的多次调用和在拉起授权页后调用



方法原型：

```java
getPhoneInfo(callback)
```

参数描述<br />**callback {function (result)} 回调方法**

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| code | int | code为1022:成功；其他：失败 |
| result | String | 返回信息 |

示例代码：

```java
dcRichAlert.getPhoneInfo(
       result => {
        console.log("callback---button--code========"+result.code+"result===="+result.result);
         });
```

<a name="c654fd45"></a>
## []()[]()3.拉起授权页

- 调用拉起授权页方法后将会调起运营商授权页面。**已登录状态请勿调用 。**
- **每次调用拉起授权页方法前均需先调用授权页配置方法，否则授权页可能会展示异常。**
- 3秒之内只能调用一次，否则SDK返回请求频繁。

方法原型：

```java
init(options,opencallback,callback)
```

参数描述<br />**options {boolean} 相关选项**

| 属性 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | boolean | 是 | 点击授权页一键登录按钮有回调时是否自动销毁授权页：<br />true：自动销毁<br />false:不自动销毁，开发者需主动调用销毁授权页方法进行授权页销毁操作  |

**opencallback {function (result)} 回调方法：用于监听授权页是否被拉起成功**

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| code | int | code为1000：授权页成功拉起<br />其他：失败 |
| result | String | 返回信息 |

**callback {function (result)} 回调方法：用于监听授权页拉起成功后的页面点击**

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| code | int | code为1000：成功；其他：失败 |
| result | String | 返回信息 |

示例代码

```java
dcRichAlert.openLoginAuth(true,
        result => {
        console.log("callback---button--code========"+result.code+"result===="+result.result);
        },
        result => {
        console.log("callback---button--code========"+result.code+"result===="+result.result);
        });
```
callback {function (result)} 回调code为1000时，result的返回为

```json
{
"appId": "",
"accessToken": "",
"telecom": "",
"timestamp": "",
"randoms": "",
"version": "",
"sign": "",
"device": ""
}
```

含义如下：

| **字段** | **类型** | **含义** |
| --- | --- | --- |
| appId | String | 当前项目的appid |
| accessToken | String | 用来和后台置换手机号。一次有效，有效期3min |
| telecom | String | 当前数据流量卡的运营商类型：<br />CMCC 移动<br />CTCC  电信<br />CUCC  联通 |
| timestamp | String | 网络时间戳 有效期3min |
| randoms | String | 随机数 |
| version | String | 后台接口版本号 |
| sign | String | 签名 |
| device | String | 设备型号 |

**注意：返回字段中的accessToken、sign、device字段值为base64字符串，其中包含特殊字符，在客户APP与客户后台交互时应避免使用URL拼接字符串的传值方式，会导致特殊字符丢失，最终导致请求闪验后台的置换手机号接口报“请求非法，签名校验不通过”。**

<a name="b57c3e07"></a>
## []()4.销毁授权页
A.授权页面自动销毁<br />1.在授权登录页面，当用户主动点击左左上角返回按钮时，返回码为1011，SDK将自动销毁授权页；<br />2.安卓 SDK，当用户点击手机的硬件返回键（相当于取消登录），返回码为1011，SDK将自动销毁授权页<br />3.当用户设置一键登录或者其他自定义控件为自动销毁时，得到回调后，授权页面会自动销毁<br />
<br />B.授权页手动销毁<br />1.当设置一键登录为手动销毁时，点击授权页一键登录按钮成功获取token不会自动销毁授权页，**请务必在回调中处理完自己的逻辑后手动调用销毁授权页方法。**<br />2.当设置自定义控件为手动销毁时，**请务必在回调中处理完自己的逻辑后手动调用销毁授权页方法。**<br />**<br />方法原型

```java
finishAuthActivity()
```

示例代码

```java
dcRichAlert.finishAuthActivity();
```

**注意：点击授权页的返回按钮或者自定义控件时，请不要回调或者返回到的界面主线程中做耗时操作，避免堵塞授权页销毁，导致再次调用拉起授权页时返回请求频繁。**<br />**
<a name="TaOOp"></a>
## []()5.协议点击监听

需要对协议点击事件监听的用户，可调用此方法监听协议点击事件，无此需求可以不写。

方法原型

```java
setOnClickPrivacyListener(callback)
```
参数描述<br />**callback {function (result)} 回调方法**

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| code | int | code为0：点击运营商协议<br />code为1：点击自定义协议1<br />code为2：点击自定义协议2 |
| result | String | 协议名称 |
| operator | String | 对应授权页的运营商类型：<br />CMCC: 移动<br />CUCC: 联通<br />CTCC: 电信 |

示例代码

```java
  dcRichAlert.setOnClickPrivacyListener(
                result =>{
                console.log("callback---button--code========"+result.code+"result===="+result.result+"operator="+result.operator);
                 });
```
<a name="nyjv9"></a>
## []()[]()6.置换手机号
当一键登录外层code为1000时，您将获取到返回的参数，请将这些参数传递给后端开发人员，并参考「[服务端](http://flash.253.com/document/details?lid=300&cid=93&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)」文档来实现获取手机号码的步骤。

<a name="1e4a3243"></a>
# []()三.授权页界面修改

<a name="33d30980"></a>
## []()1.设计规范
**![闪验220授权页规范.jpg](https://cdn.nlark.com/yuque/0/2019/jpeg/245131/1560740963497-fd6225da-17f9-46f1-a515-af5a909bc9ae.jpeg#align=left&display=inline&height=1673&name=%E9%97%AA%E9%AA%8C220%E6%8E%88%E6%9D%83%E9%A1%B5%E8%A7%84%E8%8C%83.jpg&originHeight=1673&originWidth=1692&size=754509&status=done&width=1692)注意：开发者不得通过任何技术手段，将授权页面的隐私栏、品牌露出内容隐藏、覆盖，对于接入闪验SDK并上线的应用，我方和运营商会对授权页面做审查，如果有出现未按要求设计授权页面，我方有权将应用的登录功能下线。**

<a name="9eed332c"></a>
## []()2.授权页配置

调用该方法可实现对三网运营商授权页面个性化设计，**每次调用拉起授权页方法前必须先调用该方法**，否则授权界面会展示异常。（**三网界面配置内部实现逻辑不同，请务必使用移动、联通、电信卡分别测试三网界面**）

方法原型

```java
setAuthThemeConfig(options)
```

**参数说明options {Object} 相关选项**

| **方法** | **参数类型** | **说明** |
| --- | --- | :---: |
| setAuthBGImgPath | Drawable | 设置授权页背景图片 |

授权页导航栏

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| setNavColor | int | 设置导航栏背景颜色 |
| setNavText | string | 设置导航栏标题文字 |
| setNavTextColor | int | 设置导航栏标题文字颜色 |
| setNavTextSize | int（单位sp） | 设置导航栏标题文字大小 |
| setNavReturnImgPath | Drawable | 设置导航栏返回按钮图标 |
| setNavReturnImgHidden | boolean | 设置导航栏返回按钮是否隐藏（true：隐藏；false：不隐藏） |
| setNavReturnBtnWidth | int（单位dp） | 设置导航栏返回按钮宽度 |
| setNavReturnBtnHeight | int（单位dp） | 设置导航栏返回按钮高度 |
| setNavReturnBtnOffsetRightX | int（单位dp） | 设置导航栏返回按钮距离屏幕右侧X偏移 |
| setNavReturnBtnOffsetX | int（单位dp） | 设置导航栏返回按钮距离屏幕左侧X偏移 |
| setNavReturnBtnOffsetY | int（单位dp） | 设置导航栏返回按钮距离屏幕上侧Y偏移 |
| setAuthNavHidden | boolean | 设置导航栏是否隐藏（true：隐藏；false：不隐藏） |
| setAuthNavTransparent | boolean | 设置导航栏是否透明（true：透明；false：不透明） |

授权页logo

| **方法** | **参数类型** | **说明** |
| :---: | --- | :---: |
| setLogoImgPath | Drawable | 设置logo图片 |
| setLogoWidth | int（单位dp） | 设置logo宽度 |
| setLogoHeight | int（单位dp） | 设置logo高度 |
| setLogoOffsetY | int（单位dp） | 设置logo相对于标题栏下边缘y偏移 |
| setLogoOffsetBottomY | int（单位dp） | 设置logo相对于屏幕底部y偏移 |
| setLogoHidden | boolean | 设置logo是否隐藏（true：隐藏；false：不隐藏） |
| setLogoOffsetX | int（单位dp） | 设置logo相对屏幕左侧X偏移 |

授权页号码栏

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| setNumberColor | int | 设置号码栏字体颜色 |
| setNumFieldOffsetY | int（单位dp） | 设置号码栏相对于标题栏下边缘y偏移 |
| setNumFieldOffsetBottomY | int（单位dp） | 设置号码栏相对于屏幕底部y偏移 |
| setNumFieldWidth | int（单位dp） | 设置号码栏宽度 |
| setNumFieldHeight | int（单位dp） | 设置号码栏高度 |
| setNumberSize | int(单位sp) | 设置号码栏字体大小 |
| setNumFieldOffsetX | int（单位dp） | 设置号码栏相对屏幕左侧X偏移 |

授权页登录按钮

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| setLogBtnText | string | 设置登录按钮文字 |
| setLogBtnTextColor | int | 设置登录按钮文字颜色 |
| setLogBtnImgPath | Drawable | 设置授权登录按钮图片 |
| setLogBtnOffsetY | int（单位dp） | 设置登录按钮相对于标题栏下边缘Y偏移 |
| setLogBtnOffsetBottomY | int（单位dp） | 设置登录按钮相对于屏幕底部Y偏移 |
| setLogBtnTextSize | int（单位sp） | 设置登录按钮字体大小 |
| setLogBtnHeight | int（单位dp） | 设置登录按钮高度 |
| setLogBtnWidth | int（单位dp） | 设置登录按钮宽度 |
| setLogBtnOffsetX | int（单位dp） | 设置登录按钮相对屏幕左侧X偏移 |

授权页隐私栏

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| setAppPrivacyOne | Object | 设置开发者隐私条款1名称和URL<br />参数1：名称<br />参数2：url |
| setAppPrivacyTwo | Object | 设置开发者隐私条款2名称和URL<br />参数1：名称<br />参数2：url |
| setPrivacyTextSize | int（单位sp） | 设置隐私栏字体大小 |
| setAppPrivacyColor | Object | 设置隐私条款名称颜色<br />参数1：基础文字颜色<br />参数2 :  协议文字颜色 |
| setPrivacyOffsetBottomY | int（单位dp） | 设置隐私条款相对于授权页面底部下边缘y偏移 |
| setPrivacyOffsetY | int（单位dp） | 设置隐私条款相对于授权页面标题栏下边缘y偏移 |
| setPrivacyOffsetX | int（单位dp） | 设置隐私条款相对屏幕左侧X偏移 |
| setPrivacyOffsetGravityLeft | int（单位dp） | 设置隐私条款文字左对齐 |
| setPrivacyState | boolean | 设置隐私条款的CheckBox是否选中（true：选中；false：未选中） |
| setUncheckedImgPath | Drawable | 设置隐私条款的CheckBox未选中时图片 |
| setCheckedImgPath | Drawable | 设置隐私条款的CheckBox选中时图片 |
| setCheckBoxHidden | boolean | 设置隐私条款的CheckBox是否隐藏（true：隐藏；false：不隐藏） |
| setPrivacyText | Object | 设置隐私条款名称外的文字，包含四个参数，参数示例（红色 字体为传入参数）：<br />同意《***》和《***》、《***》并授权闪验获取本机号码<br />参数1: 同意<br />参数2：和<br />参数3：、<br />参数4：并授权闪验获取本机号码 |

授权页slogan

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| setSloganTextColor | int | 设置slogan文字颜色 |
| setSloganTextSize | int（单位sp） | 设置slogan文字字体大小 |
| setSloganOffsetY | int（单位dp） | 设置slogan相对于标题栏下边缘y偏移 |
| setSloganHidden | boolean | 设置slogan是否隐藏（true：隐藏；false：不隐藏） |
| setSloganOffsetBottomY | int（单位dp） | 设置slogan相对屏幕底部Y偏移 |
| setSloganOffsetX | int（单位dp） | 设置slogan相对屏幕左侧X偏移 |

授权页loading

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| setLoadingView | View | 设置自定义loading |

**setAppPrivacyOne{Object}**

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| title | String  | 协议名称 |
| url | String  | 协议链接 |

**setAppPrivacyTwo{Object}**

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| title | String  | 协议名称 |
| url | String  | 协议链接 |

**setAppPrivacyColor{Object}**

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| baseColor | String  | 协议基础颜色 |
| privacyColor | String  | 协议名称颜色 |

**setPrivacyText{Object}**

| **方法** | **参数类型** | **说明** |
| --- | --- | --- |
| privacyTextOne | String  | 协议外第一段描述 |
| privacyTextTwo | String  | 协议外第二段描述 |
| privacyTextThree | String  | 协议外第三段描述 |
| privacyTextFour | String  | 协议外第四段描述 |


**注意：**<br />**a.控件X偏移如果不设置默认居中。**

<a name="456d1eae"></a>
## []()3.添加自定义控件

调用该方法可实现在授权页添加自定义控件。

方法原型
<a name="d41d8cd9-3"></a>
### []()[]()
```java
public ShanYanUIConfig.Builder addCustomView(View view, boolean isFinish, boolean type, ShanYanCustomInterface shanYanCustomInterface) {}
```

参数说明

| **参数** | **参数类型** | **说明** |
| --- | --- | --- |
| view（必填） | View | 自定义控件对象 |
| isFinish（必填） | boolean | 是否需要销毁授权页：true销毁 false不销毁 |
| type（必填） | boolean | 设置自定义控件的位置：<br />true为授权页导航栏<br />false为授权页空白处 |
| shanYanCustomInterface | ShanYanCustomInterface | 自定义控件监听 |

**注意：如果添加布局为自定义控件，监听实现请参考demo示例。**

示例代码：

```java
 dcRichAlert.setAuthThemeConfig({
        setAuthBGImgPath:'static/sy_login_bg.png',
        setNavColor:'#ff0000',
        setAppPrivacyOne:{
        title:'用户协议1',
        url:"http://flash.253.com/"
        },
         setPrivacyText:{
                privacyTextOne:'登录即同意',
                privacyTextTwo:"、",
                privacyTextThree:'和',
                privacyTextFour:'并授权登录'
                }
        }
        );
```
**
<a name="bar7j"></a>
## []()4.设置弹窗样式

调用该方法可实现将授权页设置成弹窗样式。

方法原型
<a name="KPXN2"></a>
### []()[]()
```java
setDialogTheme(boolean isdialogTheme, int dialogWidth, int dialogHeight, int dialogX, int dialogY ,boolean isDialogBottom) {}
```

参数说明

| **参数** | **参数类型** | **说明** |
| --- | --- | --- |
| isdialogTheme（必填） | boolean | 是否用弹窗样式：true 弹窗样式 false 非弹窗样式 |
| dialogWidth（必填） | int（单位dp） | 授权页弹窗宽度 |
| dialogHeight（必填） | int（单位dp） | 授权页弹窗高度 |
| dialogX | int（单位dp） | 授权页弹窗X偏移量（以屏幕中心为原点） |
| dialogY | int（单位dp） | 授权页弹窗Y偏移量（以屏幕中心为原点） |
| isDialogBottom | boolean | 授权页弹窗是否贴于屏幕底部：<br />true：显示到屏幕底部，dialogY参数设置将无效<br />false：不显示到屏幕底部，以dialogY参数为准 |

<a name="3924543b"></a>
# []()[]()四.返回码
该返回码为闪验SDK自身的返回码，请注意1003及1023错误内均含有运营商返回码，具体错误在碰到之后查阅「[返回码](http://flash.253.com/document/details?lid=301&cid=93&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)」

| 返回码 | 返回码描述 |
| :---: | :---: |
| 1000 | 一键登录成功，解析result，可得到网络请求参数 |
| 1001 | 运营商通道关闭 |
| 1002 | 运营商信息获取失败 |
| 1003 | 一键登录获取token失败 |
| 1006 | 未开启移动数据网络 |
| 1007 | 网络请求失败 |
| 1008 | 未开启网络 |
| 1009 | 未检测到SIM卡 |
| 1011 | 点击返回，用户取消免密登录 |
| 1014 | SDK内部异常 |
| 1015 | 移动获取取号失败 |
| 1016 | APPID为空 |
| 1017 | APPKEY为空 |
| 1018 | 无网络（缺少时间参数） |
| 1019 | 其他错误 |
| 1020 | 非三大运营商，无法使用一键登录功能 |
| 1021 | 运营商信息获取失败（accessToken失效） |
| []()1022 | 网络初始化、预取号成功 |
| 1023 | 预初始化失败 |
| 1025 | 非联通号段（目前联通号段 46001 46006 46009） |
| 1030 | 未获取到READ_PHONE_STATE权限 |
| 1031 | 请求过于频繁 |
| 1032 | 用户禁用 |


# HBuilder iOS集成文档

<a name="oTlgD"></a>
# 概述

**当前版本：2.2.1**<br />**发版时间：2019年07月31**<br />**文档最后更新时间：2019年07月31日**

**常见问题请移步至****「**[**对接问题**](http://flash.253.com/document/details?lid=297&cid=92&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)**」**<br />**崩溃问题请移步至****「****[崩溃问题](http://flash.253.com/document/details?lid=297&cid=92&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)」**<br />[](http://flash.253.com/document/details?labelId=374&labelName=%E5%8D%87%E7%BA%A7%E6%8C%87%E5%8D%97&cateId=93&productCode=28&productName=%E9%97%AA%E9%AA%8CSDK)
<a name="blko4"></a>
# [](https://www.yuque.com/api253/shanyan/huu58b#blko4)
<a name="EHAyn"></a>
# [](https://www.yuque.com/api253/shanyan/huu58b#EHAyn)一.准备工作

<a name="hxy0m"></a>
## [](https://www.yuque.com/api253/shanyan/huu58b#hxy0m)前置条件

- 闪验SDK支持Xcode 9.4.1，iOS8.0+及以上版本。
- 闪验SDK支持中国移动、联通、电信4G的取号能力。
- 闪验SDK支持网络环境为

a.纯数据网络<br />b.数据网络与wifi网络双开

- 对于双卡手机，闪验SDK取当前流量卡号

<a name="zltx8"></a>
## [](https://www.yuque.com/api253/shanyan/huu58b#zltx8)创建应用

**提示：一个应用对应一个appid，多个应用（不同bundleID）需在闪验平台创建多个应用以对应多个appid<br />**<br />应用的创建流程及APPID/APPKEY的获取，请查看「[账号创建](http://flash.253.com/document/details?lid=292&cid=91&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)」文档

<a name="4CYnF"></a>
## [](https://www.yuque.com/api253/shanyan/huu58b#4CYnF)快速体验Demo
将创建应用时获得的AppID、AppKey填入Demo工程中.pch文件，修改工程BundleID为创建应用时绑定的BundleID即可

<a name="6cIsX"></a>
## [](https://www.yuque.com/api253/shanyan/huu58b#6cIsX)开发环境搭建

- 在线打包方式：插件市场直接加入项目
- 离线打包方式：插件市场下载离线包放入项目原生插件目录

<a name="Zw4un"></a>
# SDK使用说明


![1561022125387-45f1d6ad-3094-4829-9c7a-f348e1b83e2b.png](https://cdn.nlark.com/yuque/0/2019/png/245304/1564624729444-e373eecd-3e48-4db0-a56b-f1932860801a.png#align=left&display=inline&height=448&name=1561022125387-45f1d6ad-3094-4829-9c7a-f348e1b83e2b.png&originHeight=448&originWidth=746&size=101275&status=done&width=746)

<a name="FFkJd"></a>
## 引用方式
```
const shanYanSDKModule = uni.requireNativePlugin('CLSDK-ShanYanSDKModule'); 
```

<a name="I5ec7"></a>
### 初始化
方法原型

```objectivec
/**初始化*/
func init(option: callBack:)
```

参数描述

|  | 参数 | 是否必填 | 类型 | 说明 |
| --- | --- | --- | --- | --- |
| option | appId  | **必填** | String | 闪验appID |
|  | appKey  | **必填** | String | 闪验appKey |
| callBack |  | **选填** | CLComplete | 初始化回调block，可以在此回调block中接收初始化情况，也可以不关心初始化结果 |


**CLComplete:所有callBack的统一形式**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| code | Number | 外层code |
| message | String | 外层描述(概要) |
| data | Object | 数据 |
| errorCode | Number | 内层code |
| errorDomain | String | 外层描述 |
| errorUserInfo | Object | 错误详情 |




**接口作用**<br />**<br />初始化SDK :传入用户的appID、appKey,获取本机运营商,读取缓存,获取运营商配置,初始化SDK

**使用场景**<br />**

- 建议在app启动时调用 即App.vue的onLaunch事件中
- 必须在一键登录前至少调用一次
- 只需调用一次，多次调用不会多次初始化，与一次调用效果一致

**请求示例代码**

```jsx
App.vue

<script>	

	const shanYanSDKModule = uni.requireNativePlugin('CLSDK-ShanYanSDKModule'); //调用

	export default {
		
		onLaunch: function() {
			//初始化
			shanYanSDKModule.init({
				'appid' : 'eWWfA2KJ',
				'appkey' : 'tDo3Ml2K',
			},result => {
				console.log(JSON.stringify(result));
			});
			console.log('App Launch');
		},
	}
</script>
```

<a name="J6puz"></a>
### 预取号
方法原型

```jsx
/**
 * 预取号（获取临时凭证）
 * 建议在判断当前用户属于未登录状态时使用，已登录状态用户请不要调用该方法
 */
func preGetPhonenumber(callBack:CLComplete);
```

**接口作用**

**电信、联通、移动预取号** :初始化成功后，如果当前为电信/联通/移动，将调用预取号，可以提前获知当前用户的手机网络环境是否符合一键登录的使用条件，成功后将得到用于一键登录使用的临时凭证，默认的凭证有效期60s(电信)/30min(联通)/60min(移动)。

**使用场景**

- 建议在执行一键登录的方法前，提前一段时间调用此方法，比如调一键登录的vc的onLoad中，或者rootVC的rootVC中，或者app启动后，此调用将有助于提高闪验拉起授权页的速度和成功率
- 不建议调用后立即调用拉起授权页方法（此方法是异步）
- 此方法需要1~2s的时间取得临时凭证，因此也不建议和拉起授权页方法一起串行调用
- 不建议频繁的多次调用和在拉起授权页后调用
- **建议在判断当前用户属于未登录状态时使用，已登录状态用户请不要调用该方法**

**请求示例代码**
```jsx
login.vue

<script>
	import service from '../../service.js';
	import {
		mapState,
		mapMutations
	} from 'vuex'
	import mInput from '../../components/m-input.vue'

	const shanYanSDKModule = uni.requireNativePlugin('CLSDK-ShanYanSDKModule'); //调用

	export default {
		
		onLoad: function (option) { //option为object类型，会序列化上个页面传递的参数
							
			//预取号
			shanYanSDKModule.preGetPhonenumber((complete) => {
				console.log(JSON.stringify(complete));
			});
		},
```

<a name="wCSyi"></a>
## 3.拉起授权页

**在预取号成功后调用**，预取号失败不建议调用。调用拉起授权页方法后将会调起运营商授权页面。该方法会拉起登录界面，**已登录状态请勿调用 。**<br />**
```jsx
//闪验一键登录接口
shanYanSDKModule.quickAuthLoginWithConfigure(clUIConfigure:openLoginAuthListener:oneKeyLoginListener:);
```

参数描述

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| clUIConfigure  **必填** | CLUIConfigure | 授权页控件属性配置对象 |
| openLoginAuthListener  **选填** | CLComplete | 拉起授权页的回调，拉起页面成功失败均触发 |
| oneKeyLoginListener **必填** | CLComplete | **一键登录回调，用于接收一键登录的结果，点一键登录成功失败均触发，点自带的返回按钮也触发** |


使用场景

- 用户进行一键登录操作时，调用一键登录方法，如果初始化成功，SDK将会拉起授权页面，用户授权后，SDK将返回取号 token给到应用客户端。
- 可以在多处调用
- 需在调用预初始化方法之后调用

一键登录逻辑说明

- 存在调用预初始化时获取的临时凭证，调用一键登录方法将立即拉起授权页面
- openLoginAuthListener 拉起授权页监听回调，拉起成功或失败均触发
- 不存在临时凭证或临时凭证过期时(临时凭证有效期电信60s、联通30min、移动60min)，调用一键登录方法，将有一个很短的时延，待取号成功后拉起授权页面
- 取号失败时，返回失败 

请求示例代码

```jsx

				uni.showLoading({
					mask: true,
				})
				setTimeout(function () {
					uni.hideLoading();
				}, 5000);
				
				//配置界面
				
				let screenWidth_Portrait = plus.screen.resolutionWidth;//竖屏宽
				let screenHeight_Portrait = plus.screen.resolutionHeight;//竖屏宽
				let screenWidth_Landscape = plus.screen.resolutionHeight;//横屏宽(即竖屏高)
				let screenHeight_Landscape = plus.screen.resolutionWidth;//横屏高(即竖屏宽)
				
				var screenScale = screenWidth_Portrait/375.0;//相对iphone6屏幕
				if (screenScale > 1) {
					screenScale = 1;//大屏的无需放大
				}
				
				//竖屏
				//窗口中心
				let clAuthWindowOrientationCenterX_Portrait = screenWidth_Portrait*0.5;
				let clAuthWindowOrientationCenterY_Portrait = screenHeight_Portrait*0.5;
				
				//窗口宽高
				let clAuthWindowOrientationWidth_Portrait = screenWidth_Portrait * 0.8;
				let clAuthWindowOrientationHeight_Portrait = clAuthWindowOrientationWidth_Portrait * 0.8;
				
				let clLayoutLogoTop_Portrait = screenScale*25;
				let clLayoutLogoWidth_Portrait = 60*screenScale;
				let clLayoutLogoHeight_Portrait = 60*screenScale;
				let clLayoutLogoCenterX_Portrait = 0;
				
				let clLayoutPhoneCenterY_Portrait = -20*screenScale;
				let clLayoutPhoneLeft_Portrait = 50*screenScale;
				let clLayoutPhoneRight_Portrait = -50*screenScale;
				let clLayoutPhoneHeight_Portrait = 20*screenScale;
				
				let clLayoutLoginBtnCenterY_Portrait = clLayoutPhoneCenterY_Portrait + clLayoutPhoneHeight_Portrait*0.5*screenScale + 20*screenScale + 15*screenScale;
				let clLayoutLoginBtnHeight_Portrait = 30*screenScale;
				let clLayoutLoginBtnLeft_Portrait = 70*screenScale;
				let clLayoutLoginBtnRight_Portrait = -70*screenScale;
    
				let clLayoutAppPrivacyLeft_Portrait = 40*screenScale;
				let clLayoutAppPrivacyRight_Portrait = -40*screenScale;
				let clLayoutAppPrivacyBottom_Portrait = 0*screenScale;
				let clLayoutAppPrivacyHeight_Portrait = 45*screenScale;
    
				let clLayoutSloganLeft_Portrait = 0;
				let clLayoutSloganRight_Portrait = 0;
				let clLayoutSloganHeight_Portrait = 15*screenScale;
				let clLayoutSloganBottom_Portrait = clLayoutAppPrivacyBottom_Portrait - clLayoutAppPrivacyHeight_Portrait;

				//横屏
				//窗口中心
				let clAuthWindowOrientationCenterX_Landscape = screenWidth_Landscape*0.5;
				let clAuthWindowOrientationCenterY_Landscape = screenHeight_Landscape*0.5;
				
				//窗口宽高
				let clAuthWindowOrientationWidth_Landscape = screenWidth_Portrait * 0.8;//窗口宽度为竖屏宽度的0.8;
				let clAuthWindowOrientationHeight_Landscape = clAuthWindowOrientationWidth_Landscape * 0.8;//窗口高度为窗口宽度的0.8
    
				let clLayoutLogoWidth_Landscape = 60*screenScale;
				let clLayoutLogoHeight_Landscape = 60*screenScale;
				let clLayoutLogoCenterX_Landscape = 0;
				let clLayoutLogoTop_Landscape = 25*screenScale;
    
				let clLayoutPhoneCenterY_Landscape = -20*screenScale;
				let clLayoutPhoneLeft_Landscape = 50*screenScale;
				let clLayoutPhoneRight_Landscape = -50*screenScale;
				let clLayoutPhoneHeight_Landscape = 20*screenScale;
    
				let clLayoutLoginBtnCenterY_Landscape= clLayoutPhoneCenterY_Landscape + clLayoutPhoneHeight_Landscape*0.5*screenScale + 20*screenScale + 15*screenScale;
				let clLayoutLoginBtnHeight_Landscape = 30*screenScale;
				let clLayoutLoginBtnLeft_Landscape = 70*screenScale;
				let clLayoutLoginBtnRight_Landscape = -70*screenScale;
    
				let clLayoutAppPrivacyLeft_Landscape = 40*screenScale;
				let clLayoutAppPrivacyRight_Landscape = -40*screenScale;
				let clLayoutAppPrivacyBottom_Landscape = 0*screenScale;
				let clLayoutAppPrivacyHeight_Landscape = 45*screenScale;
    
				let clLayoutSloganLeft_Landscape = 0;
				let clLayoutSloganRight_Landscape = 0;
				let clLayoutSloganHeight_Landscape = 15*screenScale;
				let clLayoutSloganBottom_Landscape = clLayoutAppPrivacyBottom_Landscape - clLayoutAppPrivacyHeight_Landscape;

shanYanSDKModule.quickAuthLoginWithConfigure({
					
					clBackgroundImg: "static/img/eb9a0dae18491990a43fe02832d3cafa.jpg",
					
					shouldAutorotate: true,
					/**支持方向
					 * 如支持横竖屏，需同时设置 clOrientationLayOutPortrait 和 clOrientationLayOutLandscape
					 * 0:UIInterfaceOrientationMaskPortrait
					 * 1:UIInterfaceOrientationMaskLandscapeLeft
					 * 2:UIInterfaceOrientationMaskLandscapeRight
					 * 3:UIInterfaceOrientationMaskPortraitUpsideDown
					 * 4:UIInterfaceOrientationMaskLandscape
					 * 5:UIInterfaceOrientationMaskAll
					 * 6:UIInterfaceOrientationMaskAllButUpsideDown
					 * */
					supportedInterfaceOrientations: 5,
					
					/**偏好方向 
					 * -1:UIInterfaceOrientationUnknown
					 * 0:UIInterfaceOrientationPortrait
					 * 1:UIInterfaceOrientationPortraitUpsideDown
					 * 2:UIInterfaceOrientationLandscapeLeft
					 * 3:UIInterfaceOrientationLandscapeRight
					 * */
					//偏好方向默认Portrait preferredInterfaceOrientationForPresentation: Number(5),
					 
					clNavigationBackgroundClear: true,//导航栏透明
					clNavigationBackBtnImage: "static/img/close-white.png",//返回按钮图片
					clNavBackBtnAlimentRight: true,//返回按钮居右
					
					clLogoImage: "static/img/logo_shanyan_text.png",//logo图片
					
					clLoginBtnText: "本机号一键登录",//一键登录按钮文字
					clLoginBtnTextColor: [1,1,1,1.0],//rgba
					clLoginBtnBgColor: [0.2,0.8,0.2,1.0],//rgba
					clLoginBtnTextFont: 15*screenScale,
					clLoginBtnCornerRadius: 10,
					clLoginBtnBorderWidth: 0.5,
					clLoginBtnBorderColor: [0.1,0.8,0.1,1.0],//rgba 
					
					clPhoneNumberFont: 20.0*screenScale,

					clAuthTypeUseWindow: true,
					clAuthWindowCornerRadius: 20,
					
					clAppPrivacyColor: [[0.6,0.6,0.6,1.0],[0,1,0,1.0]],//2 item,commomTextColor and appPrivacyTextColor
					clAppPrivacyTextFont: 11*screenScale,
					clAppPrivacyTextAlignment: 0,//0: center 1: left 2: right
					clAppPrivacyFirst: ["测试连接A","https://www.baidu.com"],// 2 item, name and url
					clAppPrivacySecond: ["测试连接B","https://www.sina.com"],// 2 item, name and url
					
					clCheckBoxVerticalAlignmentToAppPrivacyCenterY: true,
					clCheckBoxSize: [30*screenScale,30*screenScale],//2 item, width and height
					clCheckBoxImageEdgeInsets: [2*screenScale,10*screenScale,13*screenScale,5*screenScale],//4 item, top left bottom right
					clCheckBoxUncheckedImage: "static/img/checkBoxNor.png",
					clCheckBoxCheckedImage: "static/img/checkBoxSEL.png",
					
					clLoadingSize : [50, 50],//2 item, width and height
					clLoadingTintColor : [0.2,0.8,0.2,1],
					clLoadingBackgroundColor : [1,1,1,1],
					clLoadingCornerRadius : 5,
					
					//竖屏布局对象
					clOrientationLayOutPortrait:{
						//窗口
						clAuthWindowOrientationWidth : clAuthWindowOrientationWidth_Portrait,
						clAuthWindowOrientationHeight : clAuthWindowOrientationHeight_Portrait,
						
						clAuthWindowOrientationCenterX : clAuthWindowOrientationCenterX_Portrait,
						clAuthWindowOrientationCenterY : clAuthWindowOrientationCenterY_Portrait,
    
						//控件
						clLayoutLogoWidth : clLayoutLogoWidth_Portrait,
						clLayoutLogoHeight : clLayoutLogoHeight_Portrait,
						clLayoutLogoCenterX : clLayoutLogoCenterX_Portrait,
						clLayoutLogoTop : clLayoutLogoTop_Portrait,
    
						clLayoutPhoneCenterY : clLayoutPhoneCenterY_Portrait,
						clLayoutPhoneHeight : clLayoutPhoneHeight_Portrait,
						clLayoutPhoneLeft : clLayoutPhoneLeft_Portrait,
						clLayoutPhoneRight : clLayoutPhoneRight_Portrait,
    
						clLayoutLoginBtnCenterY : clLayoutLoginBtnCenterY_Portrait,
						clLayoutLoginBtnHeight : clLayoutLoginBtnHeight_Portrait,
						clLayoutLoginBtnLeft : clLayoutLoginBtnLeft_Portrait,
						clLayoutLoginBtnRight : clLayoutLoginBtnRight_Portrait,
    
						clLayoutAppPrivacyLeft : clLayoutAppPrivacyLeft_Portrait,
						clLayoutAppPrivacyRight : clLayoutAppPrivacyRight_Portrait,
						clLayoutAppPrivacyBottom : clLayoutAppPrivacyBottom_Portrait,
						clLayoutAppPrivacyHeight : clLayoutAppPrivacyHeight_Portrait,
    
						clLayoutSloganLeft : clLayoutSloganLeft_Portrait,
						clLayoutSloganRight : clLayoutSloganRight_Portrait,
						clLayoutSloganHeight : clLayoutSloganHeight_Portrait,
						clLayoutSloganBottom : clLayoutSloganBottom_Portrait,
					},
					//横屏布局对象
					clOrientationLayOutLandscape:{
						//窗口
						clAuthWindowOrientationWidth : clAuthWindowOrientationWidth_Landscape,
						clAuthWindowOrientationHeight : clAuthWindowOrientationHeight_Landscape,
						
						clAuthWindowOrientationCenterX : clAuthWindowOrientationCenterX_Landscape,
						clAuthWindowOrientationCenterY : clAuthWindowOrientationCenterY_Landscape,
					    
						//控件
						clLayoutLogoWidth : clLayoutLogoWidth_Landscape,
						clLayoutLogoHeight : clLayoutLogoHeight_Landscape,
						clLayoutLogoCenterX : clLayoutLogoCenterX_Landscape,
						clLayoutLogoTop : clLayoutLogoTop_Landscape,
					    
						clLayoutPhoneCenterY : clLayoutPhoneCenterY_Landscape,
						clLayoutPhoneHeight : clLayoutPhoneHeight_Landscape,
						clLayoutPhoneLeft : clLayoutPhoneLeft_Landscape,
						clLayoutPhoneRight : clLayoutPhoneRight_Landscape,
					    
						clLayoutLoginBtnCenterY : clLayoutLoginBtnCenterY_Landscape,
						clLayoutLoginBtnHeight : clLayoutLoginBtnHeight_Landscape,
						clLayoutLoginBtnLeft : clLayoutLoginBtnLeft_Landscape,
						clLayoutLoginBtnRight : clLayoutLoginBtnRight_Landscape,
					    
						clLayoutAppPrivacyLeft : clLayoutAppPrivacyLeft_Landscape,
						clLayoutAppPrivacyRight : clLayoutAppPrivacyRight_Landscape,
						clLayoutAppPrivacyBottom : clLayoutAppPrivacyBottom_Landscape,
						clLayoutAppPrivacyHeight : clLayoutAppPrivacyHeight_Landscape,
					    
						clLayoutSloganLeft : clLayoutSloganLeft_Landscape,
						clLayoutSloganRight : clLayoutSloganRight_Landscape,
						clLayoutSloganHeight : clLayoutSloganHeight_Landscape,
						clLayoutSloganBottom : clLayoutSloganBottom_Landscape,
					},
				},
				openLoginAuthListenerResult => {
					//拉起授权页面回调
					uni.hideLoading();
					
					//debug_test
					uni.showToast({
						icon: "none",
						title: JSON.stringify(openLoginAuthListenerResult),
						duration: 3000
					});
				},
				oneKeyLoginListenerResult => {
					uni.hideLoading();
					//点一键登录回调	
					if (oneKeyLoginListenerResult.error != null){
						if(oneKeyLoginListenerResult.code == 1011){
							//提示：错误无需提示给用户，可以在用户无感知的状态下直接切换登录方式
							//用户取消登录（点返回）
							//处理建议：如无特殊需求可不做处理，仅作为交互状态回调，此时已经回到当前用户自己的页面
							//点击sdk自带的返回，无论是否设置手动销毁，授权页面都会强制关闭
						}else{
							//处理建议：其他错误代码表示闪验通道无法继续，可以统一走开发者自己的其他登录方式，也可以对不同的错误单独处理
							//1003    一键登录获取token失败
							//其他     其他错误//
                    
							//关闭授权页
							shanYanSDKModule.finishAuthControllerCompletion(oneKeyLoginListenerResult => {
								//如需跳转，code here:
								
							});
						}
					}else{
						//SDK获取Token成功
						
						//此处根据token调用户后台接口获取手机号，获取成功或失败后再调shanYanSDKModule.finishAuthControllerCompletion()关闭页面
						// //关闭授权页
						shanYanSDKModule.finishAuthControllerCompletion(oneKeyLoginListenerResult => {
							//如需跳转，code here:
						});
						
						//debug_test
						uni.showToast({
							icon: "none",
							title: JSON.stringify(oneKeyLoginListenerResult),
							duration: 3000
						});
					}
					

				});
			}
```

一键登录 `oneKeyLoginListenerResult:`正确返回示例

```json
completeResult->_data:
{
    accessToken = 2ebf48fbe75a45449ed78ecca9c5d93c;
    appId = xxxxxx;
    device = ZGV2aWNlPWlQaG9uZTd8aXA9MTcyLjE2LjExLjZ8RElEPTBkOGY2NzViZjdkYjRjZDdmMWI1YmM5NDI3NWIyZTQ0fHV1aWQ9MzBjZGU2ZTktYzZmOS00MGNhLTk4MjEtMzI4NGM0ZDViZDNj;
    randoms = "321bfcdb-bb34-4e3e-bbf7-def83d33bd76";
    sign = "sNeHtWihz7B4iTY1Fch5+ztllDA=";
    telecom = CTCC;
    timestamp = 1558771442361;
    version = "2.2.0";
}
```


| **字段** | **类型** | **含义** |
| --- | --- | --- |
| appId | String | 当前项目的appid |
| accessToken | String | token，置换令牌，用来和后台置换手机号。一次有效，有效期3min |
| telecom | String | 当前数据流量卡的运营商类型：<br />CMCC 移动<br />CTCC  电信<br />CUCC  联通 |
| timestamp | String | 网络时间 |
| randoms | String | 随机数 |
| version | String | 后台接口版本号 |
| sign | String | 签名 |
| device | String | 设备型号 |


ps:请注意返回字段中的accessToken、sign、device字段值为base64字符串，其中包含特殊字符，在客户APP与客户后台交互时应避免使用URL拼接字符串的传值方式，会导致特殊字符丢失，最终导致请求闪验后台的置换手机号接口报“请求非法，签名校验不通过”。

**一键登录 **`**quickAuthLoginWith:complete:**`**报错处理**<br />**<br />completeResult->_error:

- 用户取消登录(授权页点击返回) 【处理建议：若无特殊需求可不做处理】
- 用户选择其他方式登录(点击授权页自带的其他方式登录): 【处理建议：可根据实际情况跳转其他登录方式 】
- 其他错误 【处理建议：使用闪验通道失败，可根据实际情况跳转其他登录方式 】

**授权页销毁**

注：sdk拉起授权页成功后，只允许点击一次一键登录按钮。一键登录按钮点击一次后，只有sdk自带的左上角返回按钮可以交互，效果为强制关闭授权页，其他页面元素均会被禁用，以防止多次点击导致多次回调而出现异常。

sdk获取token回调后销毁界面
```jsx
//关闭授权页
shanYanSDKModule.finishAuthControllerCompletion(oneKeyLoginListenerResult => {
   //如需跳转，code here:
	//注：若未拉起授权页，调用此方法，callback不会触发
});
```
<a name="8w7D0"></a>
## 4.置换手机号

**使用场景**<br />SDK只获取token<br />SDK成功返回token后，开发者需自行调用置换手机号接口，此接口需要开发者调用由服务端接入闪验服务端生成的接口，上线前的调试阶段可以直接使用示例代码中的接口



<a name="AdFlP"></a>
# 三.授权界面修改

<a name="vc6Dc"></a>
## [](https://www.yuque.com/api253/shanyan/huu58b#vc6Dc)1.设计规范
**![闪验220授权页规范.jpg](https://cdn.nlark.com/yuque/0/2019/jpeg/245131/1560741002208-df48e456-c7eb-482e-9797-598010fcdfa5.jpeg#align=left&display=inline&height=1673&name=%E9%97%AA%E9%AA%8C220%E6%8E%88%E6%9D%83%E9%A1%B5%E8%A7%84%E8%8C%83.jpg&originHeight=1673&originWidth=1692&size=754509&status=done&width=1692)开发者不得通过任何技术手段，将授权页面的隐私栏、品牌露出内容隐藏、覆盖，对于接入闪验SDK并上线的应用，我方和运营商会对上线的应用授权页面做审查，如果有出现未按要求设计授权页面，将隐私栏、运营商品牌、授权登录按钮隐去不可见的设计，我方有权将应用的登录功能下线。**

<a name="Rdp5k"></a>
## [](https://www.yuque.com/api253/shanyan/huu58b#Rdp5k)2.页面可调整属性
**注：授权页基本控件均支持上、下、左、右、宽、高、水平中心、竖直中心布局设置，布局通过布局对象设置**


| 配置字段名 | 类型 | 类型说明 | 描述 |
| --- | --- | --- | --- |
| clBackgroundImg | String | 图片路径 | 授权页-背景图片 |
|  |  |  |  |
| clNavigationBarHidden | Bool | true/false | 导航栏 是否隐藏 |
| clNavigationBackgroundClear | Bool | true/false | 导航栏 背景透明 |
| clNavigationBackBtnImage | String | 图片路径 | 导航栏左侧返回按钮图片 |
| clNavigationBackBtnHidden | Bool | true/false | 导航栏自带返回按钮隐藏 |
| clNavBackBtnAlimentRight | Bool | true/false | 自带返回(关闭)按钮位置居右 |
| clNavigationBottomLineHidden | Bool | true/false | 导航栏分割线 是否隐藏 |
| clNavigationTintColor | Array | [r,g,b,a] | 导航栏 文字颜色 |
| clNavigationBarTintColor | Array | [r,g,b,a] | 导航栏 背景色 |
| clNavigationBackgroundImage | String | 图片路径 | 导航栏 背景图片 |
| clNavigationShadowImage | String | 图片路径 | 导航栏 导航栏底部分割线（图片 |
| clNavigationBarStyle | Number | 枚举值 | UIBarStyleBlack |
|  |  |  |  |
| clLogoImage | String | 图片路径 | LOGO图片 |
| clLogoCornerRadius | Number | float | LOGO图片 |
| clLogoHiden | Bool | true/false | LOGO显隐 |
|  |  |  |  |
| clPhoneNumberColor | Array | [r,g,b,a] | 手机号颜色 |
| clPhoneNumberFont | Number | float | 手机号字体 |
| clPhoneNumberTextAlignment | Number | 枚举值 | 手机号对齐方式 |
|  |  |  |  |
| clLoginBtnText | String | text | 按一键登录钮文字 |
| clLoginBtnTextColor | Array | [r,g,b,a] | 一键登录按钮文字颜色 |
| clLoginBtnBgColor | Array | [r,g,b,a] | 一键登录按钮背景颜色 |
| clLoginBtnTextFont | Number | float | 一键登录按钮文字字体 |
| clLoginBtnNormalBgImage | String | 图片路径 | 一键登录按钮背景图片 |
| clLoginBtnHightLightBgImage | String | 图片路径 | 一键登录按钮背景高亮图片 |
| clLoginBtnBorderColor | Array | [r,g,b,a] | 一键登录按钮边框颜色 |
| clLoginBtnCornerRadius | Number | float | 一键登录按钮圆角 |
| clLoginBtnBorderWidth | Number | float | 一键登录按钮边框 |
|  |  |  |  |
| clAppPrivacyColor | Array<Array> | [[r,g,b,a],[r,g,b,a]] | 隐私条款名称颜色：[基础文字颜色rgba,款颜色rgba] eg.[[1,0,1,1],[1,0.8,0.8,1]] |
| clAppPrivacyTextFont | Number | float | 隐私条款文字字体 |
| clAppPrivacyTextAlignment | Number | 枚举值 | 隐私条款文字对齐方式 |
| clAppPrivacyPunctuationMarks | Bool | true/false | 运营商隐私条款书名号 |
| clAppPrivacyLineSpacing | Number | float | 多行时行距 |
| clAppPrivacyNeedSizeToFit | Bool | true/false | 是否需要sizeToFit，设置后与宽高约束的冲突请自行考虑 |
| clAppPrivacyAbbreviatedName | String | text | 隐私条款--APP名称简写 默认取CFBundledisplayname 设置描述文本四后此属性无效 |
| clAppPrivacyFirst | Array | [name,url] | 隐私条款一:需同时设置Name和UrlString |
| clAppPrivacySecond | Array | [name,url] | 隐私条款二:需同时设置Name和UrlString |
| clAppPrivacyNormalDesTextFirst | String | text | 描述文本一 default:"同意" |
| clAppPrivacyNormalDesTextSecond | String | text | 描述文本二 default:"和" |
| clAppPrivacyNormalDesTextThird | String | text | 描述文本三 default:"、" |
| clAppPrivacyNormalDesTextFourth | String | text | 描述文本四 default: "并授权AppName使用认证服务" |
| clAppPrivacyWebBackBtnImage | String | 图片路径 | 隐私协议WEB页面导航返回按钮图片 |
|  |  |  |  |
| clSloganTextFont | Number | float | 运营商品牌标签文字字体 |
| clSloganTextColor | Array | [r,g,b,a] | 运营商品牌标签文字颜色 |
| clSlogaTextAlignment | Number | 枚举值 | 运营商品牌标签文字对齐方式 |
|  |  |  |  |
| clCheckBoxHidden | Bool | true/false | 协议勾选框 |
| clCheckBoxValue | Bool | true/false | 协议勾选框默认值（默认不选中 |
| clCheckBoxSize | Array | [width,height] | 协议勾选框 尺寸 |
| clCheckBoxImageEdgeInsets | Array | [top,left,bottom,right] | 协议勾选框 UIButton.image图片缩进 |
| clCheckBoxVerticalAlignmentToAppPrivacyTop | Bool | true/false | 协议勾选框 设置CheckBox顶部与隐私协议控件顶部对齐 |
| clCheckBoxVerticalAlignmentToAppPrivacyCenterY | Bool | true/false | 协议勾选框 设置CheckBox顶部与隐私协议控件竖向中心对齐 |
| clCheckBoxUncheckedImage | String | 图片路径 | 协议勾选框 非选中状态图片 |
| clCheckBoxCheckedImage | String | 图片路径 | 协议勾选框 选中状态图片 |
|  |  |  |  |
| clLoadingSize | Array | [width,height] | Loading 大小 |
| clLoadingCornerRadius | Number | float | Loading 圆角 |
| clLoadingBackgroundColor | Array | [r,g,b,a] | Loading 背景色 |
| clLoadingTintColor | Array | [r,g,b,a] | Loading Indicator渲染色 |
|  |  |  |  |
| shouldAutorotate | Bool | true/false | 是否支持自动旋转 |
| supportedInterfaceOrientations | Number | 枚举值 | 支持方向 |
| preferredInterfaceOrientationForPresentation | Number | 枚举值 | 默认方向 |
|  |  |  |  |
| clAuthTypeUseWindow | Bool | true/false | 以窗口方式显示 default is NO |
| clAuthWindowCornerRadius | Number | float | 窗口圆角 |
| clAuthWindowModalTransitionStyle | Number | 枚举值 | 弹出方式 |
|  |  |  |  |
| clOrientationLayOutPortrait | Object | CLOrientationLayOut | 布局类（竖屏） |
| clOrientationLayOutLandscape | Object | CLOrientationLayOut | 布局类（横屏） |


**CLOrientationLayOut**:

| 配置字段名 | 类型 |
| --- | --- |
| **LOGO图片** |  |
| clLayoutLogoLeft | Number |
| clLayoutLogoTop | Number |
| clLayoutLogoRight | Number |
| clLayoutLogoBottom | Number |
| clLayoutLogoWidth | Number |
| clLayoutLogoHeight | Number |
| clLayoutLogoCenterX | Number |
| clLayoutLogoCenterY | Number |
|  |  |
| **手机号显示控件** |  |
| clLayoutPhoneLeft | Number |
| clLayoutPhoneTop | Number |
| clLayoutPhoneRight | Number |
| clLayoutPhoneBottom | Number |
| clLayoutPhoneWidth | Number |
| clLayoutPhoneHeight | Number |
| clLayoutPhoneCenterX | Number |
| clLayoutPhoneCenterY | Number |
|  |  |
| **一键登录授权按钮  【不得隐藏】** |  |
| clLayoutLoginBtnLeft | Number |
| clLayoutLoginBtnTop | Number |
| clLayoutLoginBtnRight | Number |
| clLayoutLoginBtnBottom | Number |
| clLayoutLoginBtnWidth | Number |
| clLayoutLoginBtnHeight | Number |
| clLayoutLoginBtnCenterX | Number |
| clLayoutLoginBtnCenterY | Number |
|  |  |
| **隐私条款Privacy【运营商隐私条款 不得隐藏， 用户条款不限制】** |  |
| clLayoutAppPrivacyLeft | Number |
| clLayoutAppPrivacyTop | Number |
| clLayoutAppPrivacyRight | Number |
| clLayoutAppPrivacyBottom | Number |
| clLayoutAppPrivacyWidth | Number |
| clLayoutAppPrivacyHeight | Number |
| clLayoutAppPrivacyCenterX | Number |
| clLayoutAppPrivacyCenterY | Number |
|  |  |
| **运营商品牌标签："认证服务由中国移动/联通/电信提供** |  |
| clLayoutSloganLeft | Number |
| clLayoutSloganTop | Number |
| clLayoutSloganRight | Number |
| clLayoutSloganBottom | Number |
| clLayoutSloganWidth | Number |
| clLayoutSloganHeight | Number |
| clLayoutSloganCenterX | Number |
| clLayoutSloganCenterY | Number |
|  |  |
| **窗口模式** |  |
| 窗口中心 |  |
| clAuthWindowOrientationCenter | Number |
| 窗口左上角 |  |
| clAuthWindowOrientationOrigin | Number |
| 窗口大小：宽 |  |
| clAuthWindowOrientationWidth | Number |
| 窗口大小：高 |  |
| clAuthWindowOrientationHeight | Number |


<a name="HfbAi"></a>
# 四.返回码对照
<a name="EjJbX"></a>
## 外层错误码
同一外层码可能对应不同的内层码

| 外层返回码 | 返回码描述 |
| --- | --- |
| 1000 | 一键登录成功，解析result，可得到网络请求参数 |
| 1011 | 用户取消免密登录（点击返回按钮） |
| 1001 | SDK初始化失败 |
| 1023 | 预取号/取号失败 |
| 1003 | 拉起授权页失败/一键登录失败/获取token失败 |
| 1008 | 未开启移动网络 |
| 1009 | 未检测/识别到sim卡 |
| 其他 | 其他错误 |


<a name="jXvLy"></a>
## 内层错误码

**联通返回码**

| 状态码 | 信息（msg） | 示例说明 |
| --- | --- | --- |
| 100 | 成功 |  |
| 101 | 鉴权失败 | 公钥或者apiKey不正确 |
| 103 | 成功（无数据返回） |  |
| 104 | 系统繁忙 |  |
| 100000 | 通用，未明确定义的其他错误 |  |
| 100001 | 网络出错 | apiKey配置错误或者404错误 |
| 100002 | 参数错误 | 服务未初始化 |
| 100003 | 数据格式错误 | 服务器返回结果在客户端解析出错 |
| 100004 | 无结果 | 服务器返回null |
| 100005 | 数据不匹配 | 短信上行的认证结果与填入的不匹配计为认证失败 |
| 100006 | 包名不匹配 | 服务器返回的结果非本app计为失败 |
| 100007 | apikey为空 | 应用未填入apiKey密钥 |
| 100008 | 超时 | 取号或认证时间超过超时时间 |
| 100009 | 取消 | 用户取消操作，计为失败 |
| 100012 | 无公钥 | 应用未填入公钥 |
| 100016 | 公钥出错 |  |
| 2001 | 取号/认证失败 |  |
| 5001 | 序列号不存在 | seq过期或已使用（seq只能使用一次） |
| 6001 | 参数出错 | 配置信息填写错误 |
| 6002 | 应用信息错误 |  |
| 6003 | SDK信息错误 |  |
| 6005 | 接入信息错误 |  |
| 6006 | 获取接入信息流控类型错误 |  |
| 6008 | 流控超限 |  |
| 6009 | 设备信息未注册 |  |
| 6010 | 应用秘钥信息不匹配 |  |
| 7004 | 公司或应用ID信息出错 |  |
| 8001 | 无支付权限 |  |
| 8002 | 余额不足 |  |


**电信返回码**

| 返回码 | 返回码描述 |
| --- | --- |
| 0 | 请求成功 |
| -64 | permission-denied(无权限访问) |
| -65 | API-request-rates-Exceed-Limitations(调用接口超限) |
| -10001 | 取号失败 |
| -10002 | 参数错误 |
| -10003 | 解密失败 |
| -10004 | ip受限 |
| -10005 | 异网取号回调参数异常 |
| -10006 | Mdn取号失败，且属于电信网络 |
| -10007 | 重定向到异网取号 |
| -10008 | 超过预设取号阈值 |
| -10009 | 时间戳过期 |
| -20005 | sign-invalid(签名错误） |
| -7999 | 服务不可用（其他错误，默认返回值） |
| -8000 | responseCode非200（网络错误，http状态码错误） |
| -8001 | 请求网络异常 |
| -8100 | 无网络连接（网络错误） |
| -8101 | 获取失败（切换失败） |
| -9999 | 网络故障(networkauth-fail) |
| -30003 | topClass-invalid |
| -8003 | 请求超时 |


**移动返回码**

| 返回码 | 返回码描述 |
| --- | --- |
| 103000 | 成功 |
| 102101 | 无网络 |
| 102102 | 网络异常 |
| 102103 | 未开启数据网络 |
| 102121 | 用户取消登录 |
| 102203 | 输入参数错误 |
| 102223 | 数据解析异常 |
| 102507 | 请求超时 |
| 102508 | 数据网络切换失败 |
| 200002 | 手机未安装sim卡 |
| 200005 | 用户未授权（READ_PHONE_STATE） |
| 200006 | 用户未授权（SEND_SMS） |
| 200007 | authType仅使用短信验证码认证 |
| 200008 | 1. authType参数为空；2. authType参数不合法； |
| 200009 | 应用合法性校验失败（包名包签名未填写正确） |
| 200010 | 预取号时imsi获取失败或者没有sim卡 |
| 200012 | 取号失败，跳短信验证码登录 |
| 200013 | 短信上行发送短信失败（短信上行） |
| 200014 | 手机号码格式错误（短验） |
| 200015 | 短信验证码格式错误 |
| 200016 | 更新KS失败 |
| 200017 | 非移动卡不支持短信上行 |
| 200018 | 不支持网关登录 |
| 200019 | 不支持短信验证码登录 |
| 200020 | 用户取消登录 |
| 200021 | 数据解析异常（服务器异常可重新尝试） |
| 200022 | 无网络状态 |
| 200023 | 请求超时 |
| 200024 | 数据网络切换失败 |
| 200025 | 未知错误一般出现在线程捕获异常，请配合异常打印分析 |
| 200026 | 输入参数错误 |
| 200027 | 预取号时未开启数据流量 |
| 200028 | 网络请求出错（根据日志分析） |
| 200029 | 请求出错,上次请求未完成 |
| 200030 | 没有初始化参数 |
| 200031 | 生成token失败 |
| 200032 | KS缓存不存在 |
| 200033 | 复用中间件获取Token失败 |
| 200034 | 预取号token失效 |
| 200035 | 协商ks失败 |
| 200036 | 预取号失败 |
| 200037 | 获取不到openid |
| 200038 | 电信重定向失败 |
| 200039 | 电信取号接口返回失败 |
| 200040 | UI资源加载异常 |
| 200042 | 授权页弹出异常 |
| 200050 | EOF异常：Socket创建或发送接收数据失败或用户未授权蜂窝权限 |
| 200060 | 用户点击“切换账号”且使用应用自己的短信验证码时返回 |
| 200062 | 联通号码不支持预取号 |
| 200063 | 电信号码不支持预取号 |
|  |  |
| 获取手机号码接口返回码 |  |
| 返回码 | 返回码描述 |
| 103000 | 返回成功 |
| 103101 | 签名错误 |
| 103102 | 包名/包签名/bundle id错误 |
| 103106 | 输入手机号不合法（短验） |
| 103107 | 已存在相同的随机数（短验） |
| 103108 | 短信验证码错误 |
| 103109 | 短信验证码超时 |
| 103111 | wap网关IP错误 |
| 103112 | 错误的请求 |
| 103113 | token校验错误 |
| 103119 | appid不合法 |
| 103122 | btid不存在 |
| 103125 | 手机号格式错误（短验） |
| 103127 | 证书验证：版本过期 |
| 103133 | sourceid不合法 |
| 103138 | appid已存在 |
| 103139 | sourceid已存在 |
| 103202 | 缓存用户不存在或者验证短信输入失败次数过多 |
| 103203 | 缓存用户不存在（短信上行） |
| 103204 | 缓存随机数不存 |
| 103205 | 服务器异常 |
| 103207 | 发送短信失败 |
| 103211 | 其他错误 |
| 103214 | 访问缓存或数据库错误 |
| 103401 | 消息签名为空 |
| 103404 | 加密失败 |
| 103408 | 此sourceId注册已达上限99次 |
| 103409 | query参数为空 |
| 103412 | 无效的请求 |
| 103414 | 参数效验异常 |
| 103505 | 重放攻击 |
| 103511 | 源IP不合法 |
| 103810 | token校验失败，接口版本不一致 |
| 103811 | token为空 |
| 103901 | 短信验证码下发次数已达上限 (一分钟内最多5次,一天最多10次) |
| 103902 | 临时取号凭证scrip校验失败 |
| 103911 | 请求过于频繁（短信校验） |
| 103922 | 自动升级文件没找到 |
| 104201 | token已经被校验过或者超时失效 |
| 104202 | 短信验证失败过多 |
| 105001 | 联通网关取号失败 |
| 105002 | 移动网关取号失败 |
| 105003 | 电信网关取号失败 |
| 105005 | 短信上行发送信息为空 |
| 105007 | 手机号码格式错误（短信上行） |
| 105008 | 短信内容为空（短信上行） |
| 105010 | script失效或者非法 |
| 105011 | 参数加密的私钥失效或者非法 |
| 105012 | 不支持电信取号 |
| 105013 | 不支持联通取号 |
| 105018 | 用户权限不够 |
| 105019 | 应用未授权（未勾选能力） |
| 105302 | AppId不在白名单 |


<a name="X6dq5"></a>
# 五.已知问题

**更多问题查询请移步至**[**【常见问题】**](http://flash.253.com/document/details?lid=297&cid=92&pc=28&pn=%25E9%2597%25AA%25E9%25AA%258CSDK)

**1.ATS开关(Http与Https)**<br />目前运营商个别接口为http请求，对于全局禁用Http的项目，需要设置Http白名单。以下为运营商http接口host名单：<br />*.cmpassport.com、id6.me、123.125.99.8:9001、ms.zzx9.cn、mdn.open.wo.cn、10.99.255.231，*为通配符，建议按以下方式配置Info.plist

```jsx
<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSExceptionDomains</key>
		<dict>
			<key>zzx9.cn</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>cmpassport.com</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>id6.me</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>wostore.cn</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
			<key>mdn.open.wo.cn</key>
			<dict>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
			</dict>
		</dict>
	</dict>
```


**2.移动报 ****获取移动****token****失败**** Code=1003 ****“(****null****)”**** UserInfo={desc=****错误的请求签名, resultCode=103101}**<br />**【获取token失败、错误的请求签名、103101】**<br />工程中的Info.plist中添加bundleId对应的key-value。搜索Xcode项目工程中的.strings国际化文件，如果app存在本地国际化文件**，**请在每个本地国际化文件中添加CFBundleIdentifier，各个语言版本文件中都需要添加。

![image.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1560861181669-f69d6081-2d59-4f63-aa47-f19be03f1d8a.png#align=left&display=inline&height=193&name=image.png&originHeight=273&originWidth=1055&size=217095&status=done&width=746#align=left&display=inline&height=193&originHeight=273&originWidth=1055&status=done&width=746)

**3.联通预取号崩溃【预取号+联通+崩溃、NSDictionary + setObject、空指针】**<br />**联通SDK内部会读取校验info.plist文件中Bundle identifier、Bundle name、Bundle versions string, short、Bundle version字段，如未配置相关字段Value会导致以下崩溃**<br />**![image.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1560864028480-622a89e9-ef86-4b51-a85a-ce95fb0ed636.png#align=left&display=inline&height=328&name=image.png&originHeight=656&originWidth=1320&size=140016&status=done&width=660#align=left&display=inline&height=328&originHeight=656&originWidth=1320&status=done&width=660)**<br />**<br />**![image.png](https://cdn.nlark.com/yuque/0/2019/png/282058/1560864129981-37945b3f-f570-4806-8e1e-0b3836f674f8.png#align=left&display=inline&height=479&name=image.png&originHeight=582&originWidth=808&size=645871&status=done&width=665#align=left&display=inline&height=479&originHeight=582&originWidth=808&status=done&width=665)**





