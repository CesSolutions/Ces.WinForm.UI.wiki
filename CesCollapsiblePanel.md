<h1 dir="rtl">Description / توضیح</h1>
<p>This control is similar to "CesGroupBox" with additional feature to collapse or expand control body. If you click on body area, "Panel" will be accessible to be configured by you and you can set "AutoScroll" value to true to use this feature.</p>
<p dir="rtl">این کنترل همانند "CesGroupBox" می باشد اما با یک ویژگی اضافه جهت بستن و باز کردن بدنه کنترل. اگر در ناحیه بدنه کنترل کیک کنید ویژگی های "Panel" دراختیار قرار خواهد گرفت و میتوانید ویژگی "AutoScroll" را فعال کنید.</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/69e39046-da4e-4dd6-a8cd-2f98f657b243"/>
</div>

<h1 dir="rtl">Properties / ویژگی ها</h1>
<ul>
<li><b>CesState : </b>Get/Set state of control. Returned value is "CesCollapsiblePanelStateEnum".</li>
<li><b>CesTitle : </b>Set titel for control.</li>
<li><b>CesShowIcon : </b>Show/Hide icon left side of title.</li>
<li><b>CesIcon : </b>Select image to show as icon at the left of the title.</li>
<li><b>CesTitleBackColor : </b>Set back color of title.</li>
<li><b>CesTitleTextColor : </b>Set color for title text.</li>
<li><b>CesBackColor : </b>Set color for body of control.</li>
<li><b>CesTitleHeight : </b>Set height for title.</li>
</ul>

<ul dir="rtl">
<li><b>CesState : </b>این متغیر آخرین وضعیت کنترل را نشان می دهد و مقدار برگشتی آن CesCollapsiblePanelStateEnum است.</li>
<li><b>CesTitle : </b>تعیین متن عنوان.</li>
<li><b>CesShowIcon : </b>نمایش / عدم نمایش آیکن.</li>
<li><b>CesIcon : </b>انتخاب یک تصویر به عنوان آیکن در سمت چپ عنوان.</li>
<li><b>CesTitleBackColor : </b>تعیین رنگ پس زمینه برای عنوان.</li>
<li><b>CesTitleTextColor : </b>تعیین رنگ متن عنوان.</li>
<li><b>CesBackColor : </b>تعیین رنگ پس زمینه برای بدنه کنترل.</li>
<li><b>CesTitleHeight : </b>تنظیم ارتفاع عنوان.</li>
</ul>

<h1>CesCollapsiblePanelStateEnum</h1>

```csharp
public enum CesCollapsiblePanelStateEnum
{
    Collapsed,
    Expanded,
}
```

<h1 dir="rtl">Events / رویدادها</h1>
<ul>
<li><b>CesCollapsiblePanelStateChanged : </b>Raises when user click on button at top-right of control.</li>
</ul>

<ul dir="rtl">
<li><b>CesCollapsiblePanelStateChanged : </b>این رویداد زمانی که کاربر روی دکمه سمت راست-بالا کلیک کند.</li>
</ul>