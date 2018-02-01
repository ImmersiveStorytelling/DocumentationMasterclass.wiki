This is the new and recomended way to play 360 video's in unity. The main advantage over the HPV node is not having to convert the video's into the large hpv format. The main disadvantage is the lack of a 'play in reverse' button. So if that is nessisary you will need to reverse the video with a video editor of choise 

To add the videoPlayer in Unity following steps are needed:
1. in the Unity gui  `GameObject >> Video >> Video Player`.
2. create a Render texture `Assets >> Create >> Render Texture`.
3. set the size of this texture to the size of your video.
4. create a new material `Assets >> Create >> Material`.
5. drag and drop the created render texture into the texture field of the newly created material.
6. last you should assign this material as the skybox material `Window >> Lighting >> Settings`

The shader of the Video material should be set to Skybox/panoramic

Now you can create a script in attached to the camerarig. This script should have a public variable of the type VideoPlayer so you can drag the video player into it. 

Inside this script you can now control the video player with the [Unity Video Player scripting API](https://docs.unity3d.com/ScriptReference/Video.VideoPlayer.html)

example the startVideo function 
``` javascript
private void startVideo(int num)
{
    vPlayer.url = "Assets/" + num.ToString() + ".MP4";
    vPlayer.Play();
}
```