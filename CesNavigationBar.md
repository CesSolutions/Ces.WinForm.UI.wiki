<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
Inherited from .Net ToolStrip control and equipped with new predefined new items . Main goal is to navigate between rows in CesGridView and of course do some functions which are repetitive.
</p>
<p>
این کنترل از ToolStrip دات نت ارث بری کرده و همان ویژگی ها را دارد ضمن آنکه گزینه های جدید و از پیش تعریف شده نیز به آن اضافه شده است. هدف اصلی از این کنترل هدایت بین ردیف های CesGridView می باشد.
</p>

<div align="center" >
<img src="https://github.com/user-attachments/assets/0ac5f7f9-6255-456e-b20c-072e214ead2d">
</div>

<h1>Properties / ویژگی ها</h1>

<div align="center" >
<p><u>Button Sections</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/e9bfb03c-e740-4ef4-a6d2-e7e74c2dd355">
</div>

<ul dir="ltr">
<li><b>CesShowHelpSection: </b>Show/Hide help section.</li>
<li><b>CesShowNavigationSection: </b>Show/Hide navigation section.</li>
<li><b>CesShowDataSection: </b>Show/Hide data section.</li>
<li><b>CesShowOperationSection: </b>Show/Hide operation section.</li>
<li><b>CesShowMiscSection: </b>Show/Hide misc. section.</li>
<li><b>CesShowDataSeparator: </b>Show/Hide data separation line.</li>
<li><b>CesShowOperationSeparator: </b>Show/Hide operation separation line.</li>
<li><b>CesGridView: </b>Value of this property shall be "CesGrisView" control.</li>
<li><b>CesIconMode: </b>Value of this property shall be member of "CesIconModeEnum".</li>
<li><b>CesImageScaling: </b>Value of this property shall be "None/FitToSize"</li>
<li><b>CesShowFilterButton: </b>Show/Hide filter button.</li>
<li><b>CesShowSortButton: </b>Show/Hide sort button.</li>
<li><b>CesShowLoadButton: </b>Show/Hide load button.</li>
<li><b>CesShowNewButton: </b>Show/Hide new button.</li>
<li><b>CesShowEditButton: </b>Show/Hide edit button.</li>
<li><b>CesShowDeleteButton: </b>Show/Hide delete button.</li>
<li><b>CesShowFullScreenButton: </b>Show/Hide full-screen button.</li>
<li><b>CesShowExportButton: </b>Show/Hide export button.</li>
</ul>

<div align="center" >
<p><u>Icon Mode</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/fae2e026-ef58-4224-b86c-7cca14f675e9">
</div>

<div align="center" >
<p><u>Image Scaling</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/689ca6dc-f1b0-481c-b865-2eedb1ca93a4">
</div>

<ul>
<li><b>CesShowHelpSection: </b>نمایش/عدم نمایش بخش helo.</li>
<li><b>CesShowNavigationSection: </b>نمایش/عدم نمایش بخش navigation.</li>
<li><b>CesShowDataSection: </b>نمایش/عدم نمایش بخش data.</li>
<li><b>CesShowOperationSection: </b>نمایش/عدم نمایش بخش operation.</li>
<li><b>CesShowMiscSection: </b>نمایش/عدم نمایش بخش misc.</li>
<li><b>CesShowDataSeparator: </b>نمایش/عدم نمایش خط جدایش بخش helo.</li>
<li><b>CesShowOperationSeparator: </b>نمایش/عدم نمایش خط جدایش بخش helo.</li>
<li><b>CesGridView: </b>مقدار این ویژگی باید یک کنترل از نوع CesGridView باشد.</li>
<li><b>CesIconMode: </b>مقدار این ویژگی باید یکی از اعضای شمارشی CesIconMode باشد.</li>
<li><b>CesImageScaling: </b>مقدار این ویژگی باید None/FitToSize باشد.</li>
<li><b>CesShowFilterButton: </b>نمایش/عدم نمایش دکمه filter.</li>
<li><b>CesShowSortButton: </b>نمایش/عدم نمایش دکمه sort.</li>
<li><b>CesShowLoadButton: </b>نمایش/عدم نمایش دکمه load.</li>
<li><b>CesShowNewButton: </b>نمایش/عدم نمایش دکمه new.</li>
<li><b>CesShowEditButton: </b>نمایش/عدم نمایش دکمه edit.</li>
<li><b>CesShowDeleteButton: </b>نمایش/عدم نمایش دکمه delete.</li>
<li><b>CesShowFullScreenButton: </b>نمایش/عدم نمایش دکمه full-screen.</li>
<li><b>CesShowExportButton: </b>نمایش/عدم نمایش دکمه export.</li>
</ul>

<h1 dir="rtl">Events / رویدادها</h1>

<p dir="ltr">
Buttons which have not event, has default behavior. For example, navigation button is used to navigate between rows and full-screen button open grid in a separate and full-screen windows.
</p>
<p>
دکمه هایی که دارای رویداد نیستند دارای رفتار پیش فرض هستند. برای مثال دکمه های بخش Navigaton جهت جابجایی بین ردیف ها استفاده میشود و دکمه FullScreen جدول را در یک پنجره جداگانه و تمام صفحه نمایش میدهد.
</p>

<ul dir="ltr">
<li><b>CesHelpButtonClicked: </b>If user click on help button, this event raises.</li>
<li><b>CesFilterButtonClicked: </b>If user click on filter button, this event raises.</li>
<li><b>CesSortButtonClicked: </b>If user click on sort button, this event raises.</li>
<li><b>CesLoadButtonClicked: </b>If user click on load button, this event raises.</li>
<li><b>CesNewButtonClicked: </b>If user click on new button, this event raises.</li>
<li><b>CesEditButtonClicked: </b>If user click on edit button, this event raises.</li>
<li><b>CesDeleteButtonClicked: </b>If user click on delete button, this event raises.</li>
<li><b>CesExportButtonClicked: </b>If user click on export button, this event raises.</li>
</ul>

<ul>
<li><b>CesHelpButtonClicked: </b>اگر کاربر روی دکمه help کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesFilterButtonClicked: </b>اگر کاربر روی دکمه Filter کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesSortButtonClicked: </b>اگر کاربر روی دکمه Sort کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesLoadButtonClicked: </b>اگر کاربر روی دکمه Load کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesNewButtonClicked: </b>اگر کاربر روی دکمه New کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesEditButtonClicked: </b>اگر کاربر روی دکمه Edit کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesDeleteButtonClicked: </b>اگر کاربر روی دکمه Delete کلیک کند این رویداد اجرا خواهد شد.</li>
<li><b>CesExportButtonClicked: </b>اگر کاربر روی دکمه Export کلیک کند این رویداد اجرا خواهد شد.</li>
</ul>

<h1 dir="rtl">Methods / متدها</h1>

<ul dir="ltr">
<li><b>GoTo: </b>By calling this method and pass row number, you can navigate between rows.</li>
</ul>

<ul>
<li><b>GoTo: </b>با صدا زدن این متد و ارسال شماره ردیف مورد نظر، می توانید بین ردیف ها جابجا شد.</li>
</ul>

<div align="center" >
<p><u>Sample</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/e745c831-7fb8-4ca0-94e6-59345d084264">
</div>