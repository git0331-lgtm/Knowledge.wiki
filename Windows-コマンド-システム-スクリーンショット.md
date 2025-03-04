```csharp
【スクリーンショット】
@echo off
start /WAIT "Snipping Tool" "C:\Windows\System32\SnippingTool.exe" /clip

【スクリーンショット・ペイント起動】
@echo off
start /WAIT "Snipping Tool" "C:\Windows\System32\SnippingTool.exe" /clip
start mspaint.exe

※ Win11
start ms-screenclip:
