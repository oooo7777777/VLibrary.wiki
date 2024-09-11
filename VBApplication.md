```
class ***: VBApplication() {

    /**
     * 重写此方法 开启日志打印(日志TAG为 V_LOG)
     * 第二个参数为是否开启日志打印
     * 第三个参数为是否是否捕抓全局异常 
     * 具体的使用可以参考[Vlog](https://github.com/oooo7777777/Vlog)
     */
   override fun logConfig(): LogConfig {
        return LogConfig(this, true, true)
    }
}
```