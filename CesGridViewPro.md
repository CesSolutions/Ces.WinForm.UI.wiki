<h1 dir="rtl">Description / توضیح</h1>

<p>
This control has been made with combination of other dot net controls to create a grid view with filtering row.
</p>

<p dir="rtl">
این کنترل از ترکیب سایر کنترل‌های دات نت ایجاد شده و دارای یک ردیف جهت فیلترینگ گرید می باشد
</p>

<div align="center">
<img src="https://github.com/user-attachments/assets/2da43342-328a-421b-b8a9-240ab4c9c0dd"/>
</div>

<h1 dir="rtl">Properties / ویژگی ها</h1>
<ul>
<li><b>CesHeaders : </b>Return a list of all headers in grid. Header is type of CesColumnHeader.</li>
<li><b>CesRowSizeMode : </b>Can be one of CesGridViewRowSizeModeEnum items</li>
<li><b>CesTheme : </b>Set theme of control</li>
<li><b>CesDataSource : </b>Data source to show in grid control.</li>
<li><b>CesEnableFilteringRow : </b>Enable/Disable filtering row</li>
<li><b>CesHeaderHeight : </b>Height of header can be set to any number by assigning int value to this property.</li>
<li><b>CesHeaderTextAlignment : </b>Change header text alignment in column header</li>
<li><b>CesTitleTextAlignment : </b>Change text alignment in title</li>
<li><b>CesTitleVisible : </b>Set visibility of title</li>
<li><b>CesTitle : </b>Set title for grid</li>
<li><b>CesTitleColor : </b>Set color for title in grid</li>
<li><b>CesEnableOptions : </b>Set visibility of option button in top-left corner</li>
</ul>

<ul dir="rtl">
<li><b>CesHeaders : </b>لیتسی از عنوان ستون‌ها را بر می‌گرداند که از نوع CesColumnHeader می‌باشد</li>
<li><b>CesRowSizeMode : </b>آین آیتم می‌توان یکی از اعضای لیست شمارشی CesGridViewRowSizeModeEnum باشد</li>
<li><b>CesTheme : </b>تنظیم تم کنترل</li>
<li><b>CesDataSource : </b>تخصیص منبع اطلاعات جهت نمایش اطلاعات در گرید</li>
<li><b>CesEnableFilteringRow : </b>فعال/غیرفعال کردن ردیف فیلترینگ</li>
<li><b>CesHeaderHeight : </b>تعیین ارتفاع عنوان ستون‌ها</li>
<li><b>CesHeaderTextAlignment : </b>تعیین موقعیت متن عناون ستون</li>
<li><b>CesTitleTextAlignment : </b>تعیین موقعیت عنوان گرید</li>
<li><b>CesTitleVisible : </b>نمایش/عدم نمایش عنوان گرید</li>
<li><b>CesTitle : </b>تعیین متن عنوان گرید</li>
<li><b>CesTitleColor : </b>تعیین رنگ عنوان گرید</li>
<li><b>CesEnableOptions : </b>فعال/غیرفعال کردن دکمه Option که در موقعیت چپ-بالا قرار دارد</li>
</ul>

<h1 dir="rtl">Standard Grid Properties / ویژگی‌های استاندارد گرید</h1>
<ul>
<li><b>RowCount</b></li>
<li><b>Rows</b></li>
<li><b>SelectedRows</b></li>
<li><b>SelectedColumns</b></li>
<li><b>SelectedCells</b></li>
<li><b>CurrentRow</b></li>
<li><b>CurrentCellAddress
<li><b>CurrentCell</b></li>
<li><b>ColumnCount</b></li>
<li><b>RowHeadersVisible</b></li>
<li><b>RowHeadersDefaultCellStyle</b></li>
<li><b>RowHeadersBorderStyle</b></li>
<li><b>ReadOnly</b></li>
<li><b>MultiSelect</b></li>
<li><b>RowHeadersWidth</b></li>
<li><b>GridColor</b></li>
<li><b>RowsDefaultCellStyle</b></li>
<li><b>ShowRowErrors</b></li>
<li><b>ShowCellToolTips</b></li>
<li><b>ShowCellErrors</b></li>
<li><b>SelectionMode</b></li>
<li><b>ScrollBars</b></li>
<li><b>RowTemplate</b></li>
<li><b>ShowEditingIcon</b></li>
<li><b>AutoSizeRowsMode</b></li>
<li><b>AutoSizeColumnsMode</b></li>
<li><b>AlternatingRowsDefaultCellStyle</b></li>
<li><b>AllowUserToResizeRows</b></li>
<li><b>AllowUserToResizeColumns</b></li>
<li><b>AllowUserToOrderColumns
<li><b>AllowUserToDeleteRows</b></li>
<li><b>AllowUserToAddRows</b></li>
<li><b>DefaultCellStyle</b></li>
<li><b>Columns</b></li>
<li><b>CellBorderStyle</b></li>
</ul>

<h1>CesGridViewRowSizeModeEnum</h1>

```csharp
    public enum CesGridViewRowSizeModeEnum : int
    {
        Compact = 20,
        Normal = 30,
        Comfortable = 38,
    }
```
<h1 dir="rtl">Events / رویدادها</h1>

<ul>
<li><b>OptionsButtonClick : </b>For option button can assign code to execute special actions</li>
</ul>

<ul dir="rtl">
<li><b>OptionsButtonClick : </b>جهت اجرای دستورات ویژه، می‌توان برای رویداد کلیک دکمه Option کد نویسی کرد</li>
</ul>

<h1 dir="rtl">Grid Standard Events / رویدادهای استاندارد گرید</h1>

```csharp
public event EventHandler<DataGridViewCellEventArgs> GridViewCellClick;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellContentClick;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellContentDoubleClick;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellDoubleClick;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellEnter;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellLeave;
public event EventHandler<DataGridViewCellMouseEventArgs> GridViewCellMouseClick;
public event EventHandler<DataGridViewCellMouseEventArgs> GridViewCellMouseDoubleClick;
public event EventHandler<DataGridViewCellMouseEventArgs> GridViewCellMouseDown;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellMouseEnter;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellMouseLeave;
public event EventHandler<DataGridViewCellMouseEventArgs> GridViewCellMouseUp;
public event EventHandler<DataGridViewCellPaintingEventArgs> GridViewCellPainting;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellValidated;
public event EventHandler<DataGridViewCellValidatingEventArgs> GridViewCellValidating;
public event EventHandler<DataGridViewCellEventArgs> GridViewCellValueChanged;
public event EventHandler<DataGridViewColumnEventArgs> GridViewColumnAdded;
public event EventHandler<DataGridViewColumnEventArgs> GridViewColumnRemoved;
public event EventHandler<KeyEventArgs> GridViewKeyDown;
public event EventHandler<KeyPressEventArgs> GridViewKeyPress;
public event EventHandler<KeyEventArgs> GridViewKeyUp;
public event EventHandler<PaintEventArgs> GridViewPaint;
public event EventHandler<EventArgs> GridViewSelectionChanged;
public event EventHandler<DataGridViewRowEventArgs> GridViewUserAddedRow;
public event EventHandler<DataGridViewRowEventArgs> GridViewUserDeletedRow;
public event EventHandler<DataGridViewRowCancelEventArgs> GridViewUserDeletingRow;
public event EventHandler<EventArgs> GridViewValidated;
public event EventHandler<CancelEventArgs> GridViewValidating;
```