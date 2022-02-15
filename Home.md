# Hariri Task Wiki

# Table of Contents:
- [Hardware](#Hardware)
- [Installation](#Installation)
- [Running the task](#Running-the-task)
- [Button Mapping](#Button-Mapping)
- [Data Location](#Data-Location)
- [Placeholder Images](#Placeholder-Images)
- [Help](#Help)

## Hardware
* Windows OS - required
* *Optional* [Current Design Button Box](https://www.curdes.com/mainforp/responsedevices/buttonboxes/hhsc-1x4-l.html)

## Installation
1. Install [PsychoPy3](https://www.psychopy.org/download.html)
2. [Download repo zip](https://github.com/laureate-institute-for-brain-research/HARIRI-Task/archive/master.zip)
   or clone repo by:

   `$ git clone https://github.com/laureate-institute-for-brain-research/HARIRI-Task.git`


## Running the task
1. Open Psychopy3 Runner View
2. Click the green '+' button to add the **StimTool.py** file.
3. Highlight the **StimTool.py** file and click the Green Running man button to run the script.
4. The StimTool Dialogue will open and enter:
   - Subject ID. Can be any string e.g. TEST
   - Administrator ID. Can be any string e.g JT
   - Experiment Order - Select based on participants handedness and which session.
      - *HARIRI_Practice_RIGHT_ButtonBoX_T1.TL* - this will start up the practice session for right handed participant.
      - *HARIRI_Practice_LEFT_ButtonBoX_T1.TL* - this will start up the practice session for left handed participant.
      - *HARIRI_ScanSession_RIGHT_ButtonBoX_T1.TL* - this will start up the scan session for right handed participant.
      - *HARIRI_ScanSession_LEFT_ButtonBoX_T1.TL* - this will start up the scan session for left handed participant.


## Button Mapping
If you don't have a button box, use the keyboard mappings to press your response.
These button mappings are different for each session and each handedness.

---
HARIRI_Practice_RIGHT_ButtonBoX_T1.TL ButtonMapping:

Use HARIRI_Practice_RIGHT_ButtonBoX_T1.PARAMS file to make changes
```
Blue - 1 key
Yellow - 2 key
Green - 3 key
```
---
HARIRI_Practice_LEFT_ButtonBoX_T1.TL ButtonMapping:

Use HARIRI_Practice_LEFT_ButtonBoX_T1.PARAMS file to make changes
```
Red - 4 key
Green - 3 key
Yellow - 2 key
```
---
HARIRI_ScanSession_RIGHT_ButtonBoX_T1.TL ButtonMapping:

Use HARIRI_ScanSession_RIGHT_ButtonBoX_T1.PARAMS file to make changes
```
Blue - 'b' key
Yellow - 'y' key
Green - 'g' key
```
---
HARIRI_ScanSession_RIGHT_ButtonBoX_T1.TL ButtonMapping:

Use HARIRI_ScanSession_RIGHT_ButtonBoX_T1.PARAMS file to make changes
```
Blue - 'b' key
Yellow - 'y' key
Green - 'g' key
```

## Data Location
Default data location will be in the `C:\StimToolData\` folder.
You may also change this location by setting the **output_dir** configuration in each of the corresponding .PARAMS file.


## Placeholder Images
The image media files for this task uses emoji faces as place holder images.
The actual images can be purchased from this [link](https://www.humintell.com/product/jacfee-japanese-and-caucasian-facial-expressions-of-emotion/).

Once you have these images, place them in `Hariri/media/` directory.
The file tree of these images should like this:
```
Hariri/
└── media/
    ├── anger1cm.bmp
    ├── anger2cm.bmp
    ├── anger3cf.bmp
    ├── anger4cf.bmp
    ├── anger5jm.bmp
    ├── anger6jm.bmp
    ├── anger7jf.bmp
    ├── anger8jf.bmp
    ├── fear1cm.bmp
    ├── fear2cm.bmp
    ├── fear3cf.bmp
    ├── fear4cf.bmp
    ├── fear5jm.bmp
    ├── fear6jm.bmp
    ├── fear7jf.bmp
    ├── fear8jf.bmp
    ├── happy1cm.bmp
    ├── happy2cm.bmp
    ├── happy3cf.bmp
    ├── happy4cf.bmp
    ├── happy5jm.bmp
    ├── happy6jm.bmp
    ├── happy7jf.bmp
    └── happy8jf.bmp

```

You may also contact us for help.

## Help
If you still need additional help. Submit an issue ticket or email me at [jtouthang@libr.net](jtouthang@libr.net)