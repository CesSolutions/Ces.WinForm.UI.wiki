<div dir="rtl">
<h1>توضیح</h1>
<p>
کنترل گرید از گرید دات نت ارث بری شده و تمام ویژگی های گرید دات نت را دارا می باشد و تنها دو ویژگی به آن اضافه شده که امکان فیلتر کردن داده های موجود در گرید را امکانپذیر خواهد کرد. البته فیلترینگ رویستون هایی ازنوع Button و Combo اعمال نمی شود.
</p>


<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/f4f1e10d-a12f-4d4c-8ea1-16e2d3d6df8b"/>
</div>

<h1>ویژگی ها</h1>
<ul>
<li><b>CesEnableFiltering: </b>این ویژگی امکان فیلتر کردن و مرتب کردن اطلاعات گرد را فراهم خواهد کرد و می تواند یک از گزینه های لیست شمارشی CesGridFilterActionModeEnum باشد.</li>
<li><b>CesSetAppearance: </b>اگر مقدار این ویژگی برابر true باشد، کنترل ظاهر پیش فرض را تغییر خواهد داد.</li>
<li><b>CesUseDarkHeader: </b>اگر مقدار این ویژگی برابر true باشد، در تنظیم ظاهر کنترل، عنوان ستون و سطر تیره خواهد شد.</li>
<li align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/11ca9a28-bfe6-4ec8-a077-7ec7cf5b58f1" />
</li>
</ul>


<h1>لیست شمارشی CesGridFilterActionModeEnum</h1>
</div>

```csharp
public enum CesGridFilterActionModeEnum
{
    None,
    RightClick,
    LeftClick,
}
```

<div dir="rtl">
<h1>متد CesDataSource</h1>
جهت استفاده از ویژگی فیلترینگ باید اطلاعات لیستی از یک کلاس باشد. در مثال یک نمونه جهت آموزش ارائه شده است.
</div>

```csharp
public class MyData
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public int QTY { get; set; }
    public bool Valid { get; set; }
    public DateTime Done { get; set; }
}

IList<MyData> source = new List<MyData>();
dgv.CesDataSource<MyData>(mainData);
```
<div dir="rtl">
<h1>آیکن ها</h1>
<p>
اگر گزینه CesEnableFiltering فعال باشد آیکن ها نمایش داده خواهند شد ولی اگر مقدار این ویژگی برابر None باشد هیچ آیکنی نمایشداده نخواهد شد.
</p>
<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/b8e76286-496e-49f5-9ce5-4b545e5e7daa" />
</div>
</div>