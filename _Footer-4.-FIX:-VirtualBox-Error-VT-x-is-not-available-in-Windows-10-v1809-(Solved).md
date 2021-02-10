This tutorial contains instructions to fix the following error in VirtuaBox: "Failed to open a session for the virtual machine <VM MachineName>. VT-x is not available (VERR_VMX_NO_VMX) with Result Code: E_FAIL (0x80004005), Component: ConsoleWrap, Interface: IConsole {872da645-4a9b-1727-bee2-5585105b9eed".

Step 1. Enable Hardware Virtualization in BIOS.

1. First of all, proceed and enable the Virtualization Technology feature in BIOS settings. To do that, restart your system and launch the BIOS Settings. 

A. If you own an Intel CPU:
Click the Advanced * tab and set the Virtualization (aka "Intel® Virtualization Technology (VT-x)" to Enable.
* Note: In some BIOS the Virtualization setting is under the Performance options.

B. If you own an AMD CPU:
Click the M.I.T. tab –> Advanced Frequency Settings –> Advanced Core settings and the set the SVM Mode (aka "Secure Virtual Machine") to Enable.

2. Save and exit BIOS settings.

3. Try to start the VirtualBox machine. If you still face the same error, then proceed below.

Step 2. Disable Hyper-V. *This step applies only to Windows 10 Professional and Enterprise versions.

1. Navigate to Windows Control Panel and open Programs and Features.

2. Click Turn Windows features on or off. Then uninstall Hyper-V.

3. Uncheck the Hyper-V feature and click OK. 

* Note: If the Hyper-V is not enabled, then try the following trick: Enable Hyper-V –> Restart the computer –> Disable Hyper-V and restart again.

4. When the removal operation is completed, restart your computer.

5. After reboot, start the VM. You are done. 
