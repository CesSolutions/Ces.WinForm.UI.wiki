<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
This control shows value in percentage or a number in range. It is possible to keep record of changes and define different color for various range of number.
</p>
<p>
گیج جهت نمایش یک مقدار برحسب درصد و یا مقداری از یک بازه عددی. امکان ثبت تغییرات مقدار و همچنین تعیین رنگ برای دامنه مختلف اعداد.
</p>

<div align="center">
<p><u>Gauge With Icon</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/e2ce0ee0-18b7-42c4-a5ea-1f766099e442">
<p><u>Indicator Types</u></p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c81fc4da-3355-4ec6-97f7-ecb1be1181aa">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesGaugeRecord : </b>If set value to true, when gauge value changes, control keep record of changes.</li>
<li><b>CesGaugeSegments : </b>This property get list of "CesGaugeOption" to configure segments.</li>
<li><b>CesBackgroundColor : </b>Set background color.</li>
<li><b>CesIndicatorType : </b>Value must be selected from "CesGaugeIndicatorTypeEnum".</li>
<li><b>CesIndicatorColor : </b>Set indicator color.</li>
<li><b>CesIndicatorOffset : </b>Set indicator offset. This offset is distance between indicator tip and gauge.</li>
<li><b>CesArcThickness : </b>Set thickness of gauge.</li>
<li><b>CesGaugeArcColor : </b>Set gauge initial color.</li>
<li><b>CesShowSegmentSeparator : </b>Show/Hide small lines to separate segments.</li>
<li><b>CesSegmentSeparatorColor : </b>Set separation line of segments.</li>
<li><b>CesBigDiameter : </b>Set diameter of rotating point of indicator.</li>
<li><b>CesSmallDiameter : </b>Set diameter of tip of indicator.</li>
<li><b>CesValue : </b>Value of control. According to "CesRangeMode" the value can be a range number of percent.</li>
<li><b>CesRangeMode : </b>If value set to true, indicator shows actual number in range otherwise indicator show percentage.</li>
<li><b>CesMinValue : </b>Set minimum value of control.</li>
<li><b>CesMaxValue : </b>Set maximum value of control.</li>
<li><b>CesShowIndicatorLine : </b>Show/Hide separation line of numbers.</li>
<li><b>CesIndicatorMajorNumber : </b>Show/Hide major separation line.</li>
<li><b>CesIndicatorMinorNumber : </b>Show/Hide minor separation line.</li>
<li><b>CesIndicatorLineOffset : </b>Set offset for separation line.</li>
<li><b>CesIndicatorLineColor : </b>Set color for separation line.</li>
<li><b>CesShowIndicatorLineValue : </b>Show/Hide value on each separation line.</li>
<li><b>CesIndicatorLineValueColor : </b>Set color for value on separation line.</li>
<li><b>CesIndicatorLineValueFont : </b>Set font for value of separation line.</li>
<li><b>CesValueFont : </b>Set font for control value.</li>
<li><b>CesValueColor : </b>Set color for control value.</li>
<li><b>CesShowValue : </b>Show/Hide control value.</li>
<li><b>CesValuePrefix : </b>Define string value to show before control value.</li>
<li><b>CesValueSuffix : </b>Define string value to show after control value.</li>
<li><b>CesTitle : </b>Define string value as title to show in control.</li>
<li><b>CesShowTitle : </b>Show/Hide title</li>
<li><b>CesTitleFont : </b>Set title font.</li>
<li><b>CesTitleColor : </b>Set title color.</li>
<li><b>CesImage : </b>Select an image to shoe inside the control.</li>
<li><b>CesShowImage : </b>Show/Hide image inside control.</li>
<li><b>CesImageLocation : </b>Set image location.</li>
</ul>

<ul>
<li><b>CesGaugeRecord: </b>اگر مقدار این متغیر برابر true باشد، هر زمان که مقدار گیج تغییر کند، کنترل یک لیست از تغییرات را نگهداری خواهد کرد.</li>
<li><b>CesGaugeSegments: </b>این متغیر یک لیست از کلاس نوع CesGaugeOption دریافت می کند که به کاربر امکان میدهد تا بتواند دامنه اعداد را رنگ بندی کند.</li>
<li><b>CesBackgroundColor: </b>رنگ پس زمینه.</li>
<li><b>CesIndicatorType: </b>تعیین نوع عقربه که باید یکی از انواع لیست شمارشی CesGaugeIndicatorTypeEnum باشد.</li>
<li><b>CesIndicatorColor: </b>رنگ عقربه.</li>
<li><b>CesIndicatorOffset: </b>تعیین میزان فاصله نوک عقربه با خطوط درجه بندی گیج.</li>
<li><b>CesArcThickness: </b>ضخامت دایره پگیج.</li>
<li><b>CesGaugeArcColor: </b>تعیین رنگ اولیه برای دامنه عددی گیچ. اگر کاربر CesgaugeSegment را مقدار دهی نکرده باشد، بصورت پیش فرض با یک رنگ نمایش داده خواهد شد.</li>
<li><b>CesShowSegmentSeparator: </b>نمایش خط جدا کننده بین عناصر رنگ بندی شده گیج.</li>
<li><b>CesSegmentSeparatorColor: </b>تعیین رنگ جدا کننده عناصر گیج.</li>
<li><b>CesBigDiameter: </b>قطر بخش انتهایی عقربه.</li>
<li><b>CesSmallDiameter: </b>قطر دایره نوک عقربه.</li>
<li><b>CesValue: </b>مقدای که باید گیج نمایش بدهد. این مقدار با توجه به مقدار CesRangeMode می تواند برحسب درصد و یا دامنه ای از اعداد باشد.</li>
<li><b>CesRangeMode: </b>اگر مقدار این ویژگی برابر true باشد، کاربر باید دامنه حداقل و حداکثر برای گیج تعریف کند و دیگر مبنای نمایش درصد نخواهد بود.</li>
<li><b>CesMinValue: </b>حداقل مقدار در نمایش دامنه اعداد.</li>
<li><b>CesMaxValue: </b>حداکثر مقدار در نمایش دامنه اعداد.</li>
<li><b>CesShowIndicatorLine: </b>امکان نمایش خطوط درجه بندی.</li>
<li><b>CesIndicatorMajorNumber: </b>تعداد تقسیم بندی صفحه گیج با خطوط بزرگ.</li>
<li><b>CesIndicatorMinorNumber: </b>تعداد تقسیم بندی بین هر تقسیم بندی بزرگ.</li>
<li><b>CesIndicatorLineOffset: </b>تعیین میزان فاصله خطوط درجه بندی از دایره بیرونی گیج.</li>
<li><b>CesIndicatorLineColor: </b>رنگ برای خطوط درجه بندی.</li>
<li><b>CesShowIndicatorLineValue: </b>نمایش مقدار در کنار خطوط درجه بندی بزرگ.</li>
<li><b>CesIndicatorLineValueColor: </b>رنگ خطوط درجه بندی گیج.</li>
<li><b>CesIndicatorLineValueFont: </b>فونت جهت نمایش مقدار درجه بندی.</li>
<li><b>CesValueFont: </b>فونت جهت نمایش مقدار.</li>
<li><b>CesValueColor: </b>رنگ جهت نمایش مقدار زیر عقربه.</li>
<li><b>CesShowValue: </b>نمایش مقدار جاری در زیر عقربه.</li>
<li><b>CesValuePrefix: </b>تعیین پیشوند جهت نمایش به هماره مقدار جاری.</li>
<li><b>CesValueSuffix: </b>تعیین پسوند جهت نمایش به هماره مقدار جاری.</li>
<li><b>CesTitle: </b>متن عنوان.</li>
<li><b>CesShowTitle: </b>نمایش عنوان.</li>
<li><b>CesTitleFont: </b>فونت عنوان.</li>
<li><b>CesTitleColor: </b>رنگ عنوان.</li>
<li><b>CesImage: </b>انتخاب تصویر جهت نمایش در صفحه گیج.</li>
<li><b>CesShowImage: </b>نمایش تصویر در گیج.</li>
<li><b>CesImageLocation: </b>موقعیت تصویر در گیج که می تاند یکی از مقادیر CesGaugeImageLocationEnum باشد.</li>
</ul>
</div>

<h1>CesGaugeIndicatorTypeEnum</h1>

```csharp
public enum CesGaugeIndicatorTypeEnum
{
    Type1,
    Type2,
    Type3,
}
```

<h1>CesGaugeImageLocationEnum</h1>

```csharp
public enum CesGaugeImageLocationEnum
{
    Top,
    Bottom,
    Left,
    Right,
}
```

<h1>CesGaugeOptions</h1>
<p>For separating gauge and define colored segments, a list of CesGaugeOptions must be assign to CesGaugeSegments property.</p>
<p dir="rtl">جهت تقسیم بندی گیج و تعیین قسمت های رنگی، باید یک لیست از CesGaugeOptions به ویژگی CesGaugeSegments تخصیص دهیم.</p>

```csharp
public class CesGaugeOptions
{
    public Color SegmentColor { get; set; } = Color.Gray;
    public float Percent { get; set; } = 100;
    public string? Title { get; set; }
}
```


<h1>CesGaugeRecord</h1>
<p>This class is a structure for recording gauge changes and result will be recorded in pricate variable and user can get history by calling "CesGetRecordList" method.</p>
<p dir="rtl">
این کلاس جهت ذخیره تغییرات گیج استفاده خواهد شد و نتیجه در یک لیست private نگهداری خواهد شد و کاربر از طریق متد "CesGetRecordList" می تواند آن را دریافت کند.
</p>


```csharp
public class CesGaugeRecord
{
    public DateTime RecordDateTime { get; set; }
    public float RecordValue { get; set; }
}
```

<h1 dir="rtl">Methods / متدها</h1>

<ul dir="ltr">
<li><b>CesGetRecordList : </b>Return list of "CesGaugeRecord".</li>
<li><b>CesClearRecordList : </b>Clear recorded history of control.</li>
</ul>

<ul dir="rtl">
<li><b>CesGetRecordList: </b>این متد یک لیست از تغییرات گیج را بر می گرداند.</li>
<li><b>CesClearRecordList: </b>این متد لیست داده های ذخیره شده در کنترل را پاک خواهد کرد.</li>
</ul>


<h1 dir="rtl">Example / مثال</h1>
<p dir="ltr">Folowing example shows how you can set different color for gauge segments:</p>
<p dir="rtl">در نمونه زیر چگونگی تقسیم بندی اعداد و تعیین رنگ برای هر بخش نشان داده شده است:</p>

```csharp
cesGauge1.CesGaugeSegments = new List<Ces.WinForm.UI.CesGauge.CesGaugeOptions>()
{
    new Ces.WinForm.UI.CesGauge.CesGaugeOptions{Percent = 15, SegmentColor = Color.PaleGreen},
    new Ces.WinForm.UI.CesGauge.CesGaugeOptions{Percent = 35, SegmentColor = Color.Khaki},
    new Ces.WinForm.UI.CesGauge.CesGaugeOptions{Percent = 50, SegmentColor = Color.LightBlue},
};
```
