<div dir="rtl">
<h1>ِDescription / توضیح</h1>
<p dir="ltr">Vertical and horizontal scroll bar which allows you customize colors and have custom events.</p>
<p>کنترل های اسکرول عمودی و افقی که امکان تغییر رنگ در بخش های مختلف کنترل وجود دارد ضمن آنکه چهار رویداد دارد که بصورت سفارشی پیاده سازی شده است.</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/221e9224-87d7-4122-89f2-3be6324aa55d" />
</div>

<h1>Properties / ویژگی ها</h1>

<ul dir="ltr">
<li><b>CesValue : </b>Get/Set control value.</li>
<li><b>CesMaxValue : </b>Set maximum value of control.</li>
<li><b>CesMovingStep : </b>Set number to change "CesValue" when user click on arrows or rotate mouse wheel.</li>
<li><b>CesUseScrollValue : </b>If value set to true; "CesScrollValue" raises while user scrolling.</li>
<li><b>CesSliderColor : </b>Set slide color.</li>
<li><b>CesScrollButton : </b>Set arrows color in normal mode.</li>
<li><b>CesScrollButtonMouseOver : </b>Set arrow color when user put mouse on arrows.</li>
<li><b>CesScrollButtonMouseClick : </b>Set arrow color when user click on arrows.</li>
<li><b>CesShowBorder : </b>Show/Hide border.</li>
<li><b>CesBorderColor : </b>Set border color.</li>
</ul>


<ul>
<li><b>CesValue : </b>این ویژگی آخرین مقدار اسکرول را نمایش می دهد. مقدار اسکرول بعد از برداشتن کلیک ماوس بروزرسانی خواهد شد</li>
<li><b>CesMaxValue : </b>تعیین مقدار حداکثر کنترل که باید اسکرول انجام شود.</li>
<li><b>CesMovingStep : </b>مقدار این ویژگی تعیین خواهد کرد که اگر کاربر روی دکمه های کنترل کلیک کرد و یا چرخ ماوس را چرخاند میزان تغییر اسکرول چقدر باشد.</li>
<li><b>CesUseScrollValue : </b>اگر مقدار این متغیر برابر true باشد زمانی که کاربر اسکرول را حرکت بدهد رویداد مربوط به تغییرات لحظه ای اجرا خواهد شد. این ویژگی بصورت پیش فرض غیرفعال می باشد. </li>
<li><b>CesSliderColor : </b>تعیین رنگ لغزنده.</li>
<li><b>CesScrollButton : </b>تعیین رنگ دکمه های اسکرول در حالت عادی.</li>
<li><b>CesScrollButtonMouseOver : </b>تعیین رنگ دکمه های اسکرول زمانی که ماوس روی دکمه قرار گیرد.</li>
<li><b>CesScrollButtonMouseClick : </b>تعیین رنگ دکمه های اسکرول زمانی که ماوس روی دکمه کلیک شود.</li>
<li><b>CesShowBorder : </b>نمایش / عدم نمایش حاشیه.</li>
<li><b>CesBorderColor : </b>تعیین رنگ حاشیه.</li>
</ul>

<h1>Events / رویداد ها</h1>

<ul dir="ltr">
<li><b>CesScrollValueChanged : </b>Raises when user release mouse left click.</li>
<li><b>CesScrollValue : </b>Raises while user scrolling. This event raises when "CesUseScrollValue" property value set to true.</li>
<li><b>CesScrollMinValue : </b>Raises when "CesValue" reaches "CesMinValue" (Zero).</li>
<li><b>CesScrollMaxValue : </b>Raises when "CesValue" reaches "CesMaxValue".</li>
</ul>

<ul>
<li><b>CesScrollValueChanged : </b>زمانی که مقدار اسکرول بروزرسانی شود این رویداد اجرا خواهد شد. زمانی مقدار بروزرسانی خواهد شد که کاربر کلیک ماوس را رها کند.</li>
<li><b>CesScrollValue : </b>این رویداد زمانی که کاربر در حال جابجا کردن لغزنده است اجرا خواهد شد و قبل از بکارگیری این رویداد باید ویژگی CesUseScrollValue برابر true باشد.</li>
<li><b>CesScrollMinValue : </b>اگر مقدار اسکرول به میزان حداقل برسد این رویداد اجرا خواهد شد.</li>
<li><b>CesScrollMaxValue : </b>اگر مقدار اسکرول به میزان حداکثر برسد این رویداد اجرا خواهد شد.</li>
</ul>

</div>