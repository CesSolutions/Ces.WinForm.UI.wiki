<div dir="rtl">

<h1>توضیح</h1>
<p>
آیتم های این کمبوباکس می تواند شامل متن و تصویر باشد. هر آیتم از این کمبو باکس یک نوع CesComboBoxItem است که سازنده آن دو پارامتر از نوع CesSimpleComboBoxItem و CesComboBoxOptions دارد. مشکل اساسی این کنترل آنست که برای آیتم های بیشتر از 200 کندتر عمل خواهد کرد.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/ebe0de40-83bf-4478-9944-cc3f7ea2565f">
</div>

<h1>ویژگی ها</h1>
<ul>
<li><b>CesItemMargin : </b>تنظیم فاصله آیتم ها</li>
<li><b>CesItemHeight : </b>ارتفاع آیتم ها</li>
<li><b>CesImageWidth : </b>عرض تصویر هر آیتم</li>
<li><b>CesShowIndicator : </b>نمایش نشانگر رنگی در کنار آیتمی که ماوس روی آن قرار گیرد. در این مواقع آیتم Highlight نخواهد شد.</li>
<li><b>CesShowImage : </b>امکان نمایش تصویر برای هر آیتم</li>
<li><b>CesAlignToRight : </b>تراز منوی باز شوند از سمت راست کنترل.</li>
<li><b>CesPopupSize : </b>تعیین اندازه اولیه برای منوی باز شونده.</li>
<li><b>CesSource : </b>تخصیص یک لیست از نوع CesSimpleComboBox.</li>
<li><b>CesSelectedItem : </b>آیتم انتخاب شده از نوع CesSimpleComboBox.</li>
<li><b>CesAdjustPopupToParentWidth : </b>نمایش منوی بازشوند با عرض هم تراز با کنترل. در این مواقع اندازه تعیین شده اعمال نخواهد شد.</li>
<li><b>CesShowClearButton : </b>امکان نمایش دکمه حذف آیتم انتخاب شده.</li>
</ul>

<h1>کلاس CesComboBoxItem</h1>
<p>
هر آیتم از کمبو باکس از نوع CesCombnoBoxItem می باشد که در سازنده این کلاس باید دو پارامتر از نوع CesSimpleComboBoxItem و CesComboBoxOptions تعریف شود.
<p/>
<ul>
<li><b>CesItem : </b>ویژگی است که در پارامتر سازنده کلاس مقدار دهی می شود و از نوع CesSimpleComboBoxItem می باشد.</li>
<li><b>CesOptions : </b>در سازنده کلاس مقدار دهی می شود و از نوع CesComboBoxOptions می باشد.</li>
</ul>

<h1>کلاس CesSimpleComboBoxItem</h1>
<p>
هر یک از آیتم های کمبوباکس از نوع CesSimpleComboBox می باشد که دارای سه ویژگی است:
</p>
<ul>
<li><b>Text : </b>متنی که باید نمایش داده شود.</li>
<li><b>Value : </b>مقدار کلید هر آیتم.</li>
<li><b>Image : </b>تعیین تصور برای آیتم.</li>
</ul>

<h1>کلاس CesComboBoxOptions</h1>
<ul>
<li><b>ShowIndicator : </b>امکان نمایش نشانگر بجای Highlught کردن آیتم در زمان حرکت ماوس روی هر آیتم.</li>
<li><b>ShowImage : </b>امکان نمایش تصویر برای هر آیتم.</li>
<li><b>Margin : </b>تعیین فاصله بین آیتم ها.</li>
<li><b>ImageWidth : </b>تعیین پهنای تصویر هر آیتم.</li>
<li><b>ItemHeight : </b>ارتفاع آیتم ها.</li>
<li><b>ItemWidth : </b>تعیین پهنای آیتم ها.</li>
</ul>

</div>
