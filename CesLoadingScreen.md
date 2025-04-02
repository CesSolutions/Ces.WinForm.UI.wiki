<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">
"CesLoadingScreen" locate in front of control or container to show user that current operation is running and must wait.
</p>
<p>
این کنترل در جلوی یک کنترل دیگر و یا نگهدارنده کنترل‌ها قرار می‌گیرد تا به کاربر اعلام کند که عملیات در حال انجام است و باید صبر کند
</p>

<div align="center">
<img src="https://github.com/user-attachments/assets/98abd770-a370-4287-84aa-973e6dead285">
</div>

<ul dir="ltr">
<li><b>CesTitle : </b>Default title is "Loading..." and user can define his own title.</li>
</ul>

<ul>
<li><b>CesTitle : </b>عنوان پیش‌فرض Loading... است و کاربر می‌تواند عنوان دلخواه خود را تعیین کند</li>
</ul>

<h1 dir="rtl">Methods / متدها</h1>

<ul dir="ltr">
<li><b>Create: </b>If you call this static method, new loading screen appear and method return an "Form" as result that end developer can dispose loading screen after operation ended. This method has two parameters:
<ul>
<li><b>control: </b>Loading screen will appear in front of this control. The control can be a form as well</li>
<li><b>coverParentContainer: </b>Cover all area of parent control (container) in which current control exist</li>
</ul>
</li>

<li><b>Dispose: </b>Dispose loading screen.</li>
</ul>

<ul>
<li><b>Create: </b>آگر این متد استاتیک را اجرا کنید یک صفحه loading ظاهر می شود و این متد یک مقدار از نوع Form برمیگرداند که در انتها عملیات می‌توانید آن را Dispose کنید.</li>
<ul>
<li><b>control: </b>صفحه Loading در مقابل این کنترل ظاهر خواهد شد. کنترلی که معرفی می‌کنید می تواند یک فرم نیز باشد</li>
<li><b>coverParentContainer: </b>صفحه Loading تمام ناحیه کنترلی والد که کنترل جاری در آن وجود دارد را می پوشاند</li>
</ul>
<li><b>Dispose: </b>فرم Loading را Dispose خواهد کرد</li>
</ul>

<h1 dir="rtl">Example / مثال</h1>

<div dir="ltr">

```csharp    
var loading = Ces.WinForm.UI.CesLoadingScreen.Create(this);
//await MyMethodAsync();
loading.Dispose();
```