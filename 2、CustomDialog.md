`CustomDialog`可以自定义布局，并通过`setViewHandler`管理对话框上的控件
### 基本用法
比如下面这个仿iOS风格的对话框：
```kotlin
        CustomDialog.build(supportFragmentManager)
                .setContentView(R.layout.dialog_ios)
                .setWidthScale(0.8F)
                .setAnimStyle(R.style.ScaleAnimationStyle)
                .setViewHandler { holder, dialog ->
                    holder.setText(R.id.tvTitle, "提示")
                    holder.setText(R.id.tvMessage, "这是一个仿ios风格的对话框")
                    holder.setOnClickListener(R.id.tvCancel, View.OnClickListener {
                        shortToast(R.string.cancel)
                        dialog.dismiss()
                    })
                    holder.setOnClickListener(R.id.tvConfirm, View.OnClickListener {
                        shortToast(R.string.confirm)
                        dialog.dismiss()
                    })
                }
                .show()
```
### 方法列表
`CustomDialog`继承于`BaseDialog`，方法可以参考[BaseDialog](https://github.com/Lindroy/LinDialog/wiki/3%E3%80%81%E8%87%AA%E5%B0%81%E8%A3%85Dialog%EF%BC%88BaseDialog%EF%BC%89 "BaseDialog")。