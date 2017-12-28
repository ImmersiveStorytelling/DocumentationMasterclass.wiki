## SSD  
Place your projects on an Solid Sate Drive if possible.  
Because of the heavy load on your hard drive, it may be possible that a normal HDD will be a bottleneck for the project. Your videos will not play smoothly and will lag.  
***
## 25 fps vs 29.97 fps  
When you shoot a video with tihe Garmin cameram it will record in 29.97 fps, wich is an American standard.  
When you convert the .mp4 file to a .hpv file, you should pay attention to that.  
You have two possible solutions:  
  1. In the HPVCreator-tool, you choose an fps of 30. Because you can't choose 29.97m the video will be played a little faster, but you won't be able to see that normally.  
	2. In Unity, you can set the speed of the video to 1.1988 to match the exact speed of the original video. You can do this through the HPV_Manager.  
***
## Ubuntu sub-system  
When you are running a Windows 10, use the built-in Ubuntu sub-system for converting the videos with FFmpeg.  
It seems to be running faster than in Windows' command prompt.  
***
## Time  
The converting of (big) videos takes quite a lot of time.  
Takes this into account!  
If possible, let your computer just convert the files over night.  
You can for example couple the ffmpeg-commands so that it'll convert all your videos at once.  
`ffmpeg -i video1ToConvert.mp4 -f image2 /pathToFolder1/nameOfImageSequence1-%06d.png && ffmpeg -i video2ToConvert.mp4 -f image2 /pathToFolder2/nameOfImageSequence2-%06d.png`  
When the first command is completed, it will automatically begin to convert the second video (the second command, after the &&_ 
***  

