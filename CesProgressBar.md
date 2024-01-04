<div dir="rtl">

<h1>Description / توضیح</h1>
<p dir="ltr">To show progress of any operation you can two types of progress bar as follow:</p>
<ul dir="ltr">
<li><b>CesLinearProgressBar : </b>Show progress bar in horizontal mode.</li>
<li><b>CesCircularProgressBar : </b>Show progress bar in vertical mode.</li> 
</ul>

<p>جهت نمایش میزان پیشرفت عملیات استفاد همی شود و در دو نوع است که در ToolBox دو کنترل با نام های زیر وجود دارد:</p>
<ul>
<li><b>CesLinearProgressBar : </b>نمایش نوار پیشرفت بصورت افقی.</li>
<li><b>CesCircularProgressBar : </b>نمایش نوار پیشرفت بصورت دایره ای.</li> 
</ul>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/fd89f5e9-92f1-474a-87f4-497966d34bb8">
</div>

<h1>Common Properties / ویژگی ها مشترک</h1>
<ul dir="ltr">
<li><b>CesProgressValue : </b>Get/Set progress value.</li>
<li><b>CesTotalValue : </b>You must define total value to allow control to calculate percentage.</li>
<li><b>CesCurrentValue : </b>Set current value. Control calculates percentage.</li>
<li><b>CesBackColor : </b>Set color for background.</li>
<li><b>CesBarColor : </b>Set color for progress bar.</li>
<li><b>CesProgressPrecision : </b>Set precision for value of control for floating number.</li>
<li><b>CesShowProgress : </b>Show/Hide progress value.</li>
</ul>

<ul>
<li><b>CesProgressValue : </b>این ویژگی ReadOnly می باشد و مقدار پیشرفت را برحسب درصد نمایش می دهد.</li>
<li><b>CesTotalValue : </b>مقدار کل عملیات که بصورت پیش فرض 100 می باشد.</li>
<li><b>CesCurrentValue : </b>مقدار جاری عملیات انجام شده که بصورت پیش فرض 60 می باشد.</li>
<li><b>CesBackColor : </b>رنگ پس زمینه.</li>
<li><b>CesBarColor : </b>رنگ قسمتی که به تناسب پیشرفت کار تکمیل می شود.</li>
<li><b>CesProgressPrecision : </b>تعیین تعداد ارقام اعشار در نمایش درصد پیشرفت کار.</li>
<li><b>CesShowProgress : </b>اگر مقدار این ویژگی true باشد درصد پیشرفت نمایش داده خواهد شد.</li>
</ul>

<h1>CesLinearProgressBar Properties / ویژگی های CesLinearProgressBar</h1>
<ul dir="ltr">
<li><b>CesProgressLocation : </b>Enables you to show progress value in three locations.</li>
</ul>

<ul>
<li><b>CesProgressLocation : </b>تعیین موقعیت نمایش درصد پیشرفت که می تواند یکی از گزینه های Left, Right و Center باشد.</li>
</ul>

<h1>CesCircularProgressBar Properties / ویژگی های CesCircularProgressBar</h1>
<ul dir="ltr">
<li><b>CesBarThickness: </b>Set thickness for circular line of progress bar.</li>
<li><b>CesBarUnfilledColor : </b>Set color for unfilled section of control. This section is part of progress bar line in which progress value has not reached yet.</li>
</ul>

<ul>
<li><b>CesBarThickness: </b>ضخامت خط دایره ای شکلی که مقدار پیشرفت را نمایش می دهد.</li>
<li><b>CesBarUnfilledColor : </b>رنگ بخشی از کنترل که هنوز نوار پیشرفت وارد آن ناحیه نشده است.</li>
</ul>
</div>