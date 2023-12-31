<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">Chart control to visualize data in "Area" and "Column" mode.</p>
<p>کنترل چارت امکان نمایش نمودا در دو حالت Area و Column را امکانپذیر می کند.</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/c5feb081-8ee3-4698-aa46-186e65eaeac2">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesChartTitle : </b>Define title for chart.</li>
<li><b>CesChartTitleVisible : </b>Show/Hide chart title.</li>
<li><b>CesLegend : </b>List of legend title.</li>
<li><b>CesLegendVisible : </b>Show/Hide chart legend.</li>
<li><b>CesCategoryVisible : </b>Show/Hide char category as the bottom of chart area.</li>
<li><b>CesCategoryGridLineVisible : </b>Show/Hide grid line in chart area.</li>
<li><b>CesScaleTitle : </b>Define title for chart scale like: Time, %,...</li>
<li><b>CesScaleVisible : </b>Show/Hide chart scale.</li>
<li><b>CesScale : </b>Define scale step.</li>
<li><b>CesTitleHeight : </b>Set chart title height.</li>
<li><b>CesCategoryHeight : </b>Set chart category height.</li>
<li><b>CesScaleWidth : </b>Set width for chart scale.</li>
<li><b>CesLegendWidth : </b>Set width for chart legend.</li>
<li><b>CesScaleIndicatorWidth : </b>Set width for chart indicator next to scale area.</li>
<li><b>CesColumnWidth : </b>Set column width for "ColumnType" chart mode.</li>
<li><b>CesTitleFont : </b>Set font for chart title.</li>
<li><b>CesScaleFont : </b>Set font for chart scale.</li>
<li><b>CesCategoryFont : </b>Set font for chart category.</li>
<li><b>CesLegendFont : </b>Set font for legend.</li>
<li><b>CesErrorFont : </b>Set font for error message on chart.</li>
</ul>

<ul>
<li><b>CesChartTitle : </b>متن عنوان چارت.</li>
<li><b>CesChartTitleVisible : </b>نمایش / عدم نمایش عنوان چارت.</li>
<li><b>CesLegend : </b>فهرست راهنمای چارت.</li>
<li><b>CesLegendVisible : </b>نمایش / عدم نمایش فهرست راهنمای چارت.</li>
<li><b>CesCategoryVisible : </b>نمایش / عدم نمایش گروه بندی در چارت.</li>
<li><b>CesCategoryGridLineVisible : </b>نمایش / عدم نمایش خطوط گروه بندی چارت.</li>
<li><b>CesScaleTitle : </b>تعیین عنوان برای بخش درجه بندی چارت.</li>
<li><b>CesScaleVisible : </b>نمایش / عدم نمایش درجه بندی چارت.</li>
<li><b>CesScale : </b>درجه بندی چارت. این مقدار بصورت پیشفرض بصورت 10تایی افزایش می یابد.</li>
<li><b>CesTitleHeight : </b>تعیین ارتفاع عنوان چارت.</li>
<li><b>CesCategoryHeight : </b>تعیین ارتفاع گروه بندی چارت.</li>
<li><b>CesScaleWidth : </b>تعیین پهنای بخش درجه بندی چارت.</li>
<li><b>CesLegendWidth : </b>تعیین پهنای بخش فهرست راهنمای چارت.</li>
<li><b>CesScaleIndicatorWidth : </b>تعیین پهنای نشانگر بخش درجه بندی چارت.</li>
<li><b>CesColumnWidth : </b>پهنای نمودارهای ستونی</li>
<li><b>CesTitleFont : </b>تعیین فونت عنوان چارت.</li>
<li><b>CesScaleFont : </b>تعیین فونت بخش درجه بندی چارت.</li>
<li><b>CesCategoryFont : </b>تعیین فونت بخش گروه بندی چارت.</li>
<li><b>CesLegendFont : </b>تعیی فونت بخش فهرست راهنمای چارت.</li>
<li><b>CesErrorFont : </b>تعیین فونت جهت نمایش خطا در چارت. این خطا زمانی که در نمایش اطلاعات روی چارت با مشکل موجه شود نمایان میشود.</li>
</ul>

</div>

<h1>CesChartTypeEnum</h1>

```csharp
public enum CesChartTypeEnum
{
    Column,
    Area,
}
```

<h1>CesChartSerie</h1>
<p>To send data via "CesChartData" class you must define a "Serie". Then after define a "Serie" you can assign that to any "CesChartData".</p>
<p dir="rtl">جهت ارسال اطلاعات از طریق کلاس CesChartData باید یک Serie برای آن تعیین کرد. لذا پس از تعیین یک Serie می توان آن را به تمامی CesChartData های مورد نظر تخصیص داده.</p>


```csharp
public class CesChartSerie
{
    public string? Name { get; set; }
    public Color SeriColor { get; set; }
    public Color AreaColor { get; set; }
    public CesChartTypeEnum Type { get; set; } = CesChartTypeEnum.Column;
}
```

<h1>CesChartData</h1>
<p>CesChart has a property named CesData that accept array of CesChartData.</p>
<p dir="rtl">کنترل CesChart یک ویژگی با نام CesData دارد که آرایه ای از CesChartData می باشد.</p>

```csharp
public class CesChartData
{
    public CesChartSerie? Serie { get; set; }
    public string? Category { get; set; }
    public decimal Value { get; set; }
}
```

<h1>GenerateChart</h1>
<p>After setting all properties of control, to refresh all features you must call this method.</p>
<p dir="rtl">پس از تعیین پارامترهای چارت باید متد GenerateChart را به منظور بروزرسانی کنترل چارت صدا بزنیم.</p>

<div dir="rtl">
<h1>Example / مثال</h1>
<p dir="ltr">First of all we must define all series. In following example we defined one "ColumType" and two "AreaType" series.</p>
<p>ابتدا "Serie" های مورد نظر را تعریف میکنیم. در مثال زیر یک "Serie" از نوع "Column" و دو تا از نوع "Area" تعریف کردیه ایم:</p>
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
<h1>Continuing the Example / ادامه مثال</h1>
<p dir"ltr">After defining series, "CesChartData" must be defined.</p>
<p>پس از آنکه Serie ها مشخص شدند باید "CesChartData" را تعریف کنیم.</p>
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
<h1>Continuing the Example / ادامه مثال</h1>
<p dir="ltr">At the end we define a list of "CesChartData" and assign all declared variables in previous step to it. After pass data to "CesData" we call "CenerateChart" method.</p>
<p>در انتها یک لیست از نوع CesChartData تعریف میکنیم و متغیرهای تعریف شده در مرحله قبلی را به آن اضافه میکنیم و پس از آن لیست نهایی را به پارامتر CesData از کنترل چارت تخصیص می دهیم و جهت بروزرسانی چارت متد GenerateChart را صدا می زنیم.</p>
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