<div dir="rtl">

<h1>Description / توضیح</h1>
<p>
این کنترل به عنوان کنترل پایه برای ایجاد سایر کنترل هایی که قرار است دارای Border و Title باشند استفاده می شود و کنترل های جدید باید بجای ارث بری از UserControl از CesControlBase ارث بری کنند. CesControlBase دارای چند متد و تعدادی Property می باشد که در تمام کنترل هایی که از آن ارث بری می کنند وجود خواهد داشت.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c4f5ac05-937b-4a49-aecf-9bf090f7d1b1">
</div>

<h1>ویژگی های گروه "Ces Focus Options"</h1>
<ul>
<li><b>CesHasFocus : </b>اگر مقدار این ویژگی برابر true باشد، کنترل در زمان دریافت فوکوس رنگ پس زمینه را به آنچه که برای این ویژگی تعیین شده تغییر خواهد داد.</li>
<li><b>CesFocusColor : </b>رنگ پس زمینه کنترل در زمان دریافت فوکوس.</li>
</ul>
<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/390c408c-2971-449d-bf46-f533095296ad">
</div>

<h1>ویژگی های گروه "Ces Border Options"</h1>
<ul>
<li><b>ChildContainer : </b>زمانی که یک کنترل از CesControlBase ارث بری می کند تنها یک کنترل می تواند به آن اضافه کند و در صورتی که نیاز باشد کنترل جدید از چندین کنترل تشکیل شود، باید تمامی کنترل های در داخل یک Panel قرار داده شوند و در متد سازنده کنترل جدید باید مقدار این ویژگی برابر Panel و یا تنها کنترل موجود در UserControl باشد.</li>
<li><b>CesPadding : مقدار حاشیه داخلی اجزای کنترل.</b></li>
<li><b>CesHasNotification : اگر مقدار این ویژگی برابر true باشد، کنترل رنگ حاشیه و عنان را مطابق رنگ تعیین شده برای این منظور تغییر خواهد داد تا زمانی که مقدار این ویژگی برابر false شود.</b></li>
<li><b>CesNotificationColor : رنگ اعلان برای کنترلی که مقدار ویژگی HasNotification آن برابر true باشد.</b></li>
<li align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/f3736ab2-762a-4d38-a12b-2d1c0e39eff6">
</li>
<li><b>CesAutoHeight : اگر مقدار این ویژگی برابر true باشد، کنترل ارتفاع خود را بصورت خودکار تنظیم خواهد کرد.</b></li>
<li><b>CesBackColor : رنگ پس زمینه.</b></li>
<li><b>CesBorderColor : رنگ حاشیه.</b></li>
<li><b>CesBorderThickness : ضخامت حاشیه.</b></li>
<li><b>CesBorderRadius : شعاع گوشه های حاشیه.</b></li>
</ul>

<h1>ویژگی های گروه "Ces Title Options"</h1>
<ul>
<li><b>CesShowIcon : این امکان وجود دارد که بجای نمایش متن عنوان از آیکن استفاده کرد.</b></li>
<li><b>CesIcon : انتخاب یک آیکن برای نمایش بجای متن عنوان.</b></li>
<li align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/502a840f-5d49-4735-864d-bcd8219378e8">
</li>
<li><b>CesShowTitle : امکان آن را فراهم خواهد کرد که آای کنترل دارای عنوان باشد یا خیر. برای نمایش عنوان از نوع متن و یا آیکن، مقدار این ویژگی باید true باشد.</b></li>
<li><b>CesTitleBackground : رنگ پس زمینه ناحیه عنوان.</b></li>
<li><b>CesTitleFont : فونت عنوان.</b></li>
<li><b>CesTitleTextColor : رنگ متن عنوان.</b></li>
<li><b>CesTitleText : متن عنوان.</b></li>
<li><b>CesTitlePosition : موقعیت عنوان که می تواند یکی از مقادیر CesTitlePositionEnum باشد.</b></li>
<li align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/6f8e8b3a-b829-4f00-b776-fde9c6104f41">
</li>
<li><b>CesTitleTextAlignment : ترازبندی متن که می تواند یکی از مقادیر CesTitleContentAlignmentEnum باشد.</b></li>
<li align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/21fb2e11-7d79-4724-9974-a059acf5fad9">
</li>
<li><b>CesTitleAutoWidth : اگر مقدار این ویژگی برابر true باشد، عرض ناحیه عنوان بصورت خودکار تنظیم خواهد شد در غیر اینصورت عرض ناحیه عنوان مطابق با مقدار تنظیم شده نمایش داده خواهد شد.</b></li>
<li><b>CesTitleWidth : تعیین عرض ناحیه عنوان.</b></li>
<li><b>CesTitleAutoHeight : تعیین ارتفاع ناحیه عنوان بصورت خودکار.</b></li>
<li><b>CesTitleHeight : تعیین ارتفاع ناحیه عنوان.</b></li>
</ul>


<h1>Methods / متدها</h1>
چنانچه با تغییر مقادیر propertyها تغییرات اعمال نشد و یا چیدمان اجزای داخلی کنترل منظم نشدند می توانید از دو متد زیر اقدام به بروزرسانی کنترل نمایید.
<ul>
<li><b>public void ApplyPropertyValue()</b></li>
<li><b>public void ArrangeControls()</b></li>
<li><b>public void GenerateBorder(Control control)</b></li>
</ul>

</div>

<h1>CesTitlePositionEnum</h1>

```csharp
    public enum CesTitlePositionEnum
    {
        Top,
        Right,
        Bottom,
        Left,
    }
```

<h1>CesTitleContentAlignmentEnum</h1>

```csharp
    public enum CesTitleContentAlignmentEnum
    {
        Left,
        Center,
        Right,
    }
```
<div dir="rtl">
<h1>Using CesControlBase / استفاده از CesControlBase</h1>
چنانچه بخواهید UserControl سفارشی خود رار برپایه CesControlBase ایجاد کنید کافیست که کنترل جدید از CEsControlsBase ارث بری کند و متد سازنده نیز متغیر ChildContainer را مقدار دهی کنید.
</div>

```csharp
public CesDatePicker()
{
    InitializeComponent();
    ChildContainer = this.pnlChildControl;
} 
```
<div dir="rtl">
<p>
حتما مقدار دهی ChildContainer باید بعد از متد InitializeComponent باشد. تا به اینجای کار شما کنترل سفارشی خود را برپایه CesControlBase ایجاد کرده اید. در کنترل جدید می تواند Peopertyهای خود را اضافه کنید و ویژگی های جددی به کنترل خود اضافه کنید. همچنین در صورت نیاز به بروزرسانی اجزای CesBaseControl می توانید متد Paint در کنترل جدید را کد نویسی کنید و در انتهای متد GenerateBorder را فراخوانی کنید.
</p>
<p>
همانطور که قبلا توضیح داده شد، می توانید از CesBaseControl جهت ایجاد کنترل سفارشی که میل هستید دارای Border و Title باشد استفاده کنید. تنهای به این نکته توجه کنید که یا باید یک Control تکی در UserControl خود قرار دهید و یا اگر به چندین کنترل نیاز دارید باید تمامی آنها را در یک Panel بگذارید و در متد سازنده کنترل جدید این Panel را به عنوان ChildContainer معرفی کنید.
</p>
</div>