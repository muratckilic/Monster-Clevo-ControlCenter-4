Control Center 4.0 is a standalone, OEM-free control center for compatible Clevo-based laptops. It does not require the OEM Control Center. Hardware access is handled through the embedded/headless FnKey.exe + AcpiBridge1 stack and InsydeDCHU.dll, without bringing back the OEM UI or a second control center.

It also provides a no-UAC startup path through a scheduled task, so the app can start automatically after reboot and be brought forward from the system tray.

Core hardware control
Power modes: Quiet / Balanced / Performance
Real hardware readback for CPU, GPU, fans, memory, battery, keyboard and power state
Cooling control: auto, max and custom fan curves
Fan speed and EC fan table visibility
Brightness control
Display refresh-rate and display-mode handling
Keyboard backlight levels
RGB color control
Keyboard effects: cycle, breathe, sleep timer, fine level
Preferences: Fn lock, Win lock, key swap, touchpad, camera, airplane mode
Battery and charging information
Overclock / VBIOS / firmware-related pages
Gaming mode and game launcher integration
Hardware monitor and PresentMon-based metrics
OSD / in-app notifications
Real in-app Fluent OSD flyout
Position, style, opacity, scale, duration, animation, easing, corner radius, shadow and top highlight controls
OSD events: lock keys, power mode, battery, fan, keyboard, brightness, touchpad, airplane, mute, volume, track, playback, media details, display refresh rate, screenshot, microphone and output device
Show all / hide all event toggles
Dedicated OSD Menu page
Preview, drag-to-position and reset-position support
Application behavior
System tray operation
Hide to tray / close to tray
Tray menu: open, settings, OSD menu, OSD settings, power modes, airplane mode, fan max, OSD toggle, screenshot, Steam profile link, exit
Global hotkeys
Settings persistence
Turkish/English language support
Custom app icon, identity and Liquid Glass / Fluent UI
Real media session details
IPC commands for show/hide/navigation/state readback
New maintenance and recovery features
System Maintenance tab: DISM, SFC, Windows Update scan, winget update, winget source update, chkdsk, Windows Update cache reset, DNS flush, network reset, component cleanup, temp cleanup, Windows Defender signature update
Command output capture with Success / Error / Restart required status
Program Setup tab: install/update common apps from official sources using winget or direct vendor installers
Chrome web apps with their own icons: Instagram, Netflix, YouTube, YouTube Music, Apple TV+, Gmail
Chrome web apps use the normal Chrome profile, so existing signed-in Google sessions remain visible
Startup / UAC handling
requireAdministrator is kept for InsydeDCHU hardware access
HKCU Run is not used for elevated startup
Two scheduled tasks are created:
ControlCenter4Startup: starts hidden in the tray at logon with highest privileges
ControlCenter4Open: brings the existing window forward or starts it visibly
Desktop and Start Menu shortcuts trigger the elevated task without a UAC prompt
“Open file location” points to C:\Program Files\ControlCenter4
Notes
No fake success: values and actions come from real Windows, WMI, registry, hardware and API sources.
IPC write commands perform readback after writing.
U+FFFD mojibake fixed.
L.cs has no case-sensitive duplicate keys.
Final packages are provided as Setup, Portable and Project ZIPs.
kbdclass.sys
Control Center 4.0 avoids relying on the OEM Control Center’s conflicting keyboard/function-key driver stack. It uses InsydeDCHU.dll + AcpiBridge1 + headless FnKey.exe for hardware control, which helps resolve kbdclass.sys-related keyboard/function-key conflicts without installing the OEM control-center driver stack.
