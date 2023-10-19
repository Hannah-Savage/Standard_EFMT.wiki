# Standard Emotional Face Matching Task (EFMT) wiki

## Table of Contents:

## Hardware:
* Windows OS - required
* _Optional_ [Current Design Button Box](https://www.curdes.com/mainforp/responsedevices/buttonboxes/hhsc-1x4-l.html)

## Installation:
* Install [PsychoPy3](https://www.psychopy.org/download.html) 
* [Download repo zip](https://github.com/Hannah-Savage/HARIRI-Task/archive/refs/heads/master.zip) or clone repo by:

`git clone https://github.com/Hannah-Savage/HARIRI-Task.git`

## Set up the Task for your environment:
1. Modify the 'output_dir' and 'network_dir' in the following files to a folder where you would like your results to be saved. 
* Default.params
* EFMT_Practice_RIGHT_ButtonBoX_T1.params
* EFMT_Practice_LEFT_ButtonBoX_T1.params
* EFMT_ScanSession_RIGHT_ButtonBoX_T1.params
* EFMT_ScanSession_LEFT_ButtonBoX_T1.params


2. Modify the 'screen_x' and screen_y' settings in the following files .
* Default.params
* EFMT_Practice_RIGHT_ButtonBoX_T1.params
* EFMT_Practice_LEFT_ButtonBoX_T1.params
* EFMT_ScanSession_RIGHT_ButtonBoX_T1.params
* EFMT_ScanSession_LEFT_ButtonBoX_T1.params  


3. Modify the 'monitor_width_cm', 'monitor_distance_cm', 'monitor_width_pix', and 'monitor_height_pix' settings in the following files .
* Default.params 


4. Request, Download and Copy the NimStim Set of Facial Expressions files

* This task uses faces from the NimStim Set of Facial Expressions. These images are free to access, but you must apply for permission online [here](https://danlab.psychology.columbia.edu/content/nimstim-set-facial-expressions). The files currently in the EFMT/media/ have the same name, but different content, to the NimStim files. Therefore, once you have the real images place them in EFMT/media/ directory. The file tree of these images should like this:


## Running the Task:
1. Launch Psychopy3. 
2. Select the 'Runner' window.
2. Click the green '+' button to add the StimTool.py file.
3. Highlight the StimTool.py file and click the Green 'Play' button to run the script.
4. The StimTool Dialogue will open and enter:
Subject ID. Can be any string e.g. TEST 
Administrator ID. Can be any string e.g. JT
       Experiment Order - Select based on participants handedness and whether it is the out of scanner practice or the scanning session.

              EFMT_Practice_RIGHT_ButtonBoX_T1.TL - this will start up the practice session for right handed participant.
              EFMT_Practice_LEFT_ButtonBoX_T1.TL - this will start up the practice session for left handed participant.
              EFMT_ScanSession_RIGHT_ButtonBoX_T1.TL - this will start up the scan session for right handed participant.
              EFMT_ScanSession_LEFT_ButtonBoX_T1.TL - this will start up the scan session for left handed participant.

