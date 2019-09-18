# On Windows 10 Home
1. Enable virtualization:
    1. Go to settings -> turn windows features on or off
    2. Check `Virtual Machine Platform` and `Windows Hypervisor Platform`
    3. Check `Windows Subsystem for Linux`. This may not be strictly necessary for Docker but it's a good idea
    4. You may need to enable virtualization in BIOS - how to do this will depend on your PC

2. Enable Hyper-V components
    1. Open a text editor and save the following as `hyper-v_install.bat`:

        pushd "%~dp0"
        dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt
        for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
        del hyper-v.txt
        Dism /online /enable-feature /featurename:Microsoft-Hyper-V -All /LimitAccess /ALL
        pause
    2. Right click -> run as administrator. It will prompt you to reboot at the end, say yes.
3. The Docker installer should just check for whether that feature is enabled, but instead it checks what version of Windows you're running. We will circumvent this lazy check with a lazy settings change. The next step is to temporarily change the Windows version registry entry:
    1. Type `Win-R` to bring up the run window
    2. Type in `regedit.exe` and hit enter
    3. Navigate to `\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion`
    4. Change `EditionID` from `Core` to `Professional`
3. Log in (create an account if necessary) and download the installer for [Docker for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows)
4. Run the installer. If it says you need Windows Professional, something went wrong in a previous step. Check [this forum post](https://forums.docker.com/t/installing-docker-on-windows-10-home/11722/29) for advice on fixing it. Leave the box for creating windows containers unchecked.
5. Follow the steps in 3 again to change `EditionID` back to `Core`.