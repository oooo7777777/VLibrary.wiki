```
class ***: VBActivity<***Binding, VBBlankViewModel>() {
    
    /**
     * 重写此方法
     * 设置显示Toolbar
     * @param title 标题(默认是空字符串 空字符则表示不显示Toolbar)
     * @param title 标题颜色
     */
    override fun toolBarTitle(title: String, titleColor: Int) {
        super.toolBarTitle(title, titleColor)
    }

    /**
     * 重写此方法
     * 设置Toolbar左边按钮事件
     * @param resId 按钮图片资源(默认箭头)
     * @param listener 按钮事件(默认onBackPressed)
     */
    override fun toolBarLift(resId: Int, listener: View.OnClickListener) {
        super.toolBarLift(resId, listener)
    }

    /**
     * 重写此方法
     * 设置Toolbar右边按钮图片事件
     * @param resId 按钮资源
     * @param listener 按钮事件
     */
    override fun toolBarRight(resId: Int, listener: View.OnClickListener?) {
        super.toolBarRight(resId, listener)
    }

    /**
     * 重写此方法
     * 设置Toolbar右边按钮文字事件
     * @param text 按钮资源
     * @param listener 按钮事件
     */
    override fun toolBarRight(text: String, textColor: Int, listener: View.OnClickListener?) {
        super.toolBarRight(text, textColor, listener)
    }

    /**
     * 重写此方法
     * 设置状态栏颜色
     * @param color 颜色资源
     */
    override fun statusBarColor(color: Int) {
        super.statusBarColor(color)
    }

    /**
     * 重写此方法
     * 设置是否隐藏状态栏(布局需要顶入状态栏的时候使用)
     */
    override fun useStatusBar(): Boolean {
        return super.useStatusBar()
    }

    /**
     * 重写此方法
     * 设置是否显示Toolbar
     */
    override fun useTitleBar(): Int {
        return super.useTitleBar()
    }
}
```