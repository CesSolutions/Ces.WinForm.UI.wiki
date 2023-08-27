<div dir="rtl">

<h1>توضیح</h1>
<p>
در کللاس CesMessageBox می توانید به سادگی یک کادر پیغام نمایش بدهید و آیکن مورد نظر به همراه دکمه های قابل نمایش را برای آن تنظیم کنید. همچنین کاربر می تواند با کلیک روی دکمه Copy متن پیغام را در حافظه کپی نماید.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/52388704-2a20-4557-ac43-1e79b978f166">
</div>

<h1>نمایش پیغام</h1>
جهت نمایش کادر پیغام می توان براحتی دستور زیر را اجرا کرد:
</div>

```csharp
Ces.WinForm.UI.CesMessageBox.CesMessage.Show("Hello World...");
```
<div dir="rtl">
متد Show دارای دو پارامتر است که اولی متن پیغام و دومین پارامتر که اختیاری است، از نوع CesMessageBoxOptions می باشد که پارامترهای آن بدین صورت است:
<ul>
<li><b>Title : </b>تعیین عنوان برای کادر پیغام.</li>
<li><b>Icon : </b>تعیین نوع آیکن برای کادر پیغام که می تواند یکی از مقادیر CesMessageBoxIconEnum باشد.</li>
<li><b>Buttons : </b>تعیین دکمه های کادر پیغام که می تواند یکی از مقادیر CesMessageBoxButtonsEnum باشد.</li>
<li><b>TopMost : </b>اگر مقدار این ویژگی برابر true باشد کادر پیغام روی تمام پنجره ها قرار خواهد گرفت.</li>
<li><b>Size : </b>تعیین اندازه کارد پیغام که می تواند یکی از مقادیر CesMessageBoxSizeEnum باشد.</li>
</ul>
</div>

<div dir="rtl">
<h1>لیست شمارشی CesMessageBoxIconEnum</h1>
</div>

```csharp
    public enum CesMessageBoxIconEnum
    {
        None,
        MessageAsterisk,
        MessageExclamation,
        MessageHandStop,
        MessageInformation,
        MessageQuestion,
        MessageStop,
        MessageSuccess,
        MessageWarning,
        MessageError,
    }
```

<div dir="rtl">
<h1>لیست شمارشی CesMessageBoxSizeEnum</h1>
</div>

```csharp
    public enum CesMessageBoxSizeEnum
    {
        Small, //430 * 160
        Medium, //640 * 230
        Large, //890 * 480
    }
```

<div dir="rtl">
<h1>لیست شمارشی CesMessageBoxButtonsEnum</h1>
</div>

```csharp
    public enum CesMessageBoxButtonsEnum
    {
        Ok,
        OkCancel,
        RetryCancel,
        YesNo,
        YesNoCancel,
        AbortRetryIgnore,
    }
```

<div dir="rtl">
<h1>کلاس CesMessageBoxOptions</h1>
پارامتر دوم متد Show از نوع کلاس CesMessageBoxOptions می باشد که بصورت زیر پیاده شده است:
</div>

```csharp
    public class CesMessageBoxOptions
    {
        public Size _small { get; set; } = new Size(430, 160);
        public Size _medium { get; set; } = new Size(640, 230);
        public Size _large { get; set; } = new Size(890, 480);

        public CesMessageBoxOptions()
        {
            Title = "Message Box";
            Icon = CesMessageBoxIconEnum.MessageInformation;
            Buttons = CesMessageBoxButtonsEnum.Ok;
            TopMost = true;
            Size = CesMessageBoxSizeEnum.Small;
        }

        public string? Title { get; set; }
        public CesMessageBoxIconEnum Icon { get; set; }
        public CesMessageBoxButtonsEnum Buttons { get; set; }
        public bool TopMost { get; set; }
        public CesMessageBoxSizeEnum Size { get; set; }
    }
```

<div dir="rtl">
<h1>مثال</h1>
</div>

```csharp
var opt = new Ces.WinForm.UI.CesMessageBox.CesMessageBoxOptions
{
    Title = "Ces Win UI",
    Icon = Ces.WinForm.UI.CesMessageBox.CesMessageBoxIconEnum.MessageHandStop,
    Buttons = Ces.WinForm.UI.CesMessageBox.CesMessageBoxButtonsEnum.YesNo,
    TopMost = false,
    Size = Ces.WinForm.UI.CesMessageBox.CesMessageBoxSizeEnum.Medium
};

Ces.WinForm.UI.CesMessageBox.CesMessage.Show("Hello World...!", opt);
```

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/04b97a69-d48e-48c8-83da-41fe1b85f629">
<div>