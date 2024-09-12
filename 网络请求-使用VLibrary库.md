- **1. 继承VBApplication**

```
class DemoApplication : VBApplication() {


override fun initData() {
        //网络请求配置
        val netOptions = VBNetOptions.Builder()
            .setBaseUrl("https://www.wanandroid.com/")//base url
            .setInterceptor(NetworkHeadInterceptor())//如果有需要可添加请求头
            .setExceptionHandling(NetworkExceptionHandling())// 网络返回的异常处理,根据自己的业务自行做调整
            .build()
        VBNetworkConfig.init(netOptions)
    }
}
```

- **2. 开启请求，**
- 请求只能在 ViewModel, AppCompatActivity, Fragment 中使用
- 请求可以传入loadingDialog与loadingDialogMsg参数，但这两参数只有在继承的VBViewModel才会起效,如在其他地方也想使用dialog请通过state(请求步骤(0开始请求 1请求结束))返回自行处理
- 请求返回值支持泛型。
- 请求可支持根据后台的code判断是否成功与否。但是需要先写基类继承VBResponse并且重写isSuccess方法。
- 具体使用方式请查看demo
```
vbRequest<String>(
            {
                vbNetApi.get("banner/json")
            },
            success = {
                data1.postValue(it)
            },
            error = {
                data1.postValue("getData1请求失败:")
            },
            loadingDialog = true,
            loadingDialogMsg = "正在加载",
            showErrorToast = true
        )
```

- **3.如果你请求服务器返回的数据有基类（没有可忽略这一步）**

```
{
    "data": ...,
    "errorCode": 0,
    "errorMsg": ""
}
```
该示例格式是 [玩Android Api](https://www.wanandroid.com/blog/show/2)返回的数据格式，如果errorCode等于0 请求成功，否则请求失败
作为开发者的角度来说，我们不想每次都判断errorCode==0请求是否成功或失败
这时我们可以在服务器返回数据基类中继承BaseResponse，实现相关方法：

```
data class NetworkApiResponse<T>(val errorCode: Int, val errorMsg: String, val data: T?) :
    VBResponse<T>() {

    // 这里是示例，wanandroid 网站返回的 错误码为 0 就代表请求成功，请你根据自己的业务需求来编写
    override fun isSuccess() = errorCode == 0

    override fun getResponseCode() = errorCode

    override fun getResponseData() = data

    override fun getResponseMsg() = errorMsg

}
```

- **3. 发起请求**  

```

var data = MutableLiveData<NetworkApiResponse<ArrayList<BannerBean.Data>>>()


vbRequest({
            vbNetApi.get("banner/json")
        }, data3)
