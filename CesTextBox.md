<div dir="rtl">
کنترل CesTextBox از CeaControlBase ارث بری کرده و اگر به کدهای آن نگاه کنید خواهید دید که کدنویسی زیادی در آن انجام نشده است و فقط دو رویداد از کنترل TextBox که به عنوان ChildContainer در داخل UserControl قرار داده شده است به شکل ساده ای کدنویسی شده است.

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/d72ce734-709d-42dc-aa4b-38428234c84f">
</div>

<h1>ویژگی های</h1>
<ul>
<li><b>CesBorderOptions : </b>جهت بررسی ویژگی های این بخش به CesControlsBase رجوع کنید</li>
<li><b>CesTitleOptions : </b>جهت بررسی ویژگی های این بخش به CesControlsBase رجوع کنید</li>
<li><b>CesInputType : </b>نوع مقدار ورودی توسط کاربر که می تواند یکی از مقادیر شمارشی CesInputTypeEnum باشد</li>
<li><b>CesText : </b>این متغیر مقدار متن درج شده در کنترل را نگهداری و در صورت درخواست بر می گرداند.</li>
</ul>
</div>

```csharp
    public enum CesInputTypeEnum
    {
        Any,
        Number,
        Password,
        EmailAddress,
    }
```