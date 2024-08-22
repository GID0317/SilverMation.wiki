# Welcome to the SilverMation Installation Guide!

This guide will assist you in installing and running the My Tel-U Launcher on your system.

Before installing SilverMation, Let's make sure your system meets the following requirements. You can verify this by right clicking on Start or Windows logo on the Taskbar. Your Windows specification will be listed under `Windows specifications`.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/a65db1be-9213-4229-a8ea-1ec06fb840be" alt="image" width="170"/>
    <img src="https://github.com/user-attachments/assets/c2add3c1-b3e1-4209-ada2-772e49661699" alt="System Requirements" width="700"/>
</div>

Or you can also press <kbd>Windows</kbd> + <kbd>R</kbd>, type `winver`, and press <kbd>Enter</kbd> to view the winver dialog.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/e5bf5ea0-6ad4-4685-99f5-e920747616cd" alt="image" width="590"/>
    <img src="https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/88c8201a-73ee-41c1-84c3-0f8154677400" alt="System Requirements" width="400"/>
</div>

To run SilverMation, your system must meet the following criteria:

- We Recomend you to run it from Windows 10 (1803+) or Windows 11 (64-bit systems)
- Ensure you have [.NET 8 Runtime or Greater .NET version](https://dotnet.microsoft.com/en-us/download) installed. If not already installed, start the program, and you'll be prompted to download and install it.
Remember to regularly update your Windows version for optimal performance. If you're already using Windows 11 or a version beyond the minimum requirement, you should be able to run the My Tel-U Launcher without any issues.


## How can I install the SilverMation?

To install the SilverMation, navigate to the release page and select the [latest version](https://github.com/GID0317/SilverMation/releases/latest) of Listed (Recommended) or you can pick the [version you want](https://github.com/GID0317/SilverMation/releases)

![image](https://github.com/user-attachments/assets/3defea70-2af3-4f36-917d-3a43c896df13)

There are two types of installers available **Traditional Setup Wizard (.exe Variant)** and **Modern Installer Experience (MSIX, .rar Variant)**. Each type has its own advantages and disadvantages. 

- Let's start with the Traditional Setup Wizard variant. After downloading and running the installer, you will see the Setup Wizard installation window. To proceed, click the `Next` button. and follow the instructions on the way. and done you successfully installed the SilverMation. This installation variant is very Stright forward. The downside is we cannot control our app from the settings like how Modern Installer Experience variant.

<img src="https://github.com/user-attachments/assets/1accc609-7508-451e-83b3-6e75588a72b7" alt="image" width="400"/>

- Now let's continue with the Modern Installer Experience variant. This installation variant has slightly more step, but we have advantages to controls our app from the settings like resetting or repair the application and uninstall it without effort from installation dialog without opening Wizard window again. 

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/4442c31e-0987-4dd4-a021-8fef95a65a3e" alt="image" width="400"/>
    <img src="https://github.com/user-attachments/assets/a56eccfc-38f5-4e70-ac8b-d6b794173a94" alt="System Requirements" width="450"/>
    <img src="https://github.com/user-attachments/assets/5cdbb1df-3dbd-492b-85cd-dcbecba16943" alt="System Requirements" width="450"/>
</div>

After downloading, you need to extract the .zip file. This is how it will appear once you have successfully extracted the ZIP file.

![image](https://github.com/user-attachments/assets/20736e18-5f40-461c-891a-29b55f5412fe)

Next, double-click on the `SilverMation_CertificateInstaller_v1.0.0.cer` file (this allows us to install the MSIX without error). Click `Install`. select `Local Machine` on the store location, and press `Next`. When the UAC (User Account Control) dialog appears, select `Yes`. 

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/7bb38094-2e88-492b-aa55-d782f7a71d0a" alt="image" width="400"/>
    <img src="https://github.com/user-attachments/assets/321086fa-e139-4a63-8ff3-0e37409d1c09" alt="System Requirements" width="500"/>
</div>

select `Place all certificates in the following store` on the store location, and Click `Browse`, then Pick `Trusted Root Certification Authorities` (it was located on the second line from the list) and press `OK`. Click `Next` and then `Finish`.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/ccd8b58c-9b85-4c0e-84c0-137ff8224d2b" alt="image" width="400"/>
    <img src="https://github.com/user-attachments/assets/25f67cdc-bf94-429e-89a8-b25e246c26a4" alt="System Requirements" width="400"/>
</div>

A message saying `The import was successful` will appear, indicating the completion of the certification step.

![Certification Step](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/ad1b4c1f-d828-4d68-b350-cde8786543fe)

Finally, double-click on the `SilverMation_Setup_vx.x.x.msix` file and press `Install`. Once done, you have successfully installed the SilverMation!
If you encounter an error during installation, it may mean something went wrong in the certification step, so please follow the steps carefully.

<img src="https://github.com/user-attachments/assets/d1ed9846-ba83-494b-b22a-24101c2bcf2c" alt="image" width="500"/>

## Running the Application

If you've successfully installed it, it will look like this. You can find it in the `Desktop`, `Start menu Recommended section` and in the under the `All Apps` section.

<img src="https://github.com/user-attachments/assets/f0f3d043-bfe2-4968-a237-9660a2a84bb3" alt="image" width="500"/>

<img src="https://github.com/user-attachments/assets/bae70f80-9eab-4eeb-8fc7-0c4f4cd2b0ee" alt="image" width="100"/> Congratulations You should now have SilverMation installed! If you encounter any issues, please submit a [Bug Report](https://github.com/GID0317/SilverMation/issues/new/choose)! 
