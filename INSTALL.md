# Install and use PhotoSim

For the Sony a7S (ILCE-7S) on firmware **3.20** only. Read [Before you install](README.md#before-you-install) first.

## 1. Check your camera

1. On the camera, open **MENU** and find **Version** in the Setup tab. It must say **3.20**.
2. Check the model on the camera itself. It must be **ILCE-7S**, not ILCE-7SM2 or ILCE-7SM3.
3. Charge the battery fully and put a memory card in.

If either check fails, stop here. Do not install PhotoSim.

## 2. Install the app

PhotoSim is installed over USB with **pmca-gui**, a free tool by ma1co.

1. On your computer, download pmca-gui from the [Sony-PMCA-RE releases page](https://github.com/ma1co/Sony-PMCA-RE/releases/latest). On a Mac you may also need Sony's camera driver; see [that project's instructions](https://github.com/ma1co/Sony-PMCA-RE#macos).
2. Download the PhotoSim `.apk` from the [Releases page](../../releases).
3. On the camera, set **MENU > Setup > USB Connection** to **Mass Storage**. If the computer doesn't find the camera later, try **MTP**.
4. Close programs that might open the camera, such as photo importers and cloud backup.
5. Turn the camera on and connect it with a USB cable.
6. In pmca-gui, open the **Install app** tab. Choose **Select an apk**, press **Open apk...** and pick the PhotoSim file.
7. Press **Install selected app** and wait until it says it has finished. Do not unplug the camera while it works.
8. Unplug the camera.

To update, install the newer `.apk` the same way.

## 3. Set up the camera

- **Picture Profile:** Off
- **Creative Style:** Standard

Don't combine PhotoSim with S-Log2 or another Picture Profile.

## 4. Use it

| Control | What it does |
| --- | --- |
| Wheel | Winds to the next or previous film |
| Center | Loads the film and returns you to shooting |
| Up | Shows the credits |

1. Open **MENU > Application > Application List** and start **DRJS PhotoSim**.
2. Wind to a film and press **Center**. The loading animation plays, then the app moves to the background.
3. If you don't land on the shooting screen, press **Play**, then half-press the shutter.
4. The look should appear about two seconds after live view returns.

After the camera sleeps, the look should come back one or two seconds after it wakes. After you turn the camera off, load the film again from the app.

**To go back to normal color,** wind to **Stock** and press **Center**, or turn the camera off and on.

## 5. Uninstall

1. On the camera, open **MENU > Application > Application List > Application Management > Manage and Remove**.
2. Select DRJS PhotoSim and press the delete icon.
3. Turn the camera off and on.

## If something goes wrong

| Problem | Try this |
| --- | --- |
| The computer doesn't find the camera | Switch USB Connection between Mass Storage and MTP, try another cable, and close photo programs |
| "Communication error 100" in pmca-gui | The camera refused the install. Download the file again and retry, then report it with the full text from the window |
| The look doesn't appear | Check that live view is on, then load the film again |
| The look is gone after sleep | Open PhotoSim and load the film again, then report it |
| The camera's menu doesn't open | Press **MENU** a second time |
| The camera freezes | Take the battery out, wait a few seconds and put it back. Please report it |

Report problems on the [Issues page](../../issues).
