<div dir="rtl">

<h1>Description / توضیح</h1>
<p dir="ltr">
This control is base control to create other control in which we need border and title. New control must inherit from this class and benefit from all features and properties.
</p>
<p>
این کنترل به عنوان کنترل پایه برای ایجاد سایر کنترل هایی که قرار است دارای Border و Title باشند استفاده می شود و کنترل های جدید باید بجای ارث بری از UserControl از CesControlBase ارث بری کنند. CesControlBase دارای چند متد و تعدادی Property می باشد که در تمام کنترل هایی که از آن ارث بری می کنند وجود خواهد داشت.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c4f5ac05-937b-4a49-aecf-9bf090f7d1b1">
</div>

<h1>CesFocusOptions Group Properties / ویژگی های گروه "CesFocusOptions"</h1>
<p dir="ltr">If new control must be created based on this control, when got focused you can set color for this situation. For example you can see "CesTextBox" code.</p>
<ul dir="ltr">
<li><b>CesHasFocus : </b>If new control need different color when get focus, value must be set to true.</li>
<li><b>CesFocusColor : </b>Set color when control get focused.</li>
</ul>

<p>اگر قرار باشد یک کنترل جدید بر پایه همین کنترل ساخته شود می توان برای زمانی که فوکوس دریافت میکند، رنگ جدید برای آن در نظر گرفت. برای مثال به کدهای کنترل "CesTextBox" رجوع کنید.</p>
<ul>
<li><b>CesHasFocus : </b>اگر مقدار این ویژگی برابر true باشد، کنترل در زمان دریافت فوکوس رنگ پس زمینه را به آنچه که برای این ویژگی تعیین شده تغییر خواهد داد.</li>
<li><b>CesFocusColor : </b>رنگ پس زمینه کنترل در زمان دریافت فوکوس.</li>
</ul>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/390c408c-2971-449d-bf46-f533095296ad">
</div>

<h1>CesBorderOptions Group Properties / ویژگی های گروه "CesBorderOptions"</h1>
<ul dir="ltr">
<li><b>ChildContainer : </b>When new control inherits from "CesBaseControl", Only one control (like Panel) can be located inside new control and other sub-controls shall be added to panel because, "CesBaseControl" only arrange "ChildContainer" inside new control.</li>
<li><b>CesPadding : </b>Set new inside distance.</li>
<li><b>CesHasNotification : </b>If set value to true, border color change to "CesNotificationColor".</li>
<li><b>CesNotificationColor : </b>Set color for notification.</li>
<li><b>CesAutoHeight : </b>If set value to true, control height will be adjusted automatically.</li>
<li><b>CesBackColor : </b>Set back color.</li>
<li><b>CesBorderColor : </b>Set border color.</li>
<li><b>CesBorderThickness : </b>Set border thickness.</li>
<li><b>CesBorderRadius : </b>Set radius of corner.</li>
</ul>

<ul>
<li><b>ChildContainer : </b>زمانی که یک کنترل از CesControlBase ارث بری می کند تنها یک کنترل می تواند به آن اضافه کند و در صورتی که نیاز باشد کنترل جدید از چندین کنترل تشکیل شود، باید تمامی کنترل های در داخل یک Panel قرار داده شوند و در متد سازنده کنترل جدید باید مقدار این ویژگی برابر Panel و یا تنها کنترل موجود در UserControl باشد.</li>
<li><b>CesPadding : </b>مقدار حاشیه داخلی اجزای کنترل.</li>
<li><b>CesHasNotification : </b>اگر مقدار این ویژگی برابر true باشد، کنترل رنگ حاشیه و عنان را مطابق رنگ تعیین شده برای این منظور تغییر خواهد داد تا زمانی که مقدار این ویژگی برابر false شود.</li>
<li><b>CesNotificationColor : </b>رنگ اعلان برای کنترلی که مقدار ویژگی HasNotification آن برابر true باشد.</li>
<li><b>CesAutoHeight : </b>اگر مقدار این ویژگی برابر true باشد، کنترل ارتفاع خود را بصورت خودکار تنظیم خواهد کرد.</li>
<li><b>CesBackColor : </b>رنگ پس زمینه.</li>
<li><b>CesBorderColor : </b>رنگ حاشیه.</li>
<li><b>CesBorderThickness :</b> ضخامت حاشیه.</li>
<li><b>CesBorderRadius : </b>شعاع گوشه های حاشیه.</li>
</ul>

<div align="center">
<p><u>CesHasNotification</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/f3736ab2-762a-4d38-a12b-2d1c0e39eff6">
</div>

<h1>CesTitleOptions Group Properties / ویژگی های گروه "CesTitleOptions"</h1>
<ul dir="ltr">
<li><b>CesShowIcon : </b>Show/Hide icon in title area.</li>
<li><b>CesIcon : </b>Select image as icon to show in title area.</li>
<li><b>CesShowTitle : </b>Show/Hide title text in title area.</li>
<li><b>CesTitleBackground : </b>Set title area back color.</li>
<li><b>CesTitleFont : </b>Set title text font.</li>
<li><b>CesTitleTextColor : </b>Set color for title text.</li>
<li><b>CesTitleText : </b>Set text for title to show in title area.</li>
<li><b>CesTitlePosition : </b>Value must be selected from "CesTitlePositionEnum".</li>
<li><b>CesTitleTextAlignment : </b>Value must be selected from "CesTitleContentAlignmentEnum".</li>
<li><b>CesTitleAutoWidth : </b>If value set to true, width of title area adjust automatically.</li>
<li><b>CesTitleWidth : </b>Set title area width.</li>
<li><b>CesTitleAutoHeight : </b>If set value to true, title area height adjust automatically.</li>
<li><b>CesTitleHeight : </b>Set title area height.</li>
</ul>


<ul>
<li><b>CesShowIcon : </b>این امکان وجود دارد که بجای نمایش متن عنوان از آیکن استفاده کرد.</li>
<li><b>CesIcon : </b>انتخاب یک آیکن برای نمایش بجای متن عنوان.</li>
<li><b>CesShowTitle : </b>امکان آن را فراهم خواهد کرد که آای کنترل دارای عنوان باشد یا خیر. برای نمایش عنوان از نوع متن و یا آیکن، مقدار این ویژگی باید true باشد.</li>
<li><b>CesTitleBackground : </b>رنگ پس زمینه ناحیه عنوان.</li>
<li><b>CesTitleFont : </b>فونت عنوان.</li>
<li><b>CesTitleTextColor : </b>رنگ متن عنوان.</li>
<li><b>CesTitleText : </b>متن عنوان.</li>
<li><b>CesTitlePosition : </b>موقعیت عنوان که می تواند یکی از مقادیر CesTitlePositionEnum باشد.</li>
<li><b>CesTitleTextAlignment : </b>ترازبندی متن که می تواند یکی از مقادیر CesTitleContentAlignmentEnum باشد.</li>
<li><b>CesTitleAutoWidth : </b>اگر مقدار این ویژگی برابر true باشد، عرض ناحیه عنوان بصورت خودکار تنظیم خواهد شد در غیر اینصورت عرض ناحیه عنوان مطابق با مقدار تنظیم شده نمایش داده خواهد شد.</li>
<li><b>CesTitleWidth : </b>تعیین عرض ناحیه عنوان.</li>
<li><b>CesTitleAutoHeight : </b>تعیین ارتفاع ناحیه عنوان بصورت خودکار.</li>
<li><b>CesTitleHeight : </b>تعیین ارتفاع ناحیه عنوان.</li>
</ul>

<div align="center">
<p><u>CesIcon</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/502a840f-5d49-4735-864d-bcd8219378e8">
</div>

<div align="center">
<p><u>CesTitlePosition</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/6f8e8b3a-b829-4f00-b776-fde9c6104f41">
</div>

<div align="center">
<p><u>CesTitleTextAlignment</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/21fb2e11-7d79-4724-9974-a059acf5fad9">
</div>


<h1>Methods / متدها</h1>
<p dir="ltr">If changing properties value didn't applyto control, you call following methods to force control apply changes.</p>
<ul dir="ltr">
<li><b>ApplyPropertyValue : </b>Apply new value to control.</li>
<li><b>ArrangeControls : </b>Arrange "CesChildContainer" control.</li>
<li><b>GenerateBorder : </b>Generate border and title.</li>
</ul>

<p>چنانچه با تغییر مقادیر property ها تغییرات اعمال نشد و یا چیدمان اجزای داخلی کنترل منظم نشدند می توانید از دو متد زیر اقدام به بروزرسانی کنترل نمایید.</p>
<ul>
<li><b>ApplyPropertyValue : </b>اعمال مقادیر در کنترل جدید.</li>
<li><b>ArrangeControls : </b>مرتب سازی "CesChildContainer" در کنترل جدید.</li>
<li><b>GenerateBorder : </b>رسم حاشیه و عنوان.</li>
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
<p dir="ltr">
If you want to create new control based on CesControlBase, just inherit from "CesControlBase" and assign "CesChildContainer".
</p>
<p>
چنانچه بخواهید UserControl سفارشی خود را بر پایه CesControlBase ایجاد کنید کافیست که کنترل جدید از CEsControlsBase ارث بری کند و متد سازنده نیز متغیر ChildContainer را مقدار دهی کنید.
</p>
</div>

```csharp
public CesDatePicker()
{
    InitializeComponent();
    ChildContainer = this.pnlChildControl;
} 
```

<div dir="ltr">
<p>
Assigning "CesChildContainer" must be done after "InitializeComponent" method in constructor. You created your control based on "CesControlBase" so far. In new control you can implement new properties and add new features to your control. If you need to update "CesControlBase" elements, you can write your code in "Paint" event then call "GenerateBorder" method.
</p>
<p>
As mentioned above, you can use "CesControlBase" to create you own control to have "Border" and "Title". Just notice that you cant only add one control in you new control and if you need more control, you must add all of them to a "Panel" control and assign this panel to "CesChildContainer".
</p>
</div>

<div dir="rtl">
<p>
حتما مقدار دهی ChildContainer باید بعد از متد InitializeComponent باشد. تا به اینجای کار شما کنترل سفارشی خود را برپایه CesControlBase ایجاد کرده اید. در کنترل جدید می تواند Peopertyهای خود را اضافه کنید و ویژگی های جددی به کنترل خود اضافه کنید. همچنین در صورت نیاز به بروزرسانی اجزای CesBaseControl می توانید متد Paint در کنترل جدید را کد نویسی کنید و در انتهای متد GenerateBorder را فراخوانی کنید.
</p>
<p>
همانطور که قبلا توضیح داده شد، می توانید از CesBaseControl جهت ایجاد کنترل سفارشی که مایل هستید دارای Border و Title باشد استفاده کنید. تنها به این نکته توجه کنید که یا باید یک Control تکی در UserControl خود قرار دهید و یا اگر به چندین کنترل نیاز دارید باید تمامی آنها را در یک Panel بگذارید و در متد سازنده کنترل جدید این Panel را به عنوان ChildContainer معرفی کنید.
</p>
</div>