```
class ***: VBFragment<***Binding, VBBlankViewModel>() {

    /**
     * 重写此方法
     *懒加载 对用户第一次可见
     */
    override fun onFragmentFirstVisible() {
        super.onFragmentFirstVisible()
    }

    /**
     * 重写此方法
     *懒加载 对用户不可见
     */
    override fun onFragmentPause() {
        super.onFragmentPause()
    }
    
    /**
     * 重写此方法
     *懒加载 对用户可见
     */
    override fun onFragmentResume() {
        super.onFragmentResume()
    }
}
```