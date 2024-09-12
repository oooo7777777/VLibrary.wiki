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
####注意事项
- 请求只能在 ViewModel, AppCompatActivity, Fragment 中使用
- 请求可以传入loadingDialog与loadingDialogMsg参数，但这两参数只有在继承的VBViewModel才会起效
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