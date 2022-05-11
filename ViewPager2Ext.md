* init(activity: FragmentActivity, fragmentList: MutableList<Fragment>, isUserInputEnabled: Boolean = false)<br>
init(fragment: Fragment, fragmentList: MutableList<Fragment>, isUserInputEnabled: Boolean = false)
```
val fragList = arrayListOf(
    ViewExtFragment(), 
    StringExtFragment(), 
    TextViewExtFragment(),
    DensityExtFragment()
)
binding.vp2.init(this, fragList, true)
```

* onPageScrollStateChanged(block: (state: Int) -> Unit)
```
binding.vp2.onPageScrollStateChanged {
    // do something here
}
```

* onPageScrolled(block: (position: Int,positionOffset: Float,positionOffsetPixels: Int) -> Unit)
```
binding.vp2.onPageScrolled { position, positionOffset, positionOffsetPixels ->
    // do something here
}
```

* onPageSelected(block: (position: Int) -> Unit)
```
binding.vp2.onPageSelected {
    // do something here
}
```

* setPageChangeCallback(<br>
     &ensp; &ensp; onStateChanged: (state: Int) -> Unit = { _ -> },<br>
     &ensp;  &ensp; onScrolled: (pos: Int, posOffset: Float,<br> 
     &ensp;  &ensp; posOffsetPixels: Int) -> Unit = { _, _, _ -> },<br>
     &ensp;  &ensp; onSelected: (position: Int) -> Unit = { _ -> } <br>
) 
```
binding.vp2.setPageChangeCallback({
    // do something here
}, { pos, posOffset, posOffsetPixels ->
    // do something here
}, {
    // do something here
})
```

* back(animate: Boolean = true)
```
binding.vp2.back(false)
```

* next(animate: Boolean = true)
```
binding.vp2.next(true)
```