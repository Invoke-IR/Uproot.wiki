**Table of Contents**

[Windows Management Instrumentation](https://github.com/l00ps/Uproot/wiki/WMI-Event-Subscriptions#windows-management-instrumentation)

[WMI Permanent Event Subscriptions](https://github.com/l00ps/Uproot/wiki/WMI-Event-Subscriptions#wmi-permanent-event-subscriptions)

[Namespace](https://github.com/l00ps/Uproot/wiki/WMI-Event-Subscriptions#namespace)

[Classes](https://github.com/l00ps/Uproot/wiki/WMI-Event-Subscriptions#important-classes)
* __EventFilter
* CommandLineEventConsumer
* FilterToConsumerBinding
* __InstanceCreationEvent
* __InstanceModificationEvent
* __InstanceDeletionEvent

[Other Important Concepts](https://github.com/l00ps/Uproot/wiki/WMI-Event-Subscriptions#other-important-concepts)
* %TargetInstance%
* %PreviousInstance%

***

## Windows Management Instrumentation

### WMI Permanent Event Subscriptions

***

### Namespace
* root/subscription namespace

***

### Important Classes
* [__EventFilter](http://msdn.microsoft.com/en-us/library/aa394639(v=vs.85).aspx)
```
class __EventFilter : __IndicationRelated
{ uint8  CreatorSID[] = {1,1,0,0,0,0,0,5,18,0,0,0};
  string EventAccess;
  string EventNamespace;
  string Name;
  string Query;
  string QueryLanguage;
};
```
* [CommandLineEventConsumer](http://msdn.microsoft.com/en-us/library/aa389231(v=vs.85).aspx)
```
class CommandLineEventConsumer : __EventConsumer
{
  string  CommandLineTemplate;
  boolean CreateNewConsole = False;
  boolean CreateNewProcessGroup = True;
  boolean CreateSeparateWowVdm = False;
  boolean CreateSharedWowVdm = False;
  string  DesktopName;
  string  ExecutablePath;
  uint32  FillAttributes;
  boolean ForceOffFeedback = False;
  boolean ForceOnFeedback = False;
  uint32  KillTimeout = 0;
  string  Name;
  sint32  Priority = 0x20;
  boolean RunInteractively = False;
  uint32  ShowWindowCommand;
  boolean UseDefaultErrorMode = False;
  string  WindowTitle;
  string  WorkingDirectory;
  uint32  XCoordinate;
  uint32  XNumCharacters;
  uint32  XSize;
  uint32  YCoordinate;
  uint32  YNumCharacters;
  uint32  YSize;
};
```

* [FilterToConsumerBinding](http://msdn.microsoft.com/en-us/library/aa394647(v=vs.85).aspx)
```
class __FilterToConsumerBinding : __IndicationRelated
{
  __EventConsumer REF Consumer;
  uint8           CreatorSID[];
  boolean         DeliverSynchronously = False;
  uint32          DeliveryQoS;
  __EventFilter   REF Filter;
  boolean         MaintainSecurityContext = False;
  boolean         SlowDownProviders = False;
};
```

* [__InstanceCreationEvent](http://msdn.microsoft.com/en-us/library/aa394649(v=vs.85).aspx)
```
class __InstanceCreationEvent : __InstanceOperationEvent
{
  uint8  SECURITY_DESCRIPTOR[];
  object TargetInstance;
  uint64 TIME_CREATED;
};
```

* [__InstanceModificationEvent](http://msdn.microsoft.com/en-us/library/aa394651(v=vs.85).aspx)
```
class __InstanceModificationEvent : __InstanceOperationEvent
{
  object PreviousInstance;
  uint8  SECURITY_DESCRIPTOR[];
  object TargetInstance;
  uint64 TIME_CREATED;
};
```

* [__InstanceDeletionEvent](http://msdn.microsoft.com/en-us/library/aa394650(v=vs.85).aspx)
```
class __InstanceDeletionEvent : __InstanceOperationEvent
{
  uint8  SECURITY_DESCRIPTOR[];
  object TargetInstance;
  uint64 TIME_CREATED;
};
```

***

### Other Important Concepts
* **%TargetInstance%.** Instance affected by the event. For creation events, this is the newly created instance. For modification events, this is the new version of the changed instance. For deletion events, this is the deleted instance.

* **%PreviousInstance%.** Copy of the instance prior to modification.