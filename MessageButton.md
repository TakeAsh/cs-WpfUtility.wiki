# MessageButton - alternative "MessageBox"
- It can be pinned on window as an icon.
- It show a text as popup with system sound.
- A text is closed automatically after several seconds, or opened infinitely.
- The popup can be opened/closed by click.
- MessageButton is not modal but modeless.
- MessageButton DON'T support buttons(OK, Cancel, Yes, No, ...).
- MessageButtons can be placed in Quick Access ToolBar, Help Pane Content, Ribbon Group.  
![MessageButton](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/SS/MessageButton.png "MessageButton")

## Methods
- Show(string, Icons)  
Displays a message popup and icon with [system sound](https://msdn.microsoft.com/en-us/library/system.media.systemsounds.aspx).

## Properties
- AutoPopDelay  
The period of time the Text remains visible, in milliseconds.  
If AutoPopDelay <= 0, the Text remains infinitely.

- Icon

| Name | Image |
| --- | --- |
| Beep | ![Beep](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/WpfUtility/Images/BeepLarge.png) |
| Asterisk | ![Asterisk](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/WpfUtility/Images/AsteriskLarge.png) |
| Question | ![Question](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/WpfUtility/Images/QuestionLarge.png) |
| Exclamation | ![Exclamation](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/WpfUtility/Images/ExclamationLarge.png) |
| Hand | ![Hand](https://raw.githubusercontent.com/TakeAsh/cs-WpfUtility/master/WpfUtility/Images/HandLarge.png) |

- Size

| Name | Size |
| --- | --- |
| Large | 32 x 32 |
| Small | 16 x 16 |
