```
class ***(mContext:Context): VBDialogFragment<***Binding>(mContext) {

 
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