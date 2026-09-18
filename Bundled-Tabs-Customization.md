[Home](Home) › Bundled Tabs API › **Customization**

# Customization: the UI Strip Texture

By default, `registerGroup(tab)` uses MadnessCore's own texture (`madnesscore:textures/gui/bundled_tabs/interface.png`). If you want your own strip (30×120px for the background, plus the tab/scroll-button sprites — use `assets/madnesscore/textures/gui/bundled_tabs/interface.png` as your layout reference, since the same file is reused via fixed `uOffset`/`textureY` values in `BundledTabSelector`), pass it explicitly when registering the group, **before** adding any tabs:

```java
BundledTabGroup group = BundledTabsAPI.registerGroup(
        MyModCreativeTabs.MY_TAB,
        () -> ResourceLocation.fromNamespaceAndPath("mymod", "textures/gui/bundled_tabs/interface.png")
);
group.addTab(BundledTab.builder()... .build());
```

If you call `addTab(tab, bundledTab)` directly (without a prior `registerGroup` call using a custom texture), the group is created the first time with MadnessCore's default texture — call `registerGroup` with your own texture **before** any `addTab` if you want your own strip.

---

Next: [Limits & Not Covered](Bundled-Tabs-Limits-And-Not-Covered).
