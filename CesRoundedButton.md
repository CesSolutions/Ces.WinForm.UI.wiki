<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">This type of button can be shown in rectangular with rounded corner or completely circular.</p>
<p>
این کنترل می تواند بصورت چهار ضلعی و دایره نمایش داده شود.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/75c76fc1-c70a-4652-8780-f6999eb417c4">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesIconAlignment : </b>Set alignment for icon. Type of value is "ContentAlignment".</li>
<li><b>CesCircular : </b>If value set to true, button change to circular mode.</li>
<li><b>CesTextAlignment : </b>Set alignment for text. Type of value is "ContentAlignment".</li>
<li><b>CesShowIcon : </b>Show/Hide icon in button.</li>
<li><b>CesShowText : </b>Show/Hide text in button.</li>
<li><b>CesIcon : </b>Select an image as icon to show in button.</li>
<li><b>CesColorTemplate : </b>Value must be selected from "ColorTemplateEnum" to set predefined color for button.</li>
<li><b>CesFont : </b>Set font for button text.</li>
<li><b>CesText : </b>Set text for button.</li>
<li><b>CesForeColor : </b>Set fore color for text.</li>
<li><b>CesBackColor : </b>Set background color for button.</li>
<li><b>CesMouseOverColor : </b>Set background color for button when mouse locate on button.</li>
<li><b>CesMouseDownColor : </b>Set background color for button when mouse click on button.</li>
<li><b>CesBorderColor : </b>Set color for border.</li>
<li><b>CesBorderVisible : </b>Show/Hide border.</li>
<li><b>CesBorderThickness : </b>Define thickness for border line.</li>
<li><b>CesBorderRadius : </b>Set radius for corner.</li>
</ul>

<ul>
<li><b>CesIconAlignment : </b>تعیی نموقعیت آیکن.</li>
<li><b>CesCircular : </b>اگر مقدار این ویژگی برابر true باشد دکمه بصورت دایره نمایش داده خواهد شد.</li>
<li><b>CesTextAlignment : </b>تعیین موقعیت متن روی دکمه.</li>
<li><b>CesShowIcon : </b>امکان نمایش و یا عدم نمایش آیکن.</li>
<li><b>CesShowText : </b>امکان نمایش یا دم نمای شمتن روی دکمه زمانی که آیکن برای آن انتخاب شده باشد.</li>
<li><b>CesIcon : </b>انتخاب یک تصویر به عنوان آیکن.</li>
<li><b>CesColorTemplate : </b>الگوی رنگ پیش فرض. ماننده کنترل CesButton امکان آن وجود دارد که کاربر از رنگ های پیش فرض استفاده کند.</li>
<li><b>CesFont : </b>فونت متن دکمه.</li>
<li><b>CesText : </b>متن دکمه.</li>
<li><b>CesForeColor : </b>رنگ متن دکمه.</li>
<li><b>CesBackColor : </b>رنگ پس زمینه دکمه.</li>
<li><b>CesMouseOverColor : </b>رنگ دکمه زمانی که ماوس روی دکمه برود.</li>
<li><b>CesMouseDownColor : </b>رنگ دکمه زمانی که دکمه ماوس پایین است.</li>
<li><b>CesBorderColor : </b>رنگ حاشیه.</li>
<li><b>CesBorderVisible : </b>امکان نمایش یا عدم نمایش حاشیه.</li>
<li><b>CesBorderThickness : </b>ضخامت حاشیه.</li>
<li><b>CesBorderRadius : </b>شعاع گوشه های دکمه.</li>
</ul>

</div>

<h1>ColorTemplateEnum</h1>

```csharp
public enum ColorTemplateEnum
{
    None,
    Black,
    Dark,
    Gray,
    Silver,
    Light,
    Green,
    Blue,
    LightSky,
    Red,
    Tomato,
    Orange,
    Yellow,
    Gold,
    Purple,
    Olive,
}
```