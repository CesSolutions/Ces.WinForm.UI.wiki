<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
Items of this control can be text and image. Each Item is "CesComboBoxItem" class.
</p>
<p>
آیتم های این کمبوباکس می تواند شامل متن و تصویر باشد. هر آیتم از این کمبو باکس یک نوع "CesComboBoxItem" است.
</p>

<div align="center">
<img src="https://github.com/user-attachments/assets/a6ebcc80-9294-4cf8-902b-2c9608910321">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesDataSource : </b>Assign data source to show in popup window.</li>
<li><b>CesItemHeight : </b>Set each item height.</li>
<li><b>CesImageWidth : </b>Set image width in each item.</li>
<li><b>CesShowIndicator : </b>If set value to true, when user move mouse over items, instead of highlight the item, shows an indictor next to item.</li>
<li><b>CesShowImage : </b>Show/Hide image of item.</li>
<li><b>CesAlignToRight : </b>If set value to true, popup window align to right edge of control.</li>
<li><b>CesPopupSize : </b>Set new size for popup.</li>
<li><b>CesSource : </b>Set source to show in combobox.</li>
<li><b>CesSelectedItem : </b>Get selected item.</li>
<li><b>CesSelectedValue : </b>Get selected ValueMember from CesSelectedItem.</li>
<li><b>CesAdjustPopupToParentWidth : </b>If set value to true, popup width will be set to control width.</li>
<li><b>CesShowClearButton : </b>Show/Hide clear button inside the control.</li>
<li><b>CesShowAddItemButton : </b>Show/Hide Add button inside the control. User can add codes for CesAddItemClicked.</li>
<li><b>CesShowEditItemButton : </b>Show/Hide Edit button inside the control. User can add codes for CesEditItemClicked.</li>
<li><b>CesShowReloadDataButton : </b>Show/Hide Reload Data button inside the control. User can add codes for CesReloadDataClicked.</li>
<li><b>CesLoadingMode : </b>Set value to true to show user, loading operation is running.</li>
<li><b>CesKeepPreviousSelection : </b>After loading data, previous selection will select automatically</li>
<li><b>CesSelectFirstItemIfPreviousWasNull : </b>After loading data, automatically select first item if previous value was null</li>
<li><b>CesSelectFirstItem : </b>After loading data, automatically select first item</li>
<li><b>CesDropDownOnFocus : </b>Allow control to show popup automatically after got focused.</li>

<img src="https://github.com/user-attachments/assets/d6c07d44-0b58-4d5b-888d-4cfa8ffb500f">

</ul>

<ul>
<li><b>CesDataSource: </b>تخصیص لیستی از داده ها جهت نمایش در منوی باز شونده.</li>
<li><b>CesItemHeight : </b>ارتفاع آیتم ها.</li>
<li><b>CesImageWidth : </b>عرض تصویر هر آیتم.</li>
<li><b>CesShowIndicator : </b>نمایش نشانگر رنگی در کنار آیتمی که ماوس روی آن قرار گیرد. در این مواقع آیتم Highlight نخواهد شد.</li>
<li><b>CesShowImage : </b>امکان نمایش تصویر برای هر آیتم</li>
<li><b>CesAlignToRight : </b>تراز منوی باز شوند از سمت راست کنترل.</li>
<li><b>CesPopupSize : </b>تعیین اندازه اولیه برای منوی باز شونده.</li>
<li><b>CesSource : </b>تخصیص یک لیست از نوع CesSimpleComboBox.</li>
<li><b>CesSelectedItem : </b>آیتم انتخاب شده را بر می گرداند..</li>
<li><b>CesSelectedValue : </b>مقدار ValueMember را از CesSelectedItem بر می گرداند.</li>
<li><b>CesAdjustPopupToParentWidth : </b>نمایش منوی بازشوند با عرض هم تراز با کنترل. در این مواقع اندازه تعیین شده اعمال نخواهد شد.</li>
<li><b>CesShowClearButton : </b>امکان نمایش دکمه حذف آیتم انتخاب شده.</li>
<li><b>CesShowAddItemButton : </b>امکان نمایش دکمه افزودن آیتم. کاربر می تواند در رویداد CesAddItemClicked کد نویسی کند.</li>
<li><b>CesShowEditItemButton : </b>امکان نمایش دکمه ویرایش آیتم. کاربر می تواند در رویداد CesEditItemClicked کد نویسی کند.</li>
<li><b>CesShowLoadButton : </b>امکان نمایش دکمه بارگذاری اطلاعات. کاربر می تواند در رویداد CesLoadClicked کد نویسی کند.</li>
<li><b>CesLoadingMode : </b>اگر مقدار این ویژگی true .باشد به کاربر اعلان می‌کند که عملیات بارگذاری در حال انجام است</li>
<li><b>CesKeepPreviousSelection : </b>انتخاب خودکار آیتم جاری بعد از بارگذاری مجدد</li>
<li><b>CesSelectFirstItemIfPreviousWasNull : </b>اگر در بارگذاری مجدد آیتم قبلی وجود نداشته باشد برنامه اولین آیتم را انتخا خواهد کرد</li>
<li><b>CesSelectFirstItem : </b>انتخاب اولین آیتم بعد از بارگذاری داده‌ها در کنترل</li>
<li><b>CesDropDownOnFocus : </b>اجازه می‌دهد تا کنترل پس از دریافت فوکوس، منوی کمبو را خودکار باز کند</li>
</ul>

<h1>CesComboBoxItem</h1>
<p dir="ltr">
Each item ofcombobox is CesComboBoxItem and its constructor needs two parameters and must be defined.
</p>

<ul dir="ltr">
<li><b>CesItem : </b>This parameter is "CesSimpleComboBoxItem" class and is a data structure for each item.</li>
<li><b>CesOptions : </b>This parameter is "CesComboBoxOptions" class and contains all configuration of each items.</li>
</ul>

<p>
هر آیتم از کمبو باکس از نوع CesComboBoxItem می باشد که در سازنده این کلاس باید دو پارامتر از نوع CesSimpleComboBoxItem و CesComboBoxOptions تعریف شود.
<p/>

<ul>
<li><b>CesItem : </b>ویژگی است که در پارامتر سازنده کلاس مقدار دهی می شود و از نوع CesSimpleComboBoxItem می باشد.</li>
<li><b>CesOptions : </b>در سازنده کلاس مقدار دهی می شود و از نوع CesComboBoxOptions می باشد.</li>
</ul>

</div>

<h1>CesSimpleComboBoxItem</h1>
<p>
Each item of "CesComboBox" get its data by following structure:
</p>
<ul>
<li><b>Text : </b>Text of item.</li>
<li><b>Value : </b>Value of item.</li>
<li><b>Image : </b>Image of item.</li>
</ul>

<p dir="rtl">
هر یک از آیتم های کمبوباکس از نوع CesSimpleComboBox می باشد که دارای سه ویژگی است:
</p>
<ul dir="rtl">
<li><b>Text : </b>متنی که باید نمایش داده شود.</li>
<li><b>Value : </b>مقدار کلید هر آیتم.</li>
<li><b>Image : </b>تعیین تصور برای آیتم.</li>
</ul>

<h1>CesComboBoxOptions</h1>
<ul>
<li><b>ShowIndicator : </b>If value set to true, when user move mouse on item, instead of highlight the item, show indicator next to item.</li>
<li><b>ShowImage : </b>Show/Hide image.</li>
<li><b>ImageWidth : </b>Set image width.</li>
<li><b>ItemHeight : </b>Set item height.</li>
<li><b>ItemWidth : </b>Set item width.</li>
</ul>

<ul dir="rtl">
<li><b>ShowIndicator : </b>امکان نمایش نشانگر بجای Highlught کردن آیتم در زمان حرکت ماوس روی هر آیتم.</li>
<li><b>ShowImage : </b>امکان نمایش تصویر برای هر آیتم.</li>
<li><b>ImageWidth : </b>تعیین پهنای تصویر هر آیتم.</li>
<li><b>ItemHeight : </b>ارتفاع آیتم ها.</li>
<li><b>ItemWidth : </b>تعیین پهنای آیتم ها.</li>
</ul>

<h1 dir="rtl">Methods/ متدها</h1>

<ul>
<li><b>GetValue< T >("Property Name"): </b>A generic method, that return property value from selected item. default property is "Id" it is not necessary to define it but, defining value type is mandatory.</li>
<li><b>GoToValueMember< T >("searchValue"): </b>A generic method to find and select item according to input parameter to search in "CesValueMember". If nothing found, return default value.</li>
<li><b>GoToDisplyMember< T >("searchValue"): </b>A generic method to find and select item according to input parameter to search in "CesDisplyMember". If nothing found, return default value.</li>
<li><b>ClearPreviousSelection() : </b></li>
<li><b>HasPreviousSelection() : </b></li>
</ul>

<ul dir="rtl">
<li><b>GetValue< T >("Property Name"): </b>یک متد جنریک جهت دریافت مقدار یک Property از CesSelecteditem. نام Property بصورت پیش فرض Id می باشد و الزامی برای تعریف آن در پارامتر متد نیست ولی نوع مقدار برگشتی باید تعیین شود.</li>
<li><b>GoToValueMember< T >("searchValue"): </b>این متد جنریک آیتم مورد نظر را با توجه به پارامتر ورودی در CesValueMember جستجو خواهد کرد و در صورت یافتن مقدار گزینه مورد نظر را انتخاب خواهد کرد. اگر آیتمی پیدا نشود مقدار پیش فرض برگردانده خواهد شد.</li>
<li><b>GoToDisplayMember< T >("searchValue"): </b>این متد جنریک آیتم مورد نظر را با توجه به پارامتر ورودی در CesDisplayMember جستجو خواهد کرد و در صورت یافتن مقدار گزینه مورد نظر را انتخاب خواهد کرد. اگر آیتمی پیدا نشود مقدار پیش فرض برگردانده خواهد شد.</li>
<li><b>ClearPreviousSelection() : </b>حذف شناسه آیتم قبلی</li>
<li><b>HasPreviousSelection() : </b>بررسی می‌کند که آیا شناسه قبلی وجود دارد یا خیر</li>
</ul>

<h1 dir="rtl">Events / رویدادها</h1>

<ul>
<li><b>CesSelectedItemChanged : </b>Raises event if user click on each item.</li>
</ul>

<ul>
<li><b>CesAddItemClicked : </b>User can assign codes to this event to add new item to data source</li>
</ul>

<ul>
<li><b>CesEditItemClicked : </b>User can assign codes to this event to edit selected item.</li>
</ul>

<ul>
<li><b>CesLoadClicked : </b>User can load/reload data according to his need.</li>
</ul>

<ul dir="rtl">
<li><b>CesSelectedItemChanged : </b>اگر کاربر یک آیتم از کمبو را انتخاب کنداین رویداد اجرا می شود.</li>
</ul>

<ul dir="rtl">
<li><b>CesAddItemClicked : </b>امکان کدنویسی جهت افزودن اطلاعات به منبع داده با توجه به نیاز کاربر.</li>
</ul>

<ul dir="rtl">
<li><b>CesEditItemClicked : </b>امکان کدنویسی جهت ویرایش آیتم انتخاب شده با توجه به نیاز کاربر.</li>
</ul>

<ul dir="rtl">
<li><b>CesLoadClicked : </b>امکان کدنویسی جهت بازنشانی اطلاعات با توجه به نیاز کاربر.</li>
</ul>

<h1 dir="rtl">Example / مثال</h1>

```csharp    
public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
    }

    IList<Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem> source =
        new List<Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem>();

    private void Form1_Load(object sender, EventArgs e)
    {
        source.Clear();

        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\001-file.png")));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\add.png")));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\arrow-back-1-icon.png")));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\Arrow-download-2-icon.png")));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\002-question.png")));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\002-question.png")));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item ", null, Image.FromFile(@"E:\Icon\24\002-question.png")));

        this.cesSimpleComboBox1.CesDataSource = source;
    }
}
```
<div dir="rtl">
<p dir="ltr">In a simple mode, you set text only.</p>
<p>در حالت ساده می توان فقط متن را مشخص کرد:</p>
</div>

```csharp
public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
    }

    IList<Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem> source =
        new List<Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem>();

    private void Form1_Load(object sender, EventArgs e)
    {
        source.Clear();

        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item1"));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item2"));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item3"));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item4"));
        source.Add(new Ces.WinForm.UI.CesComboBox.CesSimpleComboBoxItem("item5"));

        this.cesSimpleComboBox1.CesDataSource = source;
    }
}
```