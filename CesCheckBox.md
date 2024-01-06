<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">It is possible to set null value for CesCheckBox. This check box provide various type of shape for control state.</p>
<p>
کنترل چک باکس که تخصیص مقدار null نیز امکانپذیر می باشد. با استفاده از این کنترل می توانید نوع های مختلفی از چک باکس در اختیار کاربر قرار دهید.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/a0d6c0c9-7560-4127-b64e-f172f00ed17c">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesSize: </b>Value must be selected from "CesCheckBoxSizeEnum".</li>
<li><b>CesType: </b>Value must be selected from "CesCheckBoxTypeEnum".</li>
<li><b>CesAllowNullValue: </b>If value set to true, control provides "TriState" for control otherwise true/false is available.</li>
<li><b>CesCheck: </b>Get/Set value.</li>
<li><b>CesText: </b>Text to display next to control.</li>
</ul>

<ul>
<li><b>CesSize: </b>مقدار این ویژگی می تواند یکی از مقادیر لیست شمارشی CesCheckBoxSizeEnum باشد.</li>
<li><b>CesType: </b>مقدار این متغیر می تواند یکی از مقادیر لیست شمارشی CesCheckBoxTypeEnum باشد.</li>
<li><b>CesAllowNullValue: </b>اگر مقدار این ویژگی برابر true باشد CesCheckBox می تواند مقدار null را بپذیرد.</li>
<li><b>CesCheck: </b>مقدار متغیر در این ویژگی ذخیره می شود.</li>
<li><b>CesText: </b>متن کنترل.</li>
</ul>

</div>

<h1 dir="rtl">Events / رویدادها</h1>
<ul>
<li><b>CesCheckBoxValueChanged : </b>Raises when user change state of control.</li>
</ul>

<ul dir="rtl">
<li><b>CesCheckBoxValueChanged : </b>زمانی که کاربر وضعیت کنترل را تغییر بدهد این رویداد اجرا خواهد شد.</li>
</ul>

<h1>CesCheckBoxSizeEnum</h1>

```csharp
public enum CesCheckBoxSizeEnum
{
    Small,
    Medium,
    Large,
}
```

<h1>CesCheckBoxTypeEnum</h1>

```csharp
public enum CesCheckBoxTypeEnum
{
    TypeA,
    TypeB,
    TypeC,
    TypeD,
    TypeE,
    TypeF,
    TypeG,
}
```
