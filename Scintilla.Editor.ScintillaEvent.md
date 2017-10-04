# [Scintilla](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla).[Editor](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.Editor).ScintillaEvent

## Event Signature
```vbnet
 Event Sub ScintillaEvent(EventCode As Integer, Notification As Scintilla.SCNotification)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|EventCode|Integer|The Scintilla event number|
|Notification|SCNotification|A structure whose content depends on the `EventCode`.

## Remarks
This event is raised for [Scintilla events](http://www.scintilla.org/ScintillaDoc.html#Notifications). 
