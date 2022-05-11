#### FragmentExt
* intent()
```
startActivity(intent<MainActivity>())
```

* intent(body: Intent.() -> Unit)
```
val intent = intent<MainActivity> {
    putExtra("json", "devices.json")
}
startActivity(intent)
```

* launch(finish: Boolean = false) 
```
launch<MainActivity>(true)
```

* launch(body: Intent.() -> Unit,finish: Boolean = false))
```
launch<MainActivity>({
    putExtra("json", "devices.json")    
}, true)
```

#### DensityExt
* dp, sp
```
12.dp
14f.sp
```

* pxToDp, pxToSp
```
12.pxToDp
12f.pxToSp
```

* displayMetrics, disPlayWidth, disPlayHeight
```
val displayMetrics: DisplayMetrics = this@ContextExtActivity.displayMetrics
val displayWidth: Int = this@ContextExtActivity.disPlayWidth
val disPlayHeight: Int = this@ContextExtActivity.disPlayHeight
```
