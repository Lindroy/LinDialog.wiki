`BottomDialog`基于Android原生的`BaseBottomDialog`，支持链式调用。
### 基本用法
```kotlin
        BottomDialog.build(supportFragmentManager)
                .setContentView(R.layout.dialog_choose_gender)
                .setViewHandler { holder, dialog ->
                    holder.setOnClickListener(R.id.tvMale, View.OnClickListener {
                        shortToast("男")
                        dialog.dismiss()
                    })
                    holder.setOnClickListener(R.id.tvFemale, View.OnClickListener {
                        shortToast("女")
                        dialog.dismiss()
                    })
                }
                .setDismissListener {
                    Log.d(TAG, "BottomDialog关闭")
                }
                .show()
```
### 方法列表
`BottomDialog`继承于`BaseBottomDialog`，方法列表详见[BaseBottomDialog](https://github.com/Lindroy/LinDialog/wiki/5%E3%80%81%E8%87%AA%E5%B0%81%E8%A3%85BottomSheetDialog%EF%BC%88BaseBottomDialog%EF%BC%89 "BaseBottomDialog")