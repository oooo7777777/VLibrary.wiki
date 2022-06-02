```
class ***(mContext:Context): VBDialog<***Binding>(mContext) {

 
   /**
     * 设置dialog弹出方向 [VBDialogOrientation]
     */
    open fun useDirection(): VBDialogOrientation = VBDialogOrientation.CENTRE

    /**
     * 是否变暗
     */
    open fun useDim(): Boolean {
        return true
    }

    /**
     * 是否开启弹出动画
     */
    open fun useAnimations(): Boolean {
        return true
    }

    /**
     * 自定义弹出动画
     */
    open fun useAnimationsRes(): Int {
        return 0
    }

    /**
     * 设置宽
     */
    open fun useWidth(): Int {
        return ViewGroup.LayoutParams.MATCH_PARENT
    }

    /**
     * 设置高
     */
    open fun useHeight(): Int {
        return ViewGroup.LayoutParams.WRAP_CONTENT
    }


}
```