<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
This control is inherited from .Net "DataGridView" and has all features and properties of .Net "DatGridView" and just some properties added to "CesGridView" to provide new features for user to filter and sort data in grid. Of course, these features do not work on "Button & Combo" column type.
</p>

<p>
کنترل گرید از گرید دات نت ارث بری شده و تمام ویژگی های گرید دات نت را دارا می باشد و تنها چند ویژگی به آن اضافه شده که امکان فیلتر کردن داده های موجود در گرید را امکانپذیر خواهد کرد. البته فیلترینگ روی ستون هایی از نوع Button و Combo اعمال نمی شود.
</p>

<div align="center">
<img src="https://github.com/user-attachments/assets/d712208a-ad03-48cf-b86b-615b4c1cac8e"/>
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesDataSource : </b>Assign data source to control.</li>
<li><b>CesEnableFiltering : </b>Value must be selected from "CesGridFilterActionModeEnum". Elements of this enum define which mouse click can open filter or sort dialog.</li>
<li><b>CesSetAppearance : </b>If set value to true, control automatically set some UI properties according to "CesUserDarkHeader" property</li>
<li><b>CesDarkMode : </b>If set value to true, column and row header change to dark mode.</li>
<li><b>CesLoadingMode : </b>If set value to true, loading screen appear in from of control</li>
<li><b>CesRowSizeMode : </b>Row height of grid can be set from "CesGridViewRowSizeModeEnum"</li>
</ul>

<ul>
<li><b>CesDataSource : </b>لیست داده ها باید از طریق این ویژگی به کنترل ارسال گردد.</li>
<li><b>CesEnableFiltering : </b>این ویژگی امکان فیلتر کردن و مرتب کردن اطلاعات گرد را فراهم خواهد کرد و می تواند یک از گزینه های لیست شمارشی CesGridFilterActionModeEnum باشد.</li>
<li><b>CesSetAppearance : </b>اگر مقدار این ویژگی برابر true باشد، کنترل ظاهر پیش فرض را تغییر خواهد داد.</li>
<li><b>CesDarkMode : </b>اگر مقدار این ویژگی برابر true باشد، در تنظیم ظاهر کنترل، عنوان ستون و سطر تیره خواهد شد.</li>
<li><b>CesLoadingMode : </b>اگر برابر true تنظیم شود که صفحه Loading در مقابل کنترل نمایش داده خواهد شد</li>
<li><b>CesRowSizeMode : </b>ارتفاع ردیف‌ها می تواند یکی از مقادیر "CesGridViewRowSizeModeEnum" باشد</li>
</ul>

<div align="center">
<p>White & Dark mode with CesRowSizeMode = Compact</p>
<img src="https://github.com/user-attachments/assets/8fc95e0a-6b8a-4d4c-afaa-efb5c96b116e" />
<img src="https://github.com/user-attachments/assets/b7510bd0-c321-4b28-b736-5157b5a45743" />
</div>

<div align="center">
<p>White & Dark mode with CesRowSizeMode = Normal</p>
<img src="https://github.com/user-attachments/assets/ec483807-e24e-4820-8ed2-82680202d991" />
<img src="https://github.com/user-attachments/assets/32a62285-79c5-42d7-b44e-9a6388ad3e50" />
</div>

<div align="center">
<p>White & Dark mode with CesRowSizeMode = Comfortable</p>
<img src="https://github.com/user-attachments/assets/414ab203-1654-4903-8424-1fa7c42ca42e" />
<img src="https://github.com/user-attachments/assets/436f4190-cdef-4221-8a83-d2dcadbd3b24" />
</div>

<div align="center">
<p>Loading Mode</p>
<img src="https://github.com/user-attachments/assets/98abd770-a370-4287-84aa-973e6dead285" />
</div>

<p dir="ltr">
If filtering result dose not return any value, following feature will appear to allow user to clear all filtering parameters and show original data. In previous version user must press Ctrl+D to remove all filtering paramters.
</p>

<p>
چنانچه فیلترینگ مقداری را برنگرداند، گرید یک دکمه جهت لغو فیلترینگ نمایش خواهد داد. در نسخه قبلی باید با Ctrl+D این کار انجام میشد که این ویژگی حذف و قابلیت جدید در تصویر مشخص شده است.
</p>
<div align="center">
<img src="https://github.com/user-attachments/assets/e6e580d1-08b4-4507-a4c0-2383e6ba9033"/>
</div>
</div>

<h1>CesGridFilterActionModeEnum</h1>

```csharp
public enum CesGridFilterActionModeEnum
{
    None,
    RightClick,
    LeftClick,
}
```

<h1>CesGridViewRowSizeModeEnum</h1>

```csharp
public enum CesGridViewRowSizeModeEnum
{
    Compact = 20,
    Normal = 30,
    Comfortable = 38,
}
```

```csharp
public class MyData
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public int QTY { get; set; }
    public bool Valid { get; set; }
    public DateTime Done { get; set; }
}

IList<MyData> source = new List<MyData>();
dgv.CesDataSource = mainData;
```
<div dir="rtl">
<h1>Icons / آیکن ها</h1>
<p dir="ltr">If set value of "CesEnableFiltering" to "LeftClick/RightClick", icons will appear on column header but if set to "None" will disappear.</p>
<p>اگر گزینه "CesEnableFiltering" فعال باشد آیکن ها نمایش داده خواهند شد ولی اگر مقدار این ویژگی برابر None باشد هیچ آیکنی نمایش داده نخواهد شد.</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/8863fb56-5017-4b02-a68c-6c3ae551115f" />
</div>
</div>