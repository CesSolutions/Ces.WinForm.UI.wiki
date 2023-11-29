<div dir="rtl">
<h1>توضیح</h1>
کنترل چارت امکان نمایش نمودا در دو حالت Area و Column را امکانپذیر می کند.

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c5feb081-8ee3-4698-aa46-186e65eaeac2">
</div>

<h1>ویژگی ها</h1>
<ul>
<li><b>:CesChartTitle: </b>متن عنوان چارت.</li>
<li><b>:CesChartTitleVisible: نمایش / عدم نمایش عنوان چارت.</b></li>
<li><b>:CesLegend: فهرست لیست راهنمای چارت.</b></li>
<li><b>:CesLegendVisible: </b>نمایش / عدم نمایش فهرست راهنمای چارت.</li>
<li><b>:CesCategoryVisible: نمایش / عدم نمایش گروه بندی در چارت.</b></li>
<li><b>:CesCategoryGridLineVisible: </b>نمایش / عدم نمایش خطوط گروه بندی چارت.</li>
<li><b>:CesScaleTitle: </b>تعیین عنوان برای بخش درجه بندی چارت.</li>
<li><b>:CesScaleVisible: </b>نمایش / عدم نمایش درجه بندی چارت.</li>
<li><b>:CesScale: </b>درجه بندی چارت. این مقدار بصورت پیشفرض بصورت 10تایی افزایش می یابد.</li>
<li><b>:CesTitleHeight: </b>تعیین ارتفاع عنوان چارت.</li>
<li><b>:CesCategoryHeight: </b>تعیین ارتفاع گروه بندی چارت.</li>
<li><b>:CesScaleWidth: </b>تعیین پهنای بخش درجه بندی چارت.</li>
<li><b>:CesLegendWidth: </b>تعیین پهنای بخش فهرست راهنمای چارت.</li>
<li><b>:CesScaleIndicatorWidth: </b>تعیین پهنای نشانگر بخش درجه بندی چارت.</li>
<li><b>:CesColumnWidth: </b>پهنای نمودارهای ستونی</li>
<li><b>:CesTitleFont: </b>تعیین فونت عنوان چارت.</li>
<li><b>:CesScaleFont: </b>تعیین فونت بخش درجه بندی چارت.</li>
<li><b>:CesCategoryFont: </b>تعیین فونت بخش گروه بندی چارت.</li>
<li><b>:CesLegendFont: </b>تعیی فونت بخش فهرست راهنمای چارت.</li>
<li><b>:CesErrorFont: </b>تعیین فونت جهت نمایش خطا در چارت. این خطا زمانی که در نمایش اطلاعات روی چارت با مشکل موجه شود نمایان میشود.</li>
</ul>

<h1>لیست شمارشی CesChartTypeEnum</h1>
</div>

```csharp
    public enum CesChartTypeEnum
    {
        Column,
        Area,
    }
```

<div dir="rtl">
<h1>کلاس CesChartSerie</h1>
جهت ارسال اطلاعات از طرریق کلاس CesChartData باید یک Serie برای آن تعیین کرد. لذا پس از تعیین یک Serie می توان آن را به تمامی ChartDataهای مورد نظر تخصیص داد.
</div>

```csharp
    public class CesChartSerie
    {
        public string? Name { get; set; }
        public Color SeriColor { get; set; }
        public Color AreaColor { get; set; }
        public CesChartTypeEnum Type { get; set; } = CesChartTypeEnum.Column;
    }
```

<div dir="rtl">
<h1>کلاس CesChartData</h1>
کنترل CesChart یک ویژگی با نام CesData دارد که آرایه ای از CesChartData می باشد.
</div>

```csharp
    public class CesChartData
    {
        public CesChartSerie? Serie { get; set; }
        public string? Category { get; set; }
        public decimal Value { get; set; }
    }
```

<div dir="rtl">
<h1>متد GenerateChart</h1>
پس از تعیین پارامترهای چارت باید متد GenerateChart را به منظور بروز رسانی کنترل چارت صدا بزنیم.
</div>