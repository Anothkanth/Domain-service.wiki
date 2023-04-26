Allow more people via rdp
Open the Local Group Policy Editor by typing "gpedit.msc" in the Run dialog box or at the command prompt.

In the left pane of the Group Policy Editor, navigate to Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections.

In the right pane, double-click the "Limit number of connections" policy.

Select the "Enabled" option and set the maximum number of connections to a value greater than 2. You can set this value to any number that is appropriate for your needs, but keep in mind that increasing the number of connections may impact the performance of the computer.

Click "OK" to save your changes.