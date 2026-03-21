@echo off
:: Check for administrative privileges
net session >nul 2>&1
if %errorLevel% == 0 (
    echo [OK] Running DISM command...
    dism /online /set-osuninstallwindow /value:60
    echo.
    echo [SUCCESS] The uninstall window has been set to 60 days.
    pause
) else (
    echo [ERROR] Please right-click this file and select 'Run as Administrator'.
    pause
)
