#### 使用LiveData 代替EventBus
```
//发送数据
LiveDataBus.with<String>(ConstData.CONTENT).postData("模拟eventBus")

//监听数据
LiveDataBus.with<String>(ConstData.CONTENT).observe(this, Observer {
            
        })
```

#### 全部数据监听
```
//发送数据
 getApplicationViewModel(
                    mContext.application,
                    AppViewModel::class.java
                ).userBane.postValue(bean)

//监听数据
 getApplicationViewModel(mContext.application, AppViewModel::class.java).userBane.observe(
            this,
            androidx.lifecycle.Observer {
                mDataBinding.userBean = it
            })
```