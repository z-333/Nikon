# Nikon Film Picture Controls · Version 2

Version 2 includes 72 film presets from 23 manufacturers for Nikon cameras that support custom `.NCP` Picture Controls. The presets have been rebuilt for closer matches to the original film stocks, with revised tone curves and stock-specific colour or monochrome settings. Start with the descriptively named files in the `Named/` folder. Preview the films in NX Studio, then take your nine favourites into the camera.

## 1. Preview up to 150 films on one NEF test image

1. Unzip the collection on your computer. Keep the manufacturer and film-stock names on the files in `Nikon_Film_Profiles_v2/` so you can find your favourites again.
2. In **NX Studio**, choose **Custom Picture Control → Import Custom Picture Control → Import from file**. Import your choice of 150 presets from `Nikon_Film_Profiles_v2/`. NX Studio can hold **150 custom Picture Controls in total**. Any you already have installed count toward that limit.
3. Open one Nikon RAW (`.NEF`) photo you know well. In **Adjustments → Picture Control**, choose **Camera compatible** if needed, then select an imported film by name. To preview the next film, choose it from the same menu. Keep exposure and white balance fixed so you can see what each preset changes.
4. Write down the names of your nine favourites. For a quick comparison, look at the same three details each time, such as skin, a deep shadow and a bright highlight. To audition the remaining 33 films later, make room by removing presets you have already reviewed from NX Studio. Keep their original files in `Nikon_Film_Profiles_v2/` for re-import.

   TIP:  You can import the presets all at once by selecting multiple files.  

[Nikon NX Studio guide to importing custom Picture Controls](https://www.nikonimglib.com/nxstdo/onlinehelp/en/copy_custom_picture_controls_50.html)

## 2. Rename the nine memory-card copies

**This renaming step is essential for camera import. Use the nine filenames below exactly as shown.** NX Studio accepts the descriptive filenames. For the memory card, use `PICCON`, two digits including the leading zero, and a single `.NCP` extension.

1. On your computer, create a new folder called `NIKON`. (already made in the archive.  Inside it, create a folder called `CUSTOMPC`. (This is already done in the uncompressed archive)
2. **Copy** your nine selected files from `Nikon_Film_Profiles_v2/` into `CUSTOMPC`. Rename only those copies. For example, if ADOX Scala 50 is your first choice, rename its copy from `ADOX-Scala 50.NCP` to `PICCON01.NCP`. The film name is stored inside the file and will still appear in the camera menu. In the decompressed archive, I've added the NIKON/CUSTOMPC/PICCON01.NCP as an example.
3. Use each of these names once. Turn on filename extensions in Finder or File Explorer so you can check for an accidental double extension such as `PICCON01.NCP.NCP`.

```text
PICCON01.NCP
PICCON02.NCP
PICCON03.NCP
PICCON04.NCP
PICCON05.NCP
PICCON06.NCP
PICCON07.NCP
PICCON08.NCP
PICCON09.NCP
```

4. Copy the `NIKON` folder to the **root of the memory card**, alongside `DCIM`. If the card already has a `NIKON` folder, copy the nine files into its existing `CUSTOMPC` folder. Back up any same-named presets you want to keep before replacing them. The first file's path on the card should be **`NIKON/CUSTOMPC/PICCON01.NCP`**.

## 3. Import the films and choose one for shooting

Insert the card in the camera. Open **Photo shooting menu → Manage Picture Control → Load/save → Copy to camera**. Select a film, choose a custom slot and confirm. Repeat for the other eight. Menu wording can vary by camera. The number in the filename identifies the card file. You choose its destination slot during import.

To shoot with a film, open **Set Picture Control** and select its name. Importing makes the film available. Selecting it here makes it active for your next photograph.

## 4. What you see on the camera, in NX Studio and in Lightroom

**You can shoot RAW only and still use the preset when using Nikon NX Studio. The preset carries over nondestructively.** Also note, the playback image in the camera shows the selected film look. This also works in RAW + JPEG and JPEG-only modes. What happens next depends on which file you open.

Pro-tip: In the CUSTOM SETTING MENU, option d9 "Apply settings to live view" can make your film preset show up in live view when lining up the shot.  This is handy if you want to adjust lighting and such to achieve the maximum effect for your creative vision.

| Capture setting | What the camera saves | What happens when you open it |
| --- | --- | --- |
| **RAW only (NEF)** | The raw sensor data, the recorded Picture Control and a rendered preview. | NX Studio can display the film look using **Picture Control → Recorded Value**. You can keep it, change it, or export the finished image as JPEG or TIFF. |
| **RAW + JPEG** | A flexible NEF and a separate JPEG with the film look permanently rendered. | Use the JPEG to share the camera look immediately. Open the NEF in NX Studio whenever you want to change the film or adjust the rendering. |
| **JPEG only** | A JPEG with the film look permanently rendered into its pixels. | The look travels with the JPEG into Lightroom and other viewers. You can edit the JPEG further, but it contains no raw capture from which to remove or switch the original preset. |

**Adobe Lightroom renders a NEF using its own raw profile and defaults.** It generally does not apply the custom Nikon film preset. On import, Lightroom may briefly show the camera's embedded preview before displaying its own rendering. Even a NEF shot with a black-and-white preset can open in colour. For Lightroom or another editor to show the Nikon look reliably, open the camera JPEG or export the NEF from NX Studio with **Recorded Value** selected. Choose TIFF for further editing or JPEG for sharing.
