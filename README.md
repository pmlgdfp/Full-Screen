# Full Screen

EuroScope in full screen with the F11 key.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Full-Screen-Manual-EN.pdf)

![Full Screen](images/full-screen.png)

## Install and use, in short

1. Download [`Full-Screen-Setup.exe`](download/Full-Screen-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Full-Screen.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. Click the radar and press <kbd>F11</kbd>.

## Introduction

### What it is

**Full Screen** removes the title bar of Windows and the menu bar of EuroScope, so that the radar fills the whole screen. The same key brings them back.

### What it is for

- Have more room for the radar.
- Cover the taskbar while you control.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Full-Screen-Setup.exe`](download/Full-Screen-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`Full-Screen.zip`](download/Full-Screen.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`Full-Screen.dll`](download/Full-Screen.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **Full-Screen-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **Full-Screen.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Full-Screen.dll**.
3. Click **Full Screen** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **Full-Screen.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **Full Screen**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

## On the radar

### Before and after F11

![Before and after F11](images/full-screen-numbered.png)

## Step by step

### Full screen

1. Click the radar and press <kbd>F11</kbd>.
2. The radar now fills the monitor where the EuroScope window is.
3. <kbd>F11</kbd> again goes back to the size you had.

### Using the EuroScope menus

1. Press <kbd>F11</kbd>, change what you need (**CONNECT**, **OTHER SET**...) and press <kbd>F11</kbd> again.

## Commands

| Command | What it does |
|---|---|
| `F11` | Switches full screen on and off. |
| `.LFRFULL` | The same, typed on the command line. |

## If something goes wrong

| Problem | What to do |
|---|---|
| The menu bar of EuroScope is still visible. | In **OTHER SET** > **Plug-ins...**, move the display you use to the list **Allowed to draw on types**: this is how the plug-in knows the height of the bar. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Full-Screen/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Full-Screen
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
