<div dir="rtl">

<h1>توضیح</h1>
<p>
این کنترل به عنوان کنترل پایه برای ایجاد سایر کنترل هایی که قرار است دارای Border و Title باشند استفاده می شود و کنترل های جدید باید بجای ارث بری از UserControl از CesControlBase ارث بری کنند. CesControlBase دارای چند متد و تعدادی Property می باشد که در تمام کنترل هایی که از آن ارث بری می کنند وجود خواهد داشت.
</p>

<div align="center">
<img src="">
</div>

<h1>ویژگی های گروه "Ces Focus Options"</h1>
<ul>
<li><b>CesHasFocus : </b>اگر مقدار این ویژگی برابر true باشد، کنترل در زمان دریافت فوکوس رنگ پس زمینه را به آنچه که برای این ویژگی تعیین شده تغییر خواهد داد.</li>
<li><b>CesFocusColor : </b>رنگ پس زمینه کنترل در زمان دریافت فوکوس.</li>
</ul>

<h1>ویژگی های گروه "Ces Border Options"</h1>
<ul>
<li><b>ChildContainer : </b>زمانی که یک کنترل از CesControlBase ارث بری می کند تنها یک کنترل می تواند به آن اضافه کند و در صورتی که نیاز باشد کنترل جدید از چندین کنترل تشکیل شود، باید تمامی کنترل های در داخل یک Panel قرار داده شوند و در متد سازنده کنترل جدید باید مقدار این ویژگی برابر Panel و یا تنها کنترل موجود در UserControl باشد.</li>
<li><b>_initialControlHeight : مقدار اولیه ارتفاع کنترل را نگهداری می کند و در تنظیم خودکار ارتفاع از آن استفاده خواهد شد.</b></li>
<li><b>CesPadding : مقدار حاشیه داخلی اجزای کنترل.</b></li>
<li><b>CesHasNotification : اگر مقدار این ویژگی برابر true باشد، کنترل رنگ حاشیه و عنان را مطابق رنگ تعیین شده برای این منظور تغییر خواهد داد تا زمانی که مقدار این ویژگی برابر false شود.</b></li>
<li><b>CesNotificationColor : رنگ اعلان برای کنترلی که مقدار ویژگی HasNotification آن برابر true fhan.</b></li>
<li><b>CesAutoHeight : اگر مقدار این ویژگی برابر true باشد، کنترل ارتفاع خود را بصورت خودکار تنظیم خواهد کرد.</b></li>
<li><b>CesBackColor : رنگ پس زمینه.</b></li>
<li><b>CesBorderColor : رنگ حاشیه.</b></li>
<li><b>CesBorderThickness : ضخامت حاشیه.</b></li>
<li><b>CesBorderRadius : شعاع گوشه های حاشیه.</b></li>
</ul>

<h1>ویژگی های گروه "Ces Title Options"</h1>
<ul>
<li><b>_titleTextSize : اندازه متن عنوان. این ویژگی توسط کنترل مقدار دهی خواهد شد و در تنظیم اجزای کنترل از آن استفاده خواهد کرد.</b></li>
<li><b>CesShowIcon : این امکان وجود دارد که بجای نمایش متن عنوان از آیکن استفاده کرد.</b></li>
<li><b>CesIcon : انتخاب یک آیکن برای نمایش بجای متن عنوان.</b></li>
<li><b>CesShowTitle : امکان آن را فراهم خواهد کرد که آای کنترل دارای عنوان باشد یا خیر. برای نمایش عنوان از نوع متن و یا آیکن، مقدار این ویژگی باید true باشد.</b></li>
<li><b>CesTitleBackground : رنگ پس زمینه ناحیه عنوان.</b></li>
<li><b>CesTitleFont : فونت عنوان.</b></li>
<li><b>CesTitleTextColor : رنگ متن عنوان.</b></li>
<li><b>CesTitleText : متن عنوان.</b></li>
<li><b>CesTitlePosition : موقعیت عنوان که می تواند یکی از مقادیر CesTitlePositionEnum باشد.</b></li>
<li><b>CesTitleTextAlignment : ترازبندی متن که می تواند یکی از مقادیر CesTitleContentAlignmentEnum باشد.</b></li>
<li><b>CesTitleAutoWidth : اگر مقدار این ویژگی برابر true باشد، عرض ناحیه عنوان بصورت خودکار تنظیم خواهد شد در غیر اینصورت عرض ناحیه عنوان مطابق با مقدار تنظیم شده نمایش داده خواهد شد.</b></li>
<li><b>CesTitleWidth : تعیین عرض ناحیه عنوان.</b></li>
<li><b>CesTitleAutoHeight : تعیین ارتفاع ناحیه عنوان بصورت خودکار.</b></li>
<li><b>CesTitleHeight : تعیین ارتفاع ناحیه عنوان.</b></li>
</ul>


<h1>متدها</h1>
<ul>
<li><b></b></li>
</ul>

<h1>Enum ها</h1>
</div>

```csharp
    public enum CesTitlePositionEnum
    {
        Top,
        Right,
        Bottom,
        Left,
    }
```

```csharp
    public enum CesTitleContentAlignmentEnum
    {
        Left,
        Center,
        Right,
    }
```