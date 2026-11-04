<div dir="rtl">
<h1>Introduction / مقدمه</h1>

<p dir="ltr">
This project has been designed to create "Windows Form Application" UI components with "Dot Net Core". These components created based on my need to have custom controls for my applications and developing of this project is my interest. I announce problems in "Issues" section and will be appreciated for any help.
</P>

<p>
این پروژه به منظور ایجاد کامپوننت‌های برنامه‌های Windows Form می‌باشد که حسب نیاز خودم بوجود آمده و گسترش آن بیشتر بدلیل علاقه هستش و استفاده از آن با ذکر منبع بلامانع می‌باشد. مشکلاتی که در حین برنامه با آن برخورد می‌کنم را در بخش Issues اعلام خواهم نمود و اگر مایل بودید می‌توانید در رفع مشکل و ارائه نظرات خودتان به پروژه کمک کنید.
</P>

</div>

***

<h1>Update (v1.33.2): 4 Nov 2026</h1>

New

>CesCombobox
1. Now user can enter string value in control then press enter to find item in datasource. By this action, control execure "CesGotoDisplayMember" to find exact item in "CesDisplayMember" property then set "CesSelectedItem" by founded item otherwise null.
2. "CesLock": Disable dropdown menu and user cannot enter value manually to find item


***

<h1>Update (v1.33.1): 2 Nov 2026</h1>

Fix

>CesCombobox
1. Some modification

***

<h1>Update (v1.33.0): 28 Oct 2026</h1>

New

>CesCombobox
1. "CesMultiColumnMode": Allow to show datasource as multicolum combobox and search value based on "CesDisplaymember" property.

***

<h1>Update (v1.32.1): 13 Jul 2026</h1>

New

>CesGrisViewPro
1. "GridViewCellBeginEdit", "GridViewCellFormatting", "GridViewColumnAdded", "GridViewColumnRemoved" events added.
2. "CesReadOnly", "CesMultiSelect" properties Added.
3. "CesThreeStateCheckBox" set "DataGridViewCheckBoxColumn" state in grid view

Fix

>CesGrisViewPro
1. Change "Bool?" proeprty in datasource to "Bool" to show check box column in grid otherwise it shows a text column.

***

<h1>Update (v1.31.10): 27 May 2026</h1>

New

>CesDatePicker2
1. Add "CesMaxSelectionCount" to set max dates that can be selected by user.

>CesForm
1. Add new "FixedSize" to "CesFormType" enum. Disable resizeing dialog form.

Fix

>CesDatePicker2
1. Initial control with current date if "CesAlwayToday" set to true.
2. Some small bug fixed.

>CesGrisView
1. Remove "AcceptButton" from filtering popup form.

>CesGrisViewPro
1. Stop execting extra "SelectionChanged" event when fitering data.

>CesListBox
1. Mouse event modified when use move mouse in blank area when list box item not filled all area.
2. Remove deselected item from "CesSelectedItems" when "CesMultiSelect" is enabled.

>CesForm
1. Some small changes.

***

<h1>Update (v1.31.0): 20 Feb 2026</h1>

New

>CesGridViewPro
1. "CesFreezColumn" property added.

Fix

>CesGridView
1. Keep "CellBorderStyle" when "RightToLeft" property set to yes.
2. Some small bugs fixed.

>CesGridViewPro
1. Enable/Disable visibility of filtering row.
2. Small changes to lessen unnecessary function for column resizing when loading data.

>CesTextBox
1. Change return type to decimal for number type input.
2. Fix password char setter.

>CesListBox
1. "RightToLeft" property implemented.
2. Focus cursor on search box.
3. Suspend layout when scrolling.

>CesComboBox
1. "RightToLeft" property implemented.
2. Control drop down action when control get focused.
3. Focus cursor on search box after dropdown.
4. Suspend layout when scrolling.

***

<h1>Update (v1.30.2): 8 Jan 2026</h1>

Fix

>CesGridViewPro
1. Faster loading data by restricting unnecessary header generator methods.

***

<h1>Update (v1.30.1): 7 Jan 2026</h1>

Fix

>CesGridViewPro
1. Bug fixed to control column arrangement when user filter rows.

***

<h1>Update (v1.30.0): 7 Jan 2026</h1>

New

>CesGridViewPro
1. "GridViewFilterAndSortCompleted" event added.
2. "RightToLeft" property change layout direction.

>CesComboBox
1. "CesRightToLeft" property added.
2. "CesTextAlignment" propery added.

Fix

>CesControlBase
1. Change border default color to "ActiveCaption".

>CesTextBox
1. "GetValue" retuen 0 if "CesText" is empty (CesInputType = Number).

>CesGridViewPro
1. Change deafult border style to "None".
2. Resize header & column width only by dragging grid column vertical line.
3. Resize row header only by dragging grid row header vertical line.

***

<h1>Update (v1.29.5): 28 Dec 2025</h1>

Fix

>CesGridViewPro
1. Set initial column width after loading date by using "Cell Value Width" with regard to observe minimum size (75) if "CesLimitToColumnMinSize" set to false.

***

<h1>Update (v1.29.4): 26 Dec 2025</h1>

New

>CesGridViewPro
1. "CesLimitToColumnMinSize" added to manage column size based on user settings to limit width to minimum size.
2. "CesRestoreColumnWidth" added to save column width that changes by user then restore after reloading data.

***

<h1>Update (v1.29.3): 22 Dec 2025</h1>

Fix

>CesGridViewPro
1. Use "SuspendLayout" & "ResumeLayout" to make performance better

***

<h1>Update (v1.29.2): 20 Dec 2025</h1>

Fix

>CesGridViewPro
1. Restrict unncessary events when initializing control
2. Set initial value for CesTitleFont for CesColumnHeader class
3. Visibility of CesColumnHeader fixed when column visibility changes

***

<h1>Update (v1.29.1): 15 Dec 2025</h1>

Fix

>CesGridViewPro
1. Control minimum column width while resizing by mouse.

***

<h1>Update (v1.29.0): 13 Dec 2025</h1>

Fix

>CesGridViewPro
1. Refactor filtering feature.
2. More faster headers generation.
3. Clear filtering data after loading new data.
4. Some small modifications

***

<h1>Update (v1.28.1): 6 Dec 2025</h1>

Fix

>CesGridViewPro
2. Column width and positioning fixed when control width changes.

***

<h1>Update (v1.28.0): 28 Oct 2025</h1>

New

>CesComboBox
2. Add **GoTo** method to find item in **CesDataSource** by defining property name if item is a class type

***

<h1>Update (v1.27.2): 10 Oct 2025</h1>

New

>CesNavigationBar
1. Remove Fullscreen form from control feature
2. Add CesFullscreenButtonClicked event

***

<h1>Update (v1.27.1): 26 Sep 2025</h1>

Fix

>CesGridView & CesGridViewPro
1. Filtering date column

***

<h1>Update (v1.27.0): 17 Sep 2025</h1>

Fix

>CesGridView & CesGridViewPro
1. Refactor filtering feature.
2. "CesClearColumnWhenCleanDataSource" property removed.

***

<h1>Update (v1.26.0): 15 Sep 2025</h1>

New

>CesGridView & CesGridViewPro
1. DataTable & List<T> can be assign to CesDataSource
2. Add "RemoveRow" method to remove current row from control (visually) and from DataSource

***

<h1>Update (v1.25.0): 6 Sep 2025</h1>

New

>CesTimePicker
1. Add "CesTodayOnStartup" property to show current time when form is shown.

Fix

>CesProgressBar (Circular & Linear)
1. Rename CesTotalValue to CesMaxValue
2. Rename CesCurrentValue to CesValue
3. Refactoring codes

>CesTimePicker
1. Fix error when user click on ok button without selecting hour or minute.

***

<h1>Update (v1.24.0): 7 Aug 2025</h1>

New 

>CesGridViewPro
1. Add "TitleColor" & "TitleFont" properties.
2. Add "SetColumnColor" method.

>CesLoadScreen
1. Add more parameter to "Create" method to cover parent form.

Fix

>CesGridViewPro
1. Resizing column based on header minimum size
2. Title by deafult is not visible
3. Prevent redundant SelectionChanged event
4. Modify loading screen to conver parent container

>CesLoadScreen
1. Fix bugs. screen never show for controls which is invisible by property or beout of screen or behind of another object.

***

<h1>Update (v1.23.0): 3 Aug 2025</h1>

New 

>CesCalendar2
1. Add "CesStartDateChanged", "CesEndDateChanged", "CesSelectionChanged" event.

>CesGridViewPro
1. Add "GridViewCerrentCellChanged" event.
2. More accurate column width resizing.

Fix

>CesGridView 
1. After data source assignment, "CurrentCellChanged" raise.

***

<h1>Update (v1.22.0): 2 Aug 2025</h1>

New 

>CesGridView & CesGridViewPro
1. Add "CesStopCerrentCellChangedEventInCurrentRow" to prevent redundant event raise if required.
2. Stop redundant "CurrentCellChanged" while assigning datasource to control

Fix

>CesNavigationBar
1. Fix bug when move "Next" & "Previous"
2. Remove "Filter" & "Sort"

***

<h1>Update (v1.21.4): 2 Aug 2025</h1>

Fix

>CesNavigationBar
1. Concurrency issue solved when row selection occured

***

<h1>Update (v1.21.1): 1 Aug 2025</h1>

Fix

>CesNavigationBar
1. After navigating in grid, current index practically be selected and "**CurrentRow**" and "**CurrentCell**" has value. previously navigated row justgot highlighted.

***

<h1>Update (v1.21.0): 1 Aug 2025</h1>

New 

>CesGridViewPro
1. Add "RowEntry" event

Fix

>CesTimePicker
1. Fix Bugs. Show time format and show pointer in 24 format time
2. Appearance modified

>CesDatePicker2
1. Appearance modified

>CesForm
1. Now entering value in text property will show in form title. CesTitle is obsolete.

>CesNavigationBar
1. Work with DataGridView, CesGridView, CesGridViewPro
2. Move rows when user click on navigation buttons

***

<h1>Update (v1.20.2): 31 July 2025</h1>

Fix

>CesGridViewPro
1. Header visibility fixed


***

<h1>Update (v1.20.1): 29 July 2025</h1>

Fix

>CesListBox
1. Set visibility of image to false in CesListBoxItem

***

<h1>Update (v1.20.0): 29 July 2025</h1>

Fix

>Events
1. If after update to current version and faced to event handler error, input paramter in second parameter must change from "object?" to "Event" type. CesListBox & CesComboBox have "CesSelectionChangeEvent".

>CesGridView & CesGridViewPro
1. Better and more accurate filtering box locationing
2. Some bugs fixed

>CesListBox
1. Refactoring codes and better data manipulation
2. Set scroll based existing data and prevent to show blank space at the bottom of list except items is less thant height.
3. Some bugs fixed

>Some bugs fixed

New

>CesComboBox
1. Add CesShowImage property
2. Add CesImageMember to set property name for show image next to each item

***

<h1>Update (v1.19.0): 28 July 2025</h1>

Fix

>CesGridView & CesGridViewPro
1. Fix filtering function for null value

>CesCheckBox
1. Null state works now

>CesListBox
1. Item height modified (More correct alignment inside container)

***

<h1>Update (v1.18.13): 25 July 2025</h1>

> Fix Bugs
1. CesGridView

***

<h1>Update (v1.18.12): 24 July 2025</h1>

> Fix Bugs
1. CesComboBox: Manage CesSeelctionChangedEvent to raise once
2. CesComboBox: Remove unneeded property and method.

> New
1. CesComboBox: Add CesStopCesSeelctionChangedEvent property to control event when developer needs

***

<h1>Update (v1.18.11): 23 July 2025</h1>

> New 
1. Add **PopupLocation** extension method as **public** to be accessible to user to use popup locator

***

<h1>Update (v1.18.10): 20 July 2025</h1>

> Fix Bugs

***

<h1>Update (v1.18.7): 7 July 2025</h1>

Fix

> CesForm
1. Maximize button restore previous size if trigger second time
2. Resize form width and height by dragging right and bottom border

***

<h1>Update (v1.18.6): 11 June 2025</h1>

Fix

> CesComboBox
1. Small Bug Fixed

***

<h1>Update : 11 June 2025</h1>

Fix

> CesGridView
1. Small Bug Fixed

***
<h1>Update : 9 June 2025</h1>

New

>CesGridView & CesGridViewPro
1. Add "Clear" method to allow user clear grid data but keep headers


Fix

>GridView
1. After loading data, "SelectionChanged" event dose not raise
2. After loading data, "CurrentCell" & "CurrentRorw" is null

***

<h1>Update : 30 May 2025</h1>

New

1. Add CesTheme to CesForm
2. Add CesTheme to CesComboBox
3. Add CesTheme to CesTextBox
4. Add CesTheme to CesNumberInput
5. Add CesTheme to CesGridView
6. Add CesTheme to CesGridViewPro
7. Add CesTheme to CesListBox

***

<h1>Update : 26 May 2025</h1>

New

>CesGridView
1. Add "CesTheme" property and remove "SetAppearance" & "DarkMode" 
2. Add new filter type "Not Equal" & "Not Contain"

>CesGridView2
1. New grid view with filtering row feature

>CesRowNumberColumn
1. Add input paramter in constructor to define header text

>CesButton
1. Add white color to template

Fix

>GridView
1. Remove "SetAppearance" property
2. Remove "DarkMode" property and add "CesTheme"

>CesBaseControl
1. Icon position in title area

***

<h1>Update : 10 May 2025</h1>

Fix

>CesComboBox
1. Important bug fixed

***

<h1>Update : 9 May 2025</h1>

New

>CesRowNumberColumn
1. Add input paramter in constructor to define header text

>CesButton
1. Add new color template: LightGreen, LightOrange, LightRed

Fix

>Scrollbar
1. Change default size of scroll bar 

>CesListBox
1. Border coler of popup window

***
<h1>Update : 8 May 2025</h1>

New

>CesGridView
1. Add CesRowSizeMode to set row height in three size

Fix

>CesGridView
1. Dark mode enabled
2. Rename property from CesUseDarkHeader to CesDarkMode
3. UI elements changed for "Between" filtering which needs two arguments

>CesListBox
1. Keep highlighted selected items when control scroll or resize

***

<h1>Update : 6 May 2025</h1>

New

>CesGridView
1. Refactor filtering box
2. UI changed
3. Selection box added

Fix

>CesGridView

>CesListBox

***

<h1>Update : 16 Apr 2025</h1>

New

>CesComboBox
1. Add CesDropDownOnFocus allow control to show popup automatically after got focused.

Fix

>CesLoadingScreen
1. Rename to CesLoadScreen

>CesComboBox
1. Rename: CesSelectionFirstIfPreviusWasNull => CesSelectFirstIfPreviousWasNull
2. Rename: CesSelectionFirst => CesSelectFirst

***

<h1>Update : 4 Apr 2025</h1>

Fix

>CesComboBox
1. Rename property name (mentioned in previous update)
2. Fix bugs

***

<h1>Update : 3 Apr 2025</h1>

New

>CesComboBox
1. Add CesKeepPreviousSelection: After loading data, previousselection will select automatically
2. Add CesSelectionFirstIfPreviusWasNull: After loading data, automatically select first item if previous value was null
3. Add CesSelectionFirst: After loading data, automatically select first item
4. Add ClearPreviousSelection():
5. Add HasPreviousSelection():

***

<h1>Update : 1 Apr 2025</h1>

New

> CesTextBox
1. Add CesReadOnly property
2. Add CesMaxLength property

Fix

> CesLoadingScreen

***

<h1>Update : 28 Mar 2025</h1>

New

> CesTextBox
1. CesMultiLine
2. CesScrollBar
3. CesRightToLeft
4. CesCharacterCasing
5. CesPlaceHolderText
6. CesPasswordChar
7. CesWordWrap

> CesTextBox
1. CesTextChaged event handler

***

<h1>Update : 27 Mar 2025</h1>

Fix

> CesGridView
1. OnPaint event throw exception and now this problem solved. See changes in CesDataSource property codes in repository.

***

<h1>Update : 26 Mar 2025</h1>

New

> CesGridView
1. Add CesLoadingMode to show user loading operation is running.

> CesLoadingScreen
1. Show loading screen on control to indicate an operation is running.

<h1>Update : 23 Mar 2025</h1>

Add

> CesComboBox
1. Add **CesLoadingMode** property to indicate visually to user loading process is running.

***

<h1>Update : 26 February 2025</h1>

Fix

> CesComboBox
1. More accurate location for Popup based on screen size and control location on form.

> CesForm
1. Modification on sizing by double click on borders and title.

***

<h1>Update : 10 February 2025</h1>

New

> CesDatePicker2
1. Add **CesAlwaysToday** property to force control shows current date whenever form is opend.

Fix

> CesDatePicker2
1. Rename "CesShowInLongFormat" to "CesShowLongFormat"
2. Some small changes.

***

<h1>Update : 7 February 2025</h1>

Fix

> CesDatePicker2
1. Initial value was corrected when a form open.

***

<h1>Update : 7 January 2025</h1>

New

> CesComboBox
1. Add "**GoToValueMember**" & "**GoToDisplayMember**" generic method to find and select item according to input parameter. If nothing found, return default value.


***

<h1>Update : 15 December 2024</h1>

New

> CesTextBox
1. Add "GetValue" method to get value of text. "CesText" property for "input type = Number" return separator with digits but "GteValue" just return value as "double".

> CesDatePicker2
1. Add "Apply" & "Cancel" button to give ability to user to use arrows to change year and month for better experience.

***
<h1>Update : 10 October 2024</h1>

New

> CesComboBox
1. Add CesEditButton
2. Add Event for edit button
3. Change buttons' icon

***

<h1>Update : 25 August 2024</h1>

Fix

> CesDatePicker2
1. Fix bug. CesSelectionChanged event now raises correctly.

***

<h1>Update : 23 August 2024</h1>

New

> CesTimePicker
1. Change selected time by mouse click. Left click to increase and right click to decrease.

Fix

> CesDatePicker2
1. Set current date as initial value when user add control to form.

> CesCalendar2
1. Set current date as initial value when user add control to form.

***

<h1>Update : 1 July 2024</h1>

New

> CesButton
1. Add new color to template (Control).

> CesComboBox
1. Click on magnifier to clear seachbox.

Fix

> CesGridView
1. Fix some small bugs.

> CesComboBox
1. Fix some small bugs.
2. Clear seach box when item is selected.

***

<h1>Update : 28 July 2024</h1>

New

> CesButton
1. Add new color to template (Control).

Fix

> CesGridView
1. Fix some small bugs.

***

<h1>Update : 26 July 2024</h1>

New

> CesCalendar2

> CesDatePicker2

Fix

> CesGridView
1. Fix some small bugs.

***

<h1>Update : 24 July 2024</h1>

Fix

> CesComboBox
1. Rename method GetSelectedValue<T> to GetValue<T> to simplify that.
2. Rename CesSelectedValueMember to CesSelectedValue
3. Remove CesSelectedDisplayMember.

***

<h1>Update : 20 July 2024</h1>

New Features

> CesComboBox
1. Add "CesSelectedValueMember" & "cesSelectedDisplayMember" to get value from "CesSelectedItem".
2. Add generic method "CesSelectedValue" to get property value of selected item.

> CesNavigationBar
1. Add Edit button.

Fix

> CesComboBox
1. Fix Bugs

> CesForm
1. Set default value of "CesShowResizeIcon" to false.
2. Fix some small bugs.

***

<h1>Update : 10 Jule 2024</h1>

Fix

> CesNavigationBar
1. Fix bug: now visibility of items is based on section visibility.

***

<h1>Update : 6 Jule 2024</h1>

New

> CesNavigationBar
1. Navigate between rows of **CesGridView** with standard buttons.

***

<h1>Update : 26 June 2024</h1>

Fix

> CesTextBox
1. Fix Bugs. Backspace button now works when input type set to Number.

***

<h1>Update : 23 June 2024</h1>

New Features

> CesComboBox
1. Add new events "CesReloadDataClicked" & "CesAddItemClicked" with button inside control to decrease number of controls on forms.

***

<h1>Update : 23 June 2024</h1>

New Features

> CesForm
1. Add "FormState" to set Maximize, Minimize and Normal state of form.

Fix

> CesControlBase
1. Fix Bugs.

> CesLable
1. Set deafult margin to 3.

> CesRoundedButton
1. Set deafult margin to 3.

> CesComboBox
1. Fix bugs. Search item regardless of case-sensitive.
2. Set deafult margin to 3.

> CesGridView
1. Fix bugs. Maximize and Normal size no longer cover taskbar.
2. Set border to none.

> CesForm
1. Fix bug. Now maximizing form never cover taskbar.

***

<h1>Update : 1 May 2024</h1>

Fix

> CesControlBase
1. Important bugs fixed.

***

<h1>Update : 30 Apr 2024</h1>

New Features
> CesTextBox
1. Add CesTextAlignment to set input text alignment.

Fix

1. Refactoring codes.

> CesButton
1. Change color when control is disabled.

> CesRoundedButton
1. Change color when control is disabled.

> ConterolBase
1. Fix bugs.

> CesTextBox
1. Set new icons for Copy, Paste, Clear when mouse move enter ot leave control.

> CesComboBox
1. Fix bugx.

> CesGridView
1. Fix bugs.

***

<h1>Update : 26 Jan 2024</h1>

Fix

1. Change control border color to silver when Enabled property set to false. This applied to all controls that inherited from CesControlBase.

> CesComboBox
1. Disable extra border in popup.

> CesTextBox
1. Fix bug. CesText property setter works better.

> CesGidView
1. Fix bug when CesDataSource is null.

***

<h1>Update : 20 Jan 2024</h1>

Fix

> CesComboBox
1. Fix bug. When CesDataSource was equal to null, an exception occured. Now it is possible.


***

<h1>Update : 13 Jan 2024</h1>

New

> CesMessageBoxComponent
1. Add to component tray and configure dialog box in design time then use by calling Show() method.

> CesNotificationComponent
1. Add to component tray and configure dialog box in design time then by calling Show() method.

> CesCheckBox
1. Add event when value changes.

> CesTextBox
1. Add Copy & Paste & Clear button.

> CesForm
1. Resize form by dragging resize symbol at right-bottom of form.
2. Add CesShowResizeIcon property.
3. Enable borders and title to change form size by double click.

> CesComboBox
1. Add CesDatSource and remove CesDataSource<> method.

> CesGridView
1. Add CesDatSource and remove CesDataSource<> method.

Fix

> CesNotification
1. CesNotificationBox namespace renamed to CesNotification.
2. Remove size property in option.
3. Fix Bugs.

> CesMessageBox
1. Change default value to show buttons with text only.

> CesControlBase
1. Fix bug when arrange child container

> CesTextBox
1. Fix Bug.

> CesRoundedButton
1. Change default font.

> CesForm
1. Fix Bug when form type changes.

> CesComboBox
1. fix bug and better performance.

> CesGridView
1. Fix Bug.


***

<h1>Update : 07 Jan 2024</h1>

New

> CesTextBox
1. Add Clear method to clear input text.

> CesCheckBox
1. Add event when value changes.

Fix

> CesTextBox
1. Rename CesText property to Text.

> CesRoundedButton
1. Change default font.

> CesForm
1. Fix Bug when form type changes.


***
<h1>Update : 05 Jan 2024</h1>

Fix

> CesForm
1. Modify control box when buttons visibility change.

> CesTextBox
1. Activate control when got focus.

> CesComboBox
1. Activate control when got focus.

> CesNumberInput
1. Activate control when got focus.

***

<h1>Update : 01 Jan 2024</h1>

New

> CesCollapsiblePanel

***

<h1>Update : 25 Dec 2023</h1>

New

> CesSlider

Fix

> CesListBox
1. MultiSelection feature modified.

***

<h1>Update : 24 Dec 2023</h1>

New

> CesListBox
1. This Control is added at current update.


Fix

> CesLine
1. Change initial size.

> CesScrollBar (Vertical & Horizontal)
1. Modify border line visibility.

> CesSimpleComboBox
1. Rename to CesComboBox.
2. Refactor compeletly and lessen codes.

> CesGridView
1. Filtering dialog updated to new version of CesComboBox.
2. Many bugs fixed.

> CesGroupBox
1. Recursive calling paint event fixed.

***

<h1>Update : 22 Dec 2023</h1>

New

> CesHorizontalScrollBar

> CesVerticalScrollBar

***
<h1>Update : 17 Dec 2023</h1>

New

> CesNumberInput

> CesNotification

***

<h1>Update : 15 Dec 2023</h1>

New

> CesMessageBox
1. Add ButtonCaption property to give user ability to set its own button caption for CesMessageBox.
2. Add ButtonImage and TextImageRelation property to set image for buttons.

***

<h1>Update : 13 Dec 2023</h1>

New

> CesTimePicker
1. This Control is added at current update.

> CesToggleButton
1. Add two property to set text color when toggle is true or false.

> CesLine
1. Add CesAutoStickOffset property.

Fix

> CesLine
1. AutoStick property now include offset.

> CesControlBase
1. Modify padding behaviour.

> CesGroupBox
1. Change padding behaviour and call SetPadding function in CesControlBase.

> CesCalendar
1. Modify CesCalendarValueChanged event.
2. Change default padding value.

> CesDatePicker
1. Better location when date popup open.
2. Fix bug when selected date is null.
3. Add cancel button to popup window.
4. Modify CesDatePickerValueChanged event.
5. Change default padding value.

> CesToggleButton
1. Font property modified.

***

<h1>Update : 12 Dec 2023</h1>

Fix

> CesCheckBox
1. Set direction when RTL value changes.

***

<h1 style="color:blue;">Update : 11 Dec 2023</h1>

New

1. Add CesToggleButton.

***
<h1>Update: 10 Dec 2023</h1>

New

1. Add CesCheckBox control with nullable value.

Fix

> CesControlBase
1. Some modification on pading when child control dock property set to fill.

> CesGroupBox
1. Better location for CesGridViewFilter dialog when open.
2. Some bugs fixed.

***

<h1>Update: 8 Dec 2023</h1>

**New:**
1. Add new property to CesGridView to set appearance and color of column & row header.
2. Add CesAutoStick property to CesLine.

**Fix:**

> CesGridView:

1. Better position for showing CesGridView Filter & Sorting icons.
2. Show CesGridView icons in RTL direction.
3. Change CesGridView filter & sort icons.

> CesRoundedButton:

1. Make CesRoundedButton circular mode restore to previous radious if value set to false.
2. Make CesRoundedButton icon & text alignment better with offset from edge.
3. CesRoundedButton template color modfied. Now user cant set desired color by setting Template poperty value to None.
4. Make CesRoundedButton image to be removed without exception