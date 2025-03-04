```csharp
【スクリーンショット】
@echo off
:: Snip & Sketch（切り取りツール）を起動
start ms-screenclip:

【スクリーンショット・ペイント起動】
@echo off
:: Snip & Sketch（切り取りツール）を起動
start ms-screenclip:

:: SnippingTool.exeが終了するまで待機
:wait
tasklist /FI "IMAGENAME eq SnippingTool.exe" 2>NUL | find /I "SnippingTool.exe" >NUL
if %ERRORLEVEL% == 0 (
    :: SnippingToolが実行中の場合、再度待機
    timeout /t 1 >nul
    goto wait
)

:: SnippingToolが終了したらペイントを起動
start mspaint.exe

【vbs】
Set objShell = CreateObject("WScript.Shell")
objShell.Run "Screenshot.bat", 0, False

Set objShell = CreateObject("WScript.Shell")
objShell.Run "Screenshot+.bat", 0, False