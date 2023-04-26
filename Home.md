Allow more people via rdp
Open the Local Group Policy Editor by typing "gpedit.msc" in the Run dialog box or at the command prompt.

In the left pane of the Group Policy Editor, navigate to Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections.

In the right pane, double-click the "Limit number of connections" policy.

Select the "Enabled" option and set the maximum number of connections to a value greater than 2. You can set this value to any number that is appropriate for your needs, but keep in mind that increasing the number of connections may impact the performance of the computer.

Click "OK" to save your changes.
**********************************************************************************
Here are the steps to enable multiple RDP sessions on a Windows computer:

Open the Registry Editor by typing "regedit" in the Run dialog box or at the command prompt.

Navigate to the following registry key:

HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server

Create a new DWORD value called "fDenyTSConnections" and set its value to 0.

Create a new DWORD value called "fSingleSessionPerUser" and set its value to 0.

Close the Registry Editor and restart the computer.