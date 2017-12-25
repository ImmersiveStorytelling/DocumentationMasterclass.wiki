## FFmpeg
FFmpeg is a free command-line tool for converting video and audio files.  
The video files in our Unity projects have the .hpv extension while the 360°-video files are .mp4.  
We convert the .mp4 file to an image sequence with FFmpeg so we can then convert it to a .hpv file with the HPVCreator-tool. <br><br>
Using the FFmpeg-tool:
  * _Windows 10:_
    1. Open the Ubuntu-app
    2. `cd` to the location of your .mp4 file you want to convert (use `cd /mnt` to choose your HDD)
    3. Using `mkdir {folderName}` you can create a folder where FFmpeg should save the image sequences it creates
    4. The `ffmpeg -i videoToConvert.mp4 -f image2 /pathToFolder/nameOfImageSequence-%06d.png` command will start FFmpeg converting the .mp4 video to an image sequence. <br><br>
  * _Windows 8 or lower:_  
    1. Open a commandprompt
    2. `cd` to the location of your ffmpeg.exe file
    3. Using `mkdir {pathToFolder/folderName}` you can create a folder where FFmpeg should save the image sequences it creates (example: `mkdir C:\Users\eaict\Desktop\testDirectory` will create a directory called `testDirectory` on the Desktop, located on the C-drive, while our ffmpeg.exe is on the E-drive)
    4. The `ffmpeg -i videoToConvert.mp4 -f image2 /pathToFolder/nameOfImageSequence-%06d.png` command will start FFmpeg converting the .mp4 video to an image sequence. <br><br>
  * _Linux and OSX:_  
    1. Open your terminal
    2. `cd` to the location of your .mp4 file you want to convert
    3. Using `mkdir {folderName}` you can create a folder where FFmpeg should save the image sequences it creates
    4. The `ffmpeg -i videoToConvert.mp4 -f image2 /pathToFolder/nameOfImageSequence-%06d.png` command will start FFmpeg converting the .mp4 video to an image sequence. <br><br>

**NOTE:**  
On Windows 8 or lower, you should download FFmpeg from [this](https://www.ffmpeg.org/download.html) website.  
On Linux/OSX, depending on your system, it is possible you should install FFmpeg through you package manager.
***

## HPVCreator

***

## Unity

***

## SteamVR