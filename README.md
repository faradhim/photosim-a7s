# DRJS PhotoSim: film looks for the Sony a7S

PhotoSim is a camera app for the original Sony a7S (ILCE-7S). You wind through a strip of film canisters, press Center, and the camera shoots with that film's look, both in live view and in your JPEGs.

> **Beta, looking for testers.** PhotoSim is unofficial software that runs with full system (root) access on your camera. It has only been used on one a7S, on firmware 3.20. Read [Before you install](#before-you-install) first. You use it at your own risk.

| Tri-Pan 400 | Portrait 400 |
| --- | --- |
| ![Tri-Pan 400 selected](images/tri-pan-400.png) | ![Portrait 400 selected](images/portrait-400.png) |
| **Velvet 50** | **K-Chrome 64** |
| ![Velvet 50 selected](images/velvet-50.png) | ![K-Chrome 64 selected](images/k-chrome-64.png) |

![Loading a film](images/loading.gif)

*These pictures come from the app's own drawing code, run on a computer. Colors on the camera's screen look coarser. The sample photo only previews each look; it is not a photo taken with the app.*

## The looks

| Look | What to expect | Exposure tip |
| --- | --- | --- |
| Tri-Pan 400 | Classic fast black and white, with lighter blue skies and darker greens | |
| Portrait 400 | Soft color negative, warm skin tones, gentle highlights | |
| Velvet 50 | Very saturated slide film with deep blacks, for landscapes | Try -1/3 to -2/3 EV |
| K-Chrome 64 | Vintage slide film with rich reds and dense shadows | Try -1/3 EV |
| Stock | The camera's own color, with no look applied | |

The looks are modeled on film manufacturers' published data sheets. They set the camera's tone curve and color matrix, so they are approximations, not exact copies of a film.

## Download and install

1. Get the latest `.apk` from the [Releases page](../../releases).
2. Follow the [install guide](INSTALL.md).

## Supported cameras

| Camera | Firmware | Status |
| --- | --- | --- |
| Sony a7S (ILCE-7S) | 3.20 | Beta |
| Anything else, including the a7S II and a7S III | | **Not supported. Do not install.** |

## Before you install

- **Root access.** PhotoSim changes the image processor's settings and patches the camera's running software in memory. That is how it changes the look, and it is why the camera model and firmware must match.
- **The look is temporary.** It lives in memory only. PhotoSim does not write to the camera's firmware, and turning the camera off returns the picture to stock.
- **What stays.** The app, and small files in its own folder such as its log, stay on the camera until you uninstall it.
- **What could go wrong.** A bad memory change could freeze or crash the camera. If that happens, take the battery out, wait a few seconds and put it back. Nobody can promise that is always enough. Don't try PhotoSim just before a shoot you can't repeat.
- **Warranty.** Unofficial software may affect your warranty or service options.
- **Privacy.** PhotoSim has no ads and no data collection, and it does not request internet permission.

## Known issues

- In versions before 0.72, the sample photo in the app showed color bands in the sky. Since 0.73 it has a new photo made for the camera's screen, which has not yet been confirmed on a camera.
- Version 0.74 has a new screen and loading animation. They have only run in a simulator so far, so winding may look less smooth on the camera.
- The camera's own MENU button may need two presses after you load a film. The first press can simply close PhotoSim.
- Once PhotoSim is closed, the look stays on only until the camera next sleeps. Open the app and load the film again.

## Report a problem or a result

Open an [issue](../../issues) and choose the beta test report. "It works" reports are useful too.

## Source code

The source code is not published here at the moment.

## Credits

PhotoSim was built with the help of an AI assistant. It builds on work by voxivoid, ivica00 and ma1co, whose projects are listed with their licenses in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Sample photo in the screenshots and the app: photo by DRJs Photography, resized and re-colored to preview each look.

PhotoSim is not affiliated with or endorsed by Sony or any film manufacturer. Sony is a trademark of its owner and is used here only to say which camera the app is for.
