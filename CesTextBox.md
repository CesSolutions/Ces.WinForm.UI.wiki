<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">This control is used to get string data from user and accept different type of data. By using of this control you can benefit from "CesTitleOption" and "CesBorderOption" feature and don't need any other extra control.</p>
<p>کنترل دریافت مقادیر متنی از کاربر با فرمت های مختلف. همچنین جهت استفاده از این کنترل می توانید از ویژگی نمایش عنوان متنی و آیکن نیز استفاده کنید و نیاز به استفاده از کنترل های اضافه دیگر نمی باشد.</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/2a407479-7532-4ec3-aee2-db014b9b5403">
</div>

<h1>Properties / ویژگی های</h1>
<ul dir="ltr">
<li><b>CesBorderOptions : </b>To see detail of this section visit <a href="https://github.com/CesSolutions/Ces.WinForm.UI/wiki/CesControlBase">CesControlBase</a></li>
<li><b>CesTitleOptions : </b>To see detail of this section visit <a href="https://github.com/CesSolutions/Ces.WinForm.UI/wiki/CesControlBase">CesControlBase</a></li>
<li><b>CesInputType : </b>Value must be selected from "CesInputTypeEnum".</li>
<li><b>CesText : </b>Get/Set string value of control.</li>
<li><b>CesShowCopyButton : </b>Show/Hide "Copy" button to put text from clipboard.</li>
<li><b>CesShowPasteButton : </b>Show/Hide "Paste" button to get text from clipboard.</li>
<li><b>CesShowClearButton : </b>Show/Hide "Clear" button to clear input text.</li>
<li><b>CesTextAlignment : </b>Set input text alignment. The value must be a member of HorizontalAlignment.</li>
<li><b>CesMultiLine : </b>Enable user to enter multi line text</li>
<li><b>CesScrollBar : </b>Set scrollbar for multiline textbox</li>
<li><b>CesRightToLeft : </b>Set RTL for RTL language</li>
<li><b>CesCharacterCasing : </b>Set casing for input text: Upper, Lower, normal</li>
<li><b>CesPlaceHolderText : </b>Define a text to indicate user which type of data must be enter</li>
<li><b>CesPasswordChar : </b>Choose which character must be shown when user type password</li>
</ul>

<ul>
<li><b>CesBorderOptions : </b>جهت بررسی ویژگی های این بخش به To see detail of this section visit <a href="https://github.com/CesSolutions/Ces.WinForm.UI/wiki/CesControlBase">CesControlBase</a> رجوع کنید</li>
<li><b>CesTitleOptions : </b>جهت بررسی ویژگی های این بخش به To see detail of this section visit <a href="https://github.com/CesSolutions/Ces.WinForm.UI/wiki/CesControlBase">CesControlBase</a> رجوع کنید</li>
<li><b>CesInputType : </b>نوع مقدار ورودی توسط کاربر که می تواند یکی از مقادیر شمارشی CesInputTypeEnum باشد</li>
<li><b>CesText : </b>این متغیر مقدار متن درج شده در کنترل را نگهداری و در صورت درخواست بر می گرداند.</li>
<li><b>CesShowCopyButton : </b>نمایش / عدم نمایش دکمه Copy جهت ارسال متن داخل کنترل به حافظه.</li>
<li><b>CesShowPasteButton : </b>نمایش / عدم نمایش دکمه Paste جهت دریافت متن ازحافظه و قرار دادن آن در کنترل.</li>
<li><b>CesShowClearButton : </b>نمایش / عدم نمایش دکمه Clear جهت پاک کردن متن داخل کنترل.</li>
<li><b>CesTextAlignment : </b>تنظیم تراز افقی متن ورودی. مقدار این ویژگی باید یکی از اعضای HorizontalAlignment باشد.</li>
<li><b>CesMultiLine : </b>امکان ورود متن بصورت چند خطی</li>
<li><b>CesScrollBar : </b>تعیین وضعیت میله پیمایش در کادر متنی زمانی که ویژپی چند خطی فعال باشه</li>
<li><b>CesRightToLeft : </b>تنظیم متن برای متون راست به چپ</li>
<li><b>CesCharacterCasing : </b>تعیین کوچک/بزرگ و یا عادی بودن متن را مشخص می‌کند</li>
<li><b>CesPlaceHolderText : </b>متن اعلان به کاربر جهت اطلاع از اینکه ورودی باید چه چیزی باشد</li>
<li><b>CesPasswordChar : تعیین کاراکتر برای نمایش ورودی‌های رمز عبور</b></li>
</ul>

</div>

<h1 dir="rtl">Methods / متدها</h1>

<ul>
<li><b>Clear : </b>By calling this method you can clear "CesText" property value.</li>
<li><b>GetValue : </b>Return value as "double" for number input type but "CesText" property return digits with separator.</li>
</ul>

<ul dir="rtl">
<li><b>Clear : </b>اجرای این متد مقدار CesText در کنترل را حذف خواهد کرد.</li>
<li><b>GetValue : </b>مقدار را بصورت یک عدد double بر میگرداند درحالی که ویژگی CesText عدد را به همراه جداکننده بر میگرداند</li>
</ul>


```csharp
public enum CesInputTypeEnum
{
    Any,
    Number,
    Password,
    EmailAddress,
}
```