```
class ***: VBDialogFragment<***Binding, VBBlankViewModel>() {

    /**
     * 重写此方法
     * 设置返回键不退出dialog
     */
    override fun useCancellation(): Boolean {
        return super.useCancellation()
    }

    /**
     * 重写此方法
     * 设置dialog弹出时界面是否变暗
     */
    override fun useDim(): Boolean {
        return super.useDim()
    }

    /**
     * 重写此方法
     * 设置dialog弹出方向 [VBDialogOrientation]
     * 支持   TOP, BOTTOM, LEFT, RIGHT, CENTRE
     * 添加相对于的弹出动画
     */
    override fun useDirection(): VBDialogOrientation {
        return super.useDirection()
    }

}
```