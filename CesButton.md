<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
"CesButton" has all "Button" features in .Net and just "FlatStyle" property with "Appearances" property is set for different color. For this purpose a new property named "CesColorTemplate" has been added to control.
</p>
<p>
ویژگی های کنترل Button را دارد و تنها FaltStyle پیکربندی شده است و برای سهولت کاربر تعدادی ColorTemplate برای تنظیم رنگ به آن اضافه شده است.
</p>

<div align="center">
<img src="https://github.com/user-attachments/assets/ddf8accb-e8a7-44ab-886d-4399a27e6a36">
</div>

<h1>Properties / ویژگی ها</h1>

<ul dir="ltr">
<li><b>CesColorTemplate : </b>Choose predefined color for control.</li>
<li><b>CesBorderThickness : </b>Set border thickness for control.</li>
<li><b>CesBorderVisible : </b>Set border visibility.</li>
</ul>

<ul>
<li><b>CesColorTemplate : </b>تعیین الگوی رنگ دکمه.</li>
<li><b>CesBorderThickness : </b>ضخامت حاشیه.</li>
<li><b>CesBorderVisible : </b>امکان نایش و یا عدم نمایش حاشیه.</li>
</ul>

</div>

<h1>ColorTemplateEnum</h1>

```csharp
public enum ColorTemplateEnum
{
    None,
    Control,
    Black,
    Dark,
    Gray,
    Silver,
    Light,
    Green,
    LightGreen,
    Blue,
    LightSky,
    Red,
    LightRed,
    Tomato,
    Orange,
    LightOrange,
    Yellow,
    Gold,
    Purple,
    Olive,
}
```