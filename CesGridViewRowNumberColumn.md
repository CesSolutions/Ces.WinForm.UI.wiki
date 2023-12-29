<div dir="rtl">

<h1>Description / توضیح</h1>
<p dir="ltr">"CesRowNumberColumn" class is a column for "DataGgridView" to show row number.</p>
<p>کلاس "CesRowNumberColumn" یک ستون جدید برای "DataGridView" جهت نمایش شماره ردیف می باشد.</p>

<h1 dir="ltr">CesRowNumberColumn</h1>
<p dir="ltr">This column can be added to "DataGridView" programmatically and by wizard in design time.</p>
<p>این ستون هم از طریق کدنویسی و هم از طریق Wizard در زمان طراحی فرم می تواند به گرید اضافه شود.</p>

<ul dir="ltr">
<li><b>CesTrailingZero : </b>You can define length of numbering by adding zero before row number like: 001, 002, 003,...</li>
<li><b>CesRowNumberStartNumber : </b>Set a number to start row numbering from.</li>
<li><b>CesRowNumberIncrementStep : </b>Set a number to increase each row number from "CesRowNumberStartNumber" by this step.</li>
</ul>

<ul>
<li><b>CesTrailingZero : </b>در نمایش شماره ردیف می توان تعیین کرد که برای اعداد کوچکتر تا چند رقم صفر پشت عدد قرار داده شود تا طول تمامی اعداد مربوط به شماره ردیف ها برابر باشد. مقدار پیش فرض 0 می باشد.</li>
<li><b>CesRowNumberStartNumber : </b>می توان تعیین کرد که شماره ردیف از چه عددی شروع شود. مقدار پیش فرض 1 می باشد</li>
<li><b>CesRowNumberIncrementStep : </b>می توان تعیین کرد که شماره ردیف ها چندتا چندتا افزایش یابند. مقدار پیش فرض 1 می باشد.</li>
</ul>

</div>

```csharp
public class CesRowNumberColumn : DataGridViewColumn
{
    public CesRowNumberColumn()
    {
        this.CellTemplate = new CesRowNumberCell();
        this.ReadOnly = true;
        this.DisplayIndex = 0;
        this.Width = 60;
        this.HeaderText = "#";
    }

    public int CesTrailingZero { get; set; }
    public int CesRowNumberStartNumber { get; set; } = 1;
    public int CesRowNumberIncrementStep { get; set; } = 1;
}
```

<div dir="rtl">
<h1>Example / مثال</h1>
</div>

```csharp
var col = new Ces.WinForm.UI.CesGridView.CesRowNumberColumn();
this.dataGridView1.Columns.Add(col);

// Or

var col = new Ces.WinForm.UI.CesGridView.CesRowNumberColumn
{
    CesTrailingZero = 3,
    CesRowNumberStartNumber = 5,
    CesRowNumberIncrementStep = 10,
};

this.dataGridView1.Columns.Add(col);
```

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/221070df-0a80-4cb8-bdfb-d63720b9b435">
</div>