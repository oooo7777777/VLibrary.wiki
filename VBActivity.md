```
class ***: VBActivity<***Binding, VBBlankViewModel>() {
    
       /**
     * 设置状态栏颜色
     * @param color 颜色
     */
    protected open fun statusBarColor(
        color: Int = VBConfig.options.statusBarColor
    ) {

    }

    /**
     * 显示Toolbar
     * @param title 文字 [title]不为空才会显示TitleBar
     * @param titleColor 文字颜色
     * @param isShowBottomLine 是否显示Toolbar下面的分割线
     * @param listener 点击事件
     */
    protected open fun toolBarTitle(
        title: String = "",
        titleColor: Int = Color.BLACK,
        isShowBottomLine: Boolean = true,
        listener: View.OnClickListener? = null
    ) {
       
    }


    /**
     * 是否沉浸式状态栏
     */
    protected open fun useTranslucent(): Boolean = false


    /**
     * ViewModel是否绑定Application生命周期
     */
    protected open fun useViewModelApplication(): Boolean = false


}
```