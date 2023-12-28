<div dir="rtl">
<h1>Description / توضیح</h1>
<p dir="ltr">Show notification as strip or box model to desired position on screen.</p>
<p>این کنترل جهت نمایش اعلان به کاربر در حالت ها و موقعیت های مختلف می تواند استفاده شود.</p>

<div align="center">
<p>NotificationBox</p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/b6d12e30-3898-4f19-b463-fe9ba71a7b12" />

<p>NotificationStrip</p>
<img src="https://github.com/CesSolutions/Ces.WinForm.UI/assets/74654532/8cb507da-068b-4419-8aed-f11b46b72b2b" />
</div>

<h1>Properties / ویژگی ها</h1>
<ul dir="ltr">
<li><b>Id : </b>User can assign unique Id for each notification and this value must be GUID type.</li>
<li><b>IssueDateTime : </b>Set date and time of notification.</li>
<li><b>Duration : </b>Set duration of notification in seconds. After this time notification will close automatically.</li>
<li><b>Title : </b>Text of title.</li>
<li><b>Message : </b>Text of notification.</li>
<li><b>Icon : </b>Value must be selected from "CesNotificationIconEnum".</li>
<li><b>Position : </b>Value must be selected from "CesNotificationPositionEnum".</li>
<li><b>BackColor : </b>Set notification background color.</li>
<li><b>ShowTitleBar : </b>Enable/Disable title bar at the top of notification.</li>
<li><b>ShowExitButton : </b>Enable/Disable exit button to give access to user to close notification.</li>
<li><b>ShowStatusBar : </b>Enable/Disable status bar at the bottom of notification.</li>
<li><b>ShowIssueDateTime : </b>Enable/Disable issue date and time of notification.</li>
<li><b>ShowRemained : </b>Enable/Disable remained time for auto close feature.</li>
<li><b>ShowIcon : </b>Enable/Disable icon on the notification area.</li>
<li><b>Size : </b>User can define new size to show notification (Will be obsolete in next update.)</li>
<li><b>Type : </b>Value must be selected from "CesNotificationTypeEnum".</li>
<li><b>ShowStripBottom : </b>If set property value to true, notification strip show at the bottom of screen otherwise, at top of screen.</li>
<li><b>Opacity : </b>Set notification opacity.</li>
</ul>

<ul>
<li><b>Id : </b>می توان برای هر اعلام یک کد منحصر بفرد از نوع GUID تخصیص داد.</li>
<li><b>IssueDateTime : </b>دریج نمایش زمان صدور اعلان.</li>
<li><b>Duration : </b>تعیین مدتی زمان نمایش اعلان برحسب ثانیه که پس از آن اعلان بصورت خودکار بسته خواهد شد.</li>
<li><b>Title : </b>تعیین متن عنوان برای اعلان نوع CesNotificationBox. در نوع CesNotificationStrip عنوان نمایش داده نخواهد شد.</li>
<li><b>Message : </b>متن اعلان.</li>
<li><b>Icon : </b>تعیین آیکن برای اعلان. آیکن باید یکی از اعضای لیست شمارشی CesNotificationIconEnum باشد.</li>
<li><b>Position : </b>تعیین موقعیت جهت نمایش اعلان در مانیتور که باید یکی از اعضای لیست شمارشی CesNotificationPositionEnum باشد.</li>
<li><b>BackColor : </b>تعیین رنگ پس زمینه.</li>
<li><b>ShowTitleBar : </b>نمایش / عدم نمایش عنوان در CesNotificationBox.</li>
<li><b>ShowExitButton : </b>نمایش / عدم نمایش دکمه خروج در کادر اعلان.</li>
<li><b>ShowStatusBar : </b>نمایش / عدم نمایش نوار وضعیت در اعلان نوع CesNotificationBox.</li>
<li><b>ShowIssueDateTime : </b>نمایش / عدم نمایش زمان صدور اعلان.</li>
<li><b>ShowRemained : </b>نمایش / عدم نمایش زمان باقیمانده جهت بستن خودکار کادر اعلان.</li>
<li><b>ShowIcon : </b>نمایش / عدم نمایش آیکن در کادر اعلان.</li>
<li><b>Size : </b>تعیین سایز کادر اعلان.</li>
<li><b>Type : </b>تعیین نوع کادر اعلان که باید یکی از اعضای لیست شمارشی CesNotificationTypeEnum باشد.</li>
<li><b>ShowStripBottom : </b>اگر نوع اعلان CesNotificationzStrip باشد می توان تعیین کرد که نوار اعلان در پایین مانیتور و یا در بالا نمایش داده شود. اگر مقدار این ویژگی برابر true باشد نوار اعلان در پایین مانیتتور نمایش داده خواهد شد.</li>
<li><b>Opacity : </b>مقدار این پارامتر باید یبن 0 تا 1 باشد و میزان شفافیت کادر اعلان را مشخص می کند.</li>
</ul>

</div>

<h1>CesNotificationPositionEnum</h1>

```csharp
public class CesNotificationOptions
{
    public CesNotificationOptions(CesNotificationOptions? options = null)
    {
        Id = Guid.NewGuid();

        if (options is null)
        {
            IssueDateTime = DateTime.Now;
            Duration = 5;
            Icon = CesNotificationIconEnum.None;
            Position = CesNotificationPositionEnum.BottomRight;
            BackColor = Color.BlueViolet;
            ShowTitleBar = true;
            ShowExitButton = true;
            ShowStatusBar = false;
            ShowIssueDateTime = true;
            ShowRemained = true;
            ShowIcon = true;
            Type = CesNotificationTypeEnum.NotificationBox;
            ShowStripBottom = true;
            Opacity = 1;
        }
    }

    public System.Guid Id { get; set; }
    public DateTime IssueDateTime { get; set; }
    public int Duration { get; set; } // in second
    public string? Title { get; set; }
    public string? Message { get; set; }
    public CesNotificationIconEnum Icon { get; set; }
    public CesNotificationPositionEnum Position { get; set; }
    public Color BackColor { get; set; }
    public bool ShowTitleBar { get; set; }
    public bool ShowExitButton { get; set; }
    public bool ShowStatusBar { get; set; }
    public bool ShowIssueDateTime { get; set; }
    public bool ShowRemained { get; set; }
    public bool ShowIcon { get; set; }
    public Size? Size { get; set; }
    public CesNotificationTypeEnum Type { get; set; }
    public bool ShowStripBottom { get; set; }
    public double Opacity { get; set; }
    internal Point? BlankLocation { get; set; }
    internal int Order { get; set; }

    public delegate void CesNotificationOnExitEventHandler();
    public CesNotificationOnExitDelegate CesNotificationOnExit;
}
```

<h1>CesNotificationPositionEnum</h1>

```csharp
public enum CesNotificationPositionEnum
{
    TopLeft,
    TopCenter,
    TopRight,
    BottomLeft,
    BottomCenter,
    BottomRight,
    ScreenCenter,
}
```

<h1>CesNotificationIconEnum</h1>

```csharp
public enum CesNotificationIconEnum
{
    None,
    NotificationCheck,
    NotificationEmail,
    NotificationInformation,
    NotificationQuestion,
    NotificationSecurity,
    NotificationSettings,
    NotificationUser,
    NotificationWarning,
    NotificationWeb,
}
```

<h1>CesNotificationTypeEnum</h1>

```csharp
public enum CesNotificationTypeEnum
{
    NotificationBox,
    NotificationStrip,
    NotificationPanel,
}
```