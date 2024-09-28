To use certain Python packages on Windows, you need to install some extra tools as detailed on the Python website [here](https://wiki.python.org/moin/WindowsCompilers). These tools help Python build (compile) packages that need it. Here's how to install these tools:

## Step 1: Download the installer

1. Go to the Visual Studio downloads page: [https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/)
2. Look for "Visual Studio 2022" under the "Community" edition.
3. Click the "Free download" button under Visual Studio Community 2022.
4. Your browser will download a file named something like "VisualStudioSetup.exe".

## Step 2: Start the installation

1. Find the "VisualStudioSetup.exe" file you just downloaded (usually in your Downloads folder).
2. Double-click this file to run it.
3. If you see a message asking "Do you want to allow this app to make changes to your device?", click "Yes".
4. Wait while the installer prepares. This might take a few minutes.

## Step 3: Choose what to install

1. When the Visual Studio Installer window appears, stay on the "Workloads" tab.
2. Scroll down this list until you find "Desktop development with C++".
3. Click the checkbox next to "Desktop development with C++".
4. On the right side of the window, you'll see a list of optional components.
5. Make sure these two items are checked:
   - "MSVC v143 - VS 2022 C++ x64/x86 build tools"
   - "Windows 10 SDK" or "Windows 11 SDK" (depending on your version of Windows)
6. You can uncheck all the other options to save disk space if you want.
<br><br>
![image](https://github.com/erew123/screenshots/raw/main/pythonrequirementswindows.jpg)

## Step 4: Install

1. At the bottom right of the window, you'll see how much disk space this will use (usually between 5-7 GB).
2. If you're okay with this, click the "Install" button at the bottom right.
3. Wait while the tools install. This could take 10-20 minutes or more, depending on your internet speed and computer.
4. You might see a message asking you to restart your computer. If so, save any work you have open and click "Restart".
5. When it's all done, you'll see a message saying the installation is complete.