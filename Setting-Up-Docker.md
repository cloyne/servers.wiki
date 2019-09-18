# On Windows
1. Enable virtualization
    a. Go to settings -> turn windows features on or off
    b. Check `Virtual Machine Platform` and `Windows Hypervisor Platform`
    c. Check `Windows Subsystem for Linux`. This may not be strictly necessary for Docker but it's a good idea
    d. You may need to enable virtualization in BIOS - how to do this will depend on your PC
2. Enable Hyper-V components
    a. Open a text editor and save the following as `hyper-v_install.bat`:

        pushd "%~dp0"
        dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt
        for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
        del hyper-v.txt
        Dism /online /enable-feature /featurename:Microsoft-Hyper-V -All /LimitAccess /ALL
        pause
    b. Run the script and reboot
3. Log in (create an account if necessary) and install [Docker for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows)