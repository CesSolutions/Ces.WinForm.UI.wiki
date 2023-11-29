<div dir="rtl">
<h1>توضیح</h1>
<p>
گیج مدرج جهت نمایش یک مقدار برحسب درصد و یا مقداری از یک بازه عددی. امان ثبت تغییرات مقدار و همچنین تعیین رنگ برای دامنه مختلف اعداد. یکی از ویژگی های جالب این کنترل ثبت سوابق تغییرات می باشد که در انتها می توانید لیست آن را از کنترل دریافت نمایید و یا آن را پاک کنید.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/e2ce0ee0-18b7-42c4-a5ea-1f766099e442">
</div>

<h1>ویژگی ها</h1>
<ul>
<li><b>CesGaugeRecord: </b>اگر مقدار این متغیر برابر true باشد، هر زمان که مقدار گیج تغییر کند، کنترل یک لیست از تغییرات را نگهداری خواهد کرد.</li>
<li><b>CesGaugeSegments: </b>این متغیر یک لیست از کلاس نوع CesGaugeOption دریافت می کند که به کاربر امکان میدهد تا بتواند دامنه اعداد را رنگ بندی کند.</li>
<li><b>CesBackgroundColor: </b>رنگ پس زمینه.</li>
<li><b>CesIndicatorType: </b>تعیین نوع عقربه که باید یکی از انواع لیست شمارشی CesGaugeIndicatorTypeEnum باشد.</li>
<li>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c81fc4da-3355-4ec6-97f7-ecb1be1181aa">
</li>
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


<div dir="rtl">
<h1>لیست شمارشی CesGaugeIndicatorTypeEnum</h1>
</div>

```csharp
    public enum CesGaugeIndicatorTypeEnum
    {
        Type1,
        Type2,
        Type3,
    }
```
<div dir="rtl">
<h1>لیست شمارشی CesGaugeImageLocationEnum</h1>
</div>

```csharp
    public enum CesGaugeImageLocationEnum
    {
        Top,
        Bottom,
        Left,
        Right,
    }
```
<div dir="rtl">
<h1>کلاس CesGaugeOptions</h1>
<p>
این کلاس جهت ایجاد یک لیست از دامنه اعداد استفاده خواهد شد و نتیجه باید در CesGaugeSegment ذخیره شود.
</p>
</div>

```csharp
    public class CesGaugeOptions
    {
        public Color SegmentColor { get; set; } = Color.Gray;
        public float Percent { get; set; } = 100;
        public string? Title { get; set; }
    }
```

<div dir="rtl">
<h1>کلاس CesGaugeRecord</h1>
<p>
این کلاس جهت ذخیره تغییرات گیج استفاده خواهد شد و نتیجه در یک لیست private نگهداری خواهد شد و کاربر از طریق متد CesGetRecord می تواند آن را دریافت کند.
</p>
</div>

```csharp
    public class CesGaugeRecord
    {
        public DateTime RecordDateTime { get; set; }
        public float RecordValue { get; set; }
    }
```

<div dir="rtl">
<h1>متدها</h1>
<ul>
<li><b>CesGetRecordList: </b>این متد یک لیست از تغییرات گیج را بر می گرداند.</li>
<li><b>CesClearRecordList: </b>این متد لیست داده های ذخیره شده در کنترل را پاک خواهد کرد.</li>
</ul>
</div>

<div dir="rtl">
<h1>مثال</h1>
<p>
در نمونه زیر چگونگی تقسیم بندی اعداد و تعیین رنگ برای هر بخش نشان داده شده است:
</p>
</div>

```csharp
cesGauge1.CesGaugeSegments = new List<Ces.WinForm.UI.CesGauge.CesGaugeOptions>()
{
    new Ces.WinForm.UI.CesGauge.CesGaugeOptions{Percent = 15,SegmentColor = Color.PaleGreen},
    new Ces.WinForm.UI.CesGauge.CesGaugeOptions{Percent = 35,SegmentColor = Color.Khaki},
    new Ces.WinForm.UI.CesGauge.CesGaugeOptions{Percent = 50,SegmentColor = Color.LightBlue},
};
```
