```csharp
【スクリーンショット】
@echo off
start ms-screenclip:

【スクリーンショット・ペイント起動】
@echo off
start ms-screenclip:

:wait
tasklist /FI "IMAGENAME eq SnippingTool.exe" 2>NUL | find /I "SnippingTool.exe" >NUL
if %ERRORLEVEL% == 0 (
    timeout /t 1 >nul
    goto wait
)

start mspaint.exe

【vbs】
Set objShell = CreateObject("WScript.Shell")
objShell.Run "Screenshot.bat", 0, False

Set objShell = CreateObject("WScript.Shell")
objShell.Run "Screenshot+.bat", 0, False