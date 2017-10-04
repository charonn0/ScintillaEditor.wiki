# [Scintilla](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla).[Editor](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.Editor).Constructor

## Method Signatures
```vbnet
  Sub Constructor(ParentWindow As Window, Left As Integer, Top As Integer, Width As Integer, Height As Integer)
  Sub Constructor(ParentWindow As RectControl, Left As Integer, Top As Integer, Width As Integer, Height As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ParentWindow|Window or RectControl|The control or window that will contain the editor|
|Left|Integer|The coordinate of the left side|
|Top|Integer|The coordinate of the top side|
|Width|Integer|The width of the editor|
|Height|Integer|The height of the editor|

## Remarks
Constructs a new Scintilla editor and embeds it within the `ParentWindow`. 