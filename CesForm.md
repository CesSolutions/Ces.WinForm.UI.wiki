<div dir="rtl">
<h1>توضیح</h1>
فرم سفارشی با ویژگی های کلاس Form و ویژگی های سفارشی که در ادامه توضیح داده شده است.

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c3fd8eda-1acd-404e-8300-237e054ee5d2">
</div>

<h1>ویژگی ها</h1>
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

<h1>لیست شمارشی CesFormTypeEnum</h1>
</div>

```csharp
    public enum CesFormTypeEnum
    {
        Normal,
        Dialog,
        None,
    }
```

<div dir="rtl">
<h1>رویداد OptionClick</h1>
با استفاده از این رویداد کاربر می تواند برای رخداد کلیک مربوط به دکمه Option کدهای مورد نظر خود را بنویسد.
</div>

```csharp
    private void Form1_OptionClick(object sender, EventArgs e)
    {
        MessageBox.Show("کلیک شد");
    }
```