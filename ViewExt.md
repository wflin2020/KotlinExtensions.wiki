* toVisible() <br>
  toGone() <br>
  toInvisible()
```
binding.btn.toVisible()
binding.btn1.toGone()
binding.btn2.toInvisible()
```

* showIf(condition: () -> Boolean) <br>
  hideIf(condition: () -> Boolean) 
```
binding.btn.hideIf { binding.btn.isVisible }
binding.btn1.showIf { binding.btn1.isGone }
```

* showKeyboard() <br>
  hideKeyboard(): Boolean 
```
binding.et.showKeyboard()
binding.et1.hideKeyboard()
```

* setWidth(width: Int) <br>
  setHeight(height: Int) <br>
  resize(width: Int, height: Int)
```
val w = binding.btn.width * 2
binding.btn.setWidth(width = w)

val h = binding.btn.height * 2
binding.btn.setHeight(height = h)

val w = binding.btn.width / 2
val h = binding.btn.height / 2
binding.btn.resize(w, h)
```

* setPaddingTop(top: Int) <br>
  setPaddingBottom(bottom: Int) <br>
  setPaddingStart(start: Int) <br>
  setPaddingEnd(end: Int)
```
binding.tv.setPaddingTop(20f.dp.toInt())
binding.tv.setPaddingBottom(20f.dp.toInt())
binding.tv.setPaddingStart(20f.dp.toInt())
binding.tv.setPaddingEnd(20f.dp.toInt())
```

* click(block: () -> Unit)
```
binding.btnSwitch.click({
    // do something here
}
```

* click(block: () -> Unit, delay: Long = 600)
```
binding.btnSwitch.click({
    // do something here
}, 800)
```

* postDelayByLifecycle( <br>
    &ensp; &ensp; block: () -> Unit, <br>
    &ensp; &ensp; delayMillis: Long, <br>
    &ensp; &ensp; dispatcher: CoroutineDispatcher = Dispatchers.Main <br>
): Job?
```
// need acitvity-1.2.0、fragment-1.3.0、appcompat-1.3.0 or latest
// see https://developer.android.com/jetpack/androidx/releases/lifecycle
// implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:version"
binding.tv.postDelayByLifecycle({
    // do something here
}, 1500)
```

* find(@IdRes id: Int)
```
val tv = binding.root.find<TextView>(R.id.tv)
```