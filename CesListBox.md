<div dir="rtl">
<h1>توضیح</h1>
<p>
لیست باکس امکان نمایش تصویر و جستجوی مقدار را فراهم میکند.
</p>

<div align="center">
<img src ="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/7928671b-e6e8-4a7d-89ec-83a7b2e18a83" />
</div>

<h1>ویژگی ها</h1>
<ul>
<li><b>CesSelectedItem : </b>این ویژگی آخرین آیتم انتخاب شده در لیست باکس رانگهداری می کند.</li>
<li><b>CesSelectedItems : </b>این ویژگی در صورتی که قابلیت CesMultiSelect فعال باشد تمام آیتم های انتخاب شده در لیست باکس را نگهداری خواهد کرد.</li>
<li><b>CesMultiSelect : </b>فعال / غیر فعال کردن قابلیت چندین آیتم بصورت همزمان در لیست باکس.</li>
<li><b>CesIndicatorColor : </b>اگر ویژگی CesShowIndicator فعال باشد، زمانی که ماوس روی آیتم ها حرکت کند یک نشانگر رنگی کنار آیتم نمایش داده خواهد شد و آیتم هایلایت نخواهد شد.</li>
<li><b>CesHighlightColor : </b>تعیین رنگ هایلایت زمانی که که کاربر ماوس را روی آیتم ها حرکت می دهد.</li>
<li><b>CesSelectionColor : </b>تعیین رنگ پس زمینه برای آیتم هایی که توسط کاربر انتخاب می شوند.</li>
<li><b>CesSelectionForeColor : </b>تعیین رنگ متن برای آیتم هایی که توسط کاربر انتخاب می شوند.</li>
<li><b>CesValueMember : </b>تعیین نام ستونی که قرار است مقدار آن به عنوان Value برای هر آیتم در نظر گرفته شود.</li>
<li><b>CesDisplayMember : </b>تعیین نام ستونی که قرار است مقدار آن به عنوان متن قابل نمایش برای هر آیتم در نظر گرفته شود.</li>
<li><b>CesImageMember : </b>تعیین نام ستونی که قرار است مقدار آن به عنوان تصویر برای هر آیتم در نظر گرفته شود.</li>
<li><b>CesShowIndicator : </b>فعال / غیر فعال کردن ویژگی نمایش نشانگر کنار آیتم ها بجای هایلایت کردن آیتم ها زمانی که کاربر ماوس را روی آیتم ها حرکت می دهد.</li>
</ul>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/8f2ea864-6da1-46f8-b27a-6fa4bc7507a9" />
</div>

<ul>
<li><b>CesShowImage : </b>اگر مقدار این گزینه برابر true باشد کنترل لیست باکس تصویر متناظر با آن آیتم را نمایش خواهد داد.</li>
<li><b>CesImageWidth : </b>تعیین پهنای تصویر هر یک از آیتم ها.</li>
<li><b>CesItemHeight : </b>تعیین ارتفاع آیتم های لیستباکس.</li>
<li><b>CesShowSearchBox : </b>فعال / غیر فعال کردن نوار جستجوی بالای لیست باکس.</li>
<li><b>CesShowStatusBar : </b>فعال / غیر فعال کردن نوار وضعیت پایین لیست باکس.</li>
</ul>

<h1>متدها</h1>
<ul>
<li><b>CesDataSource : </b>جهت ارسال لیست داده ها باید لیست مورد نظر را به متد CesDataSource ارسال کنید. این متد Generic بوده و باید نوع لیست نیز مشخص شود.</li>
<li><b>ClearSelection: </b>با صدا زدن این متد تمامی انتخاب های کاربر حذف خواهد شد.</li>
</ul>

<h1>رویداد CesSelectedItemChanged</h1>
این رویداد زمانی که کاربر روی هر یک از آیتم های لیست باکس کلیک بکند اجرا خواهد شد.

<h1>کلاس CesListBoxItemProperty</h1>
در زمان ارسال لیست به کنترل از طریق متد CesDataSource چنانچه کلاسی تعریف نکرده باشید می توانید از این کلاس استفاده کنید و برای یک لیست از داده های string فقط کافیست تا متغیر Text از کلاس مقداردهی شود.
</div>

```csharp
public class CesListBoxItemProperty
{
    // تعیین مقدار متن جهت نمایش الزامی می باشد
    public CesListBoxItemProperty(string? text = null, object? value = null, Image? image = null)
    {
        this.Value = value;
        this.Text = text;
        this.Image = image;
    }

    public string? Text { get; set; }
    public object? Value { get; set; }
    public Image? Image { get; set; }
}
```

<div dir="rtl">
<h1>مثال</h1>
در مثال زیر نتیجه دستور System.Enum برگشت یک لیست از نوع string است که در نهایت تبدیل به نوع کلاس CesListBoxItemProperty شده است.
</div>

```csharp
var comboSource = new List<Ces.WinForm.UI.CesListBox.CesListBoxItemProperty>();

comboSource = System.Enum
    .GetNames(typeof(CesGridFilterTypeEnum))
    .OrderBy(x => x)
    .Select(s => new CesListBox.CesListBoxItemProperty
    {
        Value = s,
        Text = s,
    })
    .ToList();

comFilterType.CesValueMember = "Value";
comFilterType.CesDisplayMember = "Text";
comFilterType.CesDataSource<Ces.WinForm.UI.CesListBox.CesListBoxItemProperty>(comboSource);
```