# [Scintilla](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla).[Editor](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.Editor).SendMessage

## Method Signature
```vbnet
  Function SendMessage(Msg As Integer, WParam As Ptr, LParam As Ptr, DirectMessage As Boolean = False) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Msg|Integer|The message number|
|WParam|Ptr|The WParam argument for `Msg`|
|LParam|Ptr|The LParam argument for `Msg`|
|DirectMessage|Boolean|Optional. If `True`, messages are sent directly to Scintilla|

## Return value
The return value depends on the specific `Msg` being sent.

## Remarks
Sends a message to Scintilla either via the system's message-passing API or by directly invoking the internal Scintilla routine.