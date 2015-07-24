**Table of Contents**

* [Persistence Mechanisms](https://github.com/l00ps/Uproot/wiki/Signatures#persistence-mechanisms)

    * [SERVICE_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#service_creation)
    * [SERVICE_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#service_deletion)
    * [SCHEDULEDJOB_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#scheduledjob_creation)
    * [SCHEDULEDJOB_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#scheduledjob_deletion)
    * [STARTUPCOMMAND_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#startupcommand_creation)
    * [STARTUPCOMMAND_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#startupcommand_deletion)

* [Network Resources](https://github.com/l00ps/Uproot/wiki/Signatures#network-resource)

    * [SHARE_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#share_creation)
    * [SHARE_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#share_deletion)
    * [NETWORKCONNECTION_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#networkconnection_creation)
    * [NETWORKCONNECTION_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#networkconnection_deletion)
    * [SERVERCONNECTION_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#serverconnection_creation)
    * [SERVERCONNECTION_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#serverconnection_deletion)

* [Rootkit Detection](https://github.com/Invoke-IR/Uproot/wiki/Signatures#rootkit)

    * [DRIVER_CREATION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#driver_creation)
    * [DRIVER_DELETION](https://github.com/Invoke-IR/Uproot/wiki/Signatures#driver_deletion)


***
    

# Persistence Mechanisms
### SERVICE_CREATION
* Monitors the [Win32_Service](http://msdn.microsoft.com/en-us/library/aa394418(v=vs.85).aspx) for __InstanceCreationEvents.

### SERVICE_DELETION
* Monitors the [Win32_Service](http://msdn.microsoft.com/en-us/library/aa394418(v=vs.85).aspx) for __InstancDeletionEvents.

### SCHEDULEDJOB_CREATION
* Monitors the [Win32_ScheduledJob](http://msdn.microsoft.com/en-us/library/aa394399(v=vs.85).aspx) for __InstanceCreationEvents.

### SCHEDULEDJOB_DELETION
* Monitors the [Win32_ScheduledJob](http://msdn.microsoft.com/en-us/library/aa394399(v=vs.85).aspx) for __InstanceDeletionEvents.

### STARTUPCOMMAND_CREATION
* Monitors the [Win32_StartupCommand](http://msdn.microsoft.com/en-us/library/aa394464(v=vs.85).aspx) for __InstanceCreationEvents.
* Locations Monitored:
    * HKLM\Software\Microsoft\Windows\CurrentVersion\Run
    * HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce
    * HKCU\Software\Microsoft\Windows\CurrentVersion\Run
    * HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
    * HKU\ProgID\Software\Microsoft\Windows\CurrentVersion\Run
    * systemdrive\Documents and Settings\All Users\Start Menu\Programs\Startup
    * systemdrive\Documents and Settings\username\Start Menu\Programs\Startup

### STARTUPCOMMAND_DELETION
* Monitors the [Win32_StartupCommand](http://msdn.microsoft.com/en-us/library/aa394464(v=vs.85).aspx) for __InstanceDeletionEvents.

***

# Network Resource

### SHARE_CREATION
* Monitors the [Win32_Share](http://msdn.microsoft.com/en-us/library/aa394435(v=vs.85).aspx) for __InstanceCreationEvents.

### SHARE_DELETION
* Monitors the [Win32_Share](http://msdn.microsoft.com/en-us/library/aa394435(v=vs.85).aspx) for __InstanceDeletionEvents.

### NETWORKCONNECTION_CREATION
* Monitors the [Win32_NetworkConnection](http://msdn.microsoft.com/en-us/library/aa394220(v=vs.85).aspx) for __InstanceCreationEvents.

### NETWORKCONNECTION_DELETION
* Monitors the [Win32_NetworkConnection](http://msdn.microsoft.com/en-us/library/aa394220(v=vs.85).aspx) for __InstanceDeletionEvents.

### SERVERCONNECTION_CREATION
* Monitors the [Win32_ServerConnection](http://msdn.microsoft.com/en-us/library/aa394416(v=vs.85).aspx) for __InstanceCreationEvents.

### SERVERCONNECTION_DELETION
* Monitors the [Win32_ServerConnection](http://msdn.microsoft.com/en-us/library/aa394416(v=vs.85).aspx) for __InstanceDeletionEvents.

***

# Rootkit

### DRIVER_CREATION
* Monitors the [Win32_SystemDriver](http://msdn.microsoft.com/en-us/library/aa394472(v=vs.85).aspx) for __InstanceCreationEvents.

### DRIVER_DELETION
* Monitors the [Win32_SystemDriver](http://msdn.microsoft.com/en-us/library/aa394472(v=vs.85).aspx) for __InstanceDeletionEvents.