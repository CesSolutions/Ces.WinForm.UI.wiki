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

<div dir="rtl">
<h1>مثال</h1>
ابتدا Serie های مورد نظر را تعریف میکنیم. در مثال زیر یک Serie از نوع Column و دو تا از نوع Area تعریف کردیه ایم:
</div>

```csharp
// Chart Series

var serieA = new Ces.WinForm.UI.CesChart.CesChartSerie
{
    Type = Ces.WinForm.UI.CesChart.CesChartTypeEnum.Column,
    Name = "Serie A",
    SeriColor = Color.Red
};

var serieB = new Ces.WinForm.UI.CesChart.CesChartSerie
{
    Type = Ces.WinForm.UI.CesChart.CesChartTypeEnum.Area,
    Name = "Serie B",
    SeriColor = Color.Orange,
    AreaColor = Color.FromArgb(50, Color.Orange)
};

var serieC = new Ces.WinForm.UI.CesChart.CesChartSerie
{
    Type = Ces.WinForm.UI.CesChart.CesChartTypeEnum.Area,
    Name = "Serie C",
    SeriColor = Color.Blue,
    AreaColor = Color.FromArgb(50, Color.Blue)
};
```

<div dir="rtl">
<h1>ادامه مثال</h1>
پس از آنکه Serieها مشخص شدند باید ChartData را تعریف کنیم.
</div>

```csharp
//Chart Data

var chartDataB1 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieB,
    Category = "Category 3",
    Value = 10
};
var chartDataB2 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieB,
    Category = "Category 1",
    Value = 25
};
var chartDataB3 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieB,
    Category = "Category 5",
    Value = 60
};


var chartDataC1 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieC,
    Category = "Category 1",
    Value = 75
};
var chartDataC2 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieC,
    Category = "Category 2",
    Value = 20
};
var chartDataC3 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieC,
    Category = "Category 4",
    Value = 80
};
var chartDataC4 = new Ces.WinForm.UI.CesChart.CesChartData
{
    Serie = serieC,
    Category = "Category 5",
    Value = 35
};
```

<div dir="rtl">
<h1>ادامه مثال</h1>
در انتها یک لیست از نوع CesChartData تعریف میکنیم و متغیرهای تعریف شده در مرحله قبلی را به آن اضافه میکنیم و پس از آن لیست نهایی را به پارامتر CesData از کنترل چارت تخصیص می دهیم و جهت بروزرسانی چارت متد GenerateChart را صدا می زنیم.
</div>

```csharp
var listOfData = new List<Ces.WinForm.UI.CesChart.CesChartData>();

listOfData.Add(chartDataA1);
listOfData.Add(chartDataA2);
listOfData.Add(chartDataA3);
listOfData.Add(chartDataA4);
listOfData.Add(chartDataA5);
listOfData.Add(chartDataB1);
listOfData.Add(chartDataB2);
listOfData.Add(chartDataB3);
listOfData.Add(chartDataC1);
listOfData.Add(chartDataC2);
listOfData.Add(chartDataC3);
listOfData.Add(chartDataC4);

cesChart1.CesData = listOfData;
cesChart1.GenerateChart();
```