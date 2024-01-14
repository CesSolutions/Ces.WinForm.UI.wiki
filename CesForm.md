<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">"CesForm" inherited from "Windows.Form" and some features added to it.</p>
<p>فرم سفارشی با ویژگی های کلاس Form و ویژگی های سفارشی که در ادامه توضیح داده شده است.</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c3fd8eda-1acd-404e-8300-237e054ee5d2">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesShowResizeIcon : </b>اگر مقدار این ویژگی برابر true باشد یک مثلث کوچک در قسمت پایین-راست فرم نمایش داده خواهد شد و کاربر می تواند برای تغییر اندازه فرم استفاده کند.</li>
<li><b>CesOptionButton: </b>این ویژگی تمامی خواص یک دکمه را در اختیار میگذارد تا بتواند پیکربندی لازم را انجام داد</li>
<li><b>CesOptionButtonVisible: </b>امکان نمایش/ عدم نمایش دکمه Optionsدر گوشه سمت چپ و بالای فرم.</li>
<li><b>CesTitleVisible: </b>امکان نمایش/عدم نمایش عنوان فرم.</li>
<li><b>CesTitleFont: </b>تعیین فونت برای عنوان فرم</li>
<li><b>CesTitleColor: </b>رنگ متن عنوان فرم.</li>
<li><b>CesTitle: </b>متن عنوان فرم.</li>
<li><b>CesControlBoxVisible: </b>نمایش / عدم نمایش دکمه های کنترلی فرم.</li>
<li><b>CesExitButtonVisible: </b>نمایش / عدم نمایش دکمه خروج فرم.</li>
<li><b>CesMaximizeButtonVisible: </b>نمایش / عدم نمایش دکمه Maximize.</li>
<li><b>CesMinimizeButtonVisible: </b>نمایش / عدم نمایش دکمه Minimize.</li>
<li><b>CesBorderVisible: </b>نمایش / عدم نمایش حاشیه فرم.</li>
<li><b>CesBorderColor: </b>تعیین رنگ حاشیه فرم.</li>
<li><b>CesBorderThickness: </b>تعیین ضخامت برای حاشیه فرم.</li>
<li><b>CesFormType: </b>تعیین نوع فرم که باید یکی از نوع های شمارشی CesFormTypeEnum باشد.</li>
</ul>

<ul>
<li><b>CesOptionButton: </b>این ویژگی تمامی خواص یک دکمه را در اختیار میگذارد تا بتواند پیکربندی لازم را انجام داد</li>
<li><b>CesOptionButtonVisible: </b>امکان نمایش/ عدم نمایش دکمه Optionsدر گوشه سمت چپ و بالای فرم.</li>
<li><b>CesTitleVisible: </b>امکان نمایش/عدم نمایش عنوان فرم.</li>
<li><b>CesTitleFont: </b>تعیین فونت برای عنوان فرم</li>
<li><b>CesTitleColor: </b>رنگ متن عنوان فرم.</li>
<li><b>CesTitle: </b>متن عنوان فرم.</li>
<li><b>CesControlBoxVisible: </b>نمایش / عدم نمایش دکمه های کنترلی فرم.</li>
<li><b>CesExitButtonVisible: </b>نمایش / عدم نمایش دکمه خروج فرم.</li>
<li><b>CesMaximizeButtonVisible: </b>نمایش / عدم نمایش دکمه Maximize.</li>
<li><b>CesMinimizeButtonVisible: </b>نمایش / عدم نمایش دکمه Minimize.</li>
<li><b>CesBorderVisible: </b>نمایش / عدم نمایش حاشیه فرم.</li>
<li><b>CesBorderColor: </b>تعیین رنگ حاشیه فرم.</li>
<li><b>CesBorderThickness: </b>تعیین ضخامت برای حاشیه فرم.</li>
<li><b>CesFormType: </b>تعیین نوع فرم که باید یکی از نوع های شمارشی CesFormTypeEnum باشد.</li>
</ul>
</div>

<h1>CesFormTypeEnum</h1>

```csharp
public enum CesFormTypeEnum
{
    Normal,
    Dialog,
    None,
}
```

<div dir="rtl">
<h1>Events / رویدادها</h1>

<ul dir="ltr">
<li><b>OptionClick : </b>By using of this event, user can define codes for "OptionButton" and run his own functions.</li>
</ul>

<ul>
<li><b>OptionClick : </b>با استفاده از این رویداد کاربر می تواند برای رخداد کلیک مربوط به دکمه Option کدهای مورد نظر خود را بنویسد.</li>
</ul>

</div>

```csharp
private void Form1_OptionClick(object sender, EventArgs e)
{
    MessageBox.Show("کلیک شد");
}
```