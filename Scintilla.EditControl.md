# [Scintilla](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla).EditControl

## Class Declaration
```vbnet
 Public Class EditControl
 Inherits Canvas
```

## Remarks
This class provides a convenient Canvas-based control that contains a Scintilla.Editor instance. The Scintilla edit interface will respect the dimensions of the Canvas, completely obscuring it.

## Event Definitions
* [AutoCompleteCancel](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.AutoCompleteCancel)
* [AutoCompleteSelection](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.AutoCompleteSelection)
* [CallTipClicked](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CallTipClicked)
* [CharacterAdded](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CharacterAdded)
* [Close](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Close)
* [DoubleClick](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.DoubleClick)
* [DwellEnd](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.DwellEnd)
* [DwellStart](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.DwellStart)
* [HotSpotDoubleClicked](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.HotSpotDoubleClicked)
* [HotspotMouseDown](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.HotspotMouseDown)
* [HotspotMouseUp](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.HotspotMouseUp)
* [LineStateChanged](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.LineStateChanged)
* [MacroRecord](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.MacroRecord)
* [MarginClicked](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.MarginClicked)
* [Open](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Open)
* [Painted](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Painted)
* [PerformRedo](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.PerformRedo)
* [PerformUndo](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.PerformUndo)
* [SavePointLeft](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SavePointLeft)
* [SavePointReached](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SavePointReached)
* [ScintillaEvent](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.ScintillaEvent)
* [TextChanged](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.TextChanged)

## Methods
* [Annotations](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Annotations)
* [AppendText](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.AppendText)
* [AutoComplete](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.AutoComplete)
* [CallTip](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CallTip)
* [Clipboard](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Clipboard)
* [CreateDocument](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CreateDocument)
* [Enabled](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Enabled)
* [EOL](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.EOL)
* [History](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.History)
* [InsertText](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.InsertText)
* [KeyBindings](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.KeyBindings)
* [Lines](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Lines)
* [Margins](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Margins)
* [PlayMacro](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.PlayMacro)
* [Printer](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Printer)
* [ScrollPosition](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.ScrollPosition)
* [Searcher](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Searcher)
* [SelectAll](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SelectAll)
* [SendMessage](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SendMessage)
* [SetRangeStyle](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SetRangeStyle)
* [Style](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Style)
* [TextSelection](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.TextSelection)

## Properties
* [BackColor As Color](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.BackColor)
* [CaptureMouse As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CaptureMouse)
* [CaretPosition As Integer](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CaretPosition)
* [CurrentDocument As Scintilla.Document](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CurrentDocument)
* [CurrentLine As Integer](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.CurrentLine)
* [Dirty As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Dirty)
* [DoubleBuffered As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.DoubleBuffered)
* [EOLVisible As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.EOLVisible)
* [MarginTypes As String](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.MarginTypes)
* [MarginWidths As String](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.MarginWidths)
* [Overtype As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Overtype)
* [ReadOnly As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.ReadOnly)
* [RecordMacro As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.RecordMacro)
* [SelEnd As Integer](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SelEnd)
* [SelStart As Integer](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.SelStart)
* [Text As String](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.Text)
* [TextColor As Color](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.TextColor)
* [TextFont As String](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.TextFont)
* [TextSize As Double](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.TextSize)
* [UsePopup As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.UsePopup)
* [WrapLines As Boolean](https://github.com/charonn0/ScintillaEditor/wiki/Scintilla.EditControl.WrapLines)
