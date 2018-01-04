## Ending of each shot

On default, a video in a sphere will keep looping if nothing happens. This can be quite inconvenient for stories. 

For example, when you have a shot of one minute long awhere a lot of thing happen and the program waits for the user to turn around, it may well be possible the user doesn't has the reflex to look to the correct angle. If then the minute finishes, the movie will start over. This is something that may not happen.

A solution for this is to make sure that for every shot you record you end with a static end, so that when the video ends, the program sets it on pause. This way the video won't be played over and nothing changes untill the user looks towards the correct angle out of boredom.

## Ending of the Project

Don't forget to include a proper ending to the story, so that when the last video ends, it doesn't start over again.

## Too small angle to detect

When you're using an angle too small to detect wether the user has looked at a certain direction, it may not be detected at certain moments. Make the detection angle wide enough.

A good idea is when setting an angle to look at, to detect between +10° and -10° of that angle.

## Changes on the ground when switching shots

Not only can you look sideways, but also upside and down. Be careful when recording two different video's with changes, that nothing right under the user changes since it can be seen from there. 

## Adjusting Variables on Running Time

When you are running the program, you can adjust variables in Unity. By stopping the program, the variables will reset back to the variables to those when it started. So whenever you have to adjust a variable permanently, you have to do this when the program is not running.