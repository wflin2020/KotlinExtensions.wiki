* decodeBase64 <br>
  encodeBase64
```
val text = "https://github.com/wflin2020/KotlinExtensions"
binding.tv1.text = text.encodeBase64
binding.tv2.text = binding.tv1.text.toString().decodeBase64
```

* fileUri()
```
val uri = "${context?.applicationContext?.cacheDir}/indexInCache.html".fileUri()
binding.tv.text = uri.toString()
binding.webView.apply {
    settings.allowContentAccess = true;
    settings.allowFileAccess = true
    loadUrl(uri.toString())
}
```

* colorSpan(str: String, color: Int)
```
val text = "https://github.com/wflin2020/KotlinExtensions"
inding.tv.text = text?.colorSpan("StringExt.kt", R.color.purple_700)
```

* asColor
```
val text = "https://github.com/wflin2020/KotlinExtensions"
binding.tv.text = text.colorSpan("KotlinExtensions", R.color.purple_700)
binding.tv.text = text.colorSpan("KotlinExtensions", "#ffcc0000".asColor)
```

* toIntSafe(defaultValue: Int = 0) <br>
  toDoubleSafe(defaultValue: Double = 0.0) <br>
  toLongSafe(defaultValue: Long = 0L) <br>
  toFloatSafe(defaultValue: Float = 0f) <br>
  toShortSafe(defaultValue: Short = 0) <br>
  toByteSafe(defaultValue: Byte = 0)
```
"1021".toIntSafe(1024)
"test message".toLongSafe(1024)
```
