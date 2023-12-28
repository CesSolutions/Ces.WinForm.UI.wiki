<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
This control is identical to .Net "Label" control but featured with new properties to rotate text and draw underline.
</p>
<p>
این کنترل مشابه کنترل Label در ویندوز می باشد ولی امکان آن را دارد که بتوانید متن را بچرخانید و یک خط زیر آن رسم کنید.
</p>

<div align="center">
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/41078e1a-36b9-49bc-b7aa-76691fd5c63e">
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>CesDegree : </b>Select text rotation. Rotating degree must be 0, 90, 180, 270 which is member of "CesLabelRotationDegreeEnum".</li>
<li><b>CesShowUnderLine : </b>Enable/Disable underline for text.</li>
<li><b>CesUnderlineType : </b>Set underline type. Value type is "DashStyle".</li>
<li><b>CesUnderlineThickness : </b>Define thickness for underline.</li>
<li><b>CesUnderlineColor : </b>Define underline color.</li>
</ul>

<ul>
<li><b>CesDegree :</b> زاویه چرخش متن می تواند یکی از زوایای 0 و 90 و 180 و 270 باشد.</li>
<li><b>CesShowUnderLine :</b> اگر مقدار این ویژگی true باشد زیرخط نمایش داده خواهد شد.</li>
<li><b>CesUnderlineType :</b> نوع خط رسم شده زیر متن.</li>
<li><b>CesUnderlineThickness :</b> ضخامت زیرخط.</li>
<li><b>CesUnderlineColor :</b> رنگ زیرخط.</li>
</ul>
</div>

<h1>CesLabelRotationDegreeEnum</h1>

```csharp
public enum CesLabelRotationDegreeEnum
{
    Rotate0 = 0,
    Rotate90 = 90,
    Rotate180 = 180,
    Rotate270 = 270,
}
```