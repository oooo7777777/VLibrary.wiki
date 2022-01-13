```
class ***: VBActivity<***Binding, VBBlankViewModel>() {
    
       /**
     * 设置状态栏颜色
     * @param color 颜色
     */
    protected open fun statusBarColor(
        color: Int = VBApplication.getStatusBarColor()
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
     * 设置Toolbar左边 (图片,文字只能显示一个,图片优先)
     * @param resId 图片资源
     * @param text 文字
     * @param textColor 文字颜色
     * @param listener 点击事件
     */
    protected open fun toolBarLift(
        resId: Int = R.mipmap.vb_ic_back_black,
        text: String = "",
        textColor: Int = Color.BLACK,
        listener: View.OnClickListener = View.OnClickListener { mContext.onBackPressed() }
    ) {

      

    }


    /**
     * 设置Toolbar右边 (图片,文字只能显示一个,图片优先)
     * @param resId 图片资源
     * @param text 文字
     * @param textColor 文字颜色
     * @param listener 点击事件
     */
    protected open fun toolBarRight(
        resId: Int = 0,
        text: String = "",
        textColor: Int = Color.BLACK,
        listener: View.OnClickListener? = null
    ) {
        
    }


    /**
     * 显示Toolbar
     */
    protected open fun showTitleBar(show: Boolean = useTitleBar()) {
      
    }


    /**
     * 设置是屏幕方向
     */
    protected open fun useOrientation(): Int = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT


    /**
     * 设置是否显示Toolbar
     */
    protected open fun useTitleBar(): Boolean = true

    /**
     * 是否显示状态栏
     */
    protected open fun useStatusBar(): Boolean = true

    /**
     * RecyclerView加载失败时是否显示失败界面(需要配合SmartRefreshLayout下面包含RecyclerView才会起作用)
     */
    protected open fun useRecyclerViewErrorShow(): Boolean = true

}
```