# Video Script

This script will be the brain behind the story. It creates, detects and handles data so that the story can react and adapt. To make it more clear, we will divide the code in several pieces.

* [On Startup](#startup)
     * [Angles and Shots](#angles-and-shots)
     * [Creating Spheres](#creating-spheres)
* [Set Video](#set-video)
* [Checking Angles](#checking-angles)
* [Switch shots on direction of sight](#switch-on-direction)

## <a name="startup"> On Startup

With this script attached to the Camera Rig, it will be executed once it runs. This script will be the intelligence behind the story that will adapt to the user. 

Here we will create all the shots for the story that are needed in correct order (array; 0 = first shot) to play the story. Then we will declare the angles to look at for when to change to the next shot (if programmed to do so).

### <a name="angles-and-shots"> Angles and Shots

Since the room made it easy for us, we created an enum which made it faster for us to choose a side of the room to look to. To those sides we attached then the angle from where in the virtual reality the side was pointed to.

``` javascript
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public enum eulerAngEnum
{
    front,
    right,
    back,
    left,
    none
};

public class startUp : MonoBehaviour
{
    private GameObject obj;

    private int[] eulerAngArr = { 170, 260, 350, 80 }; //angles in degrees {front, right, back, left}

    public int cacheAmount;
    private int step = 0;
    private int numberOfShots;

    private double yAngle = 0;

    //Here we will set the side towards the user has to look to be able to switch shots
    private eulerAngEnum[] switchAngles = {
        eulerAngEnum.none,
        eulerAngEnum.front,
        eulerAngEnum.front,
        eulerAngEnum.front, 
        eulerAngEnum.none, 
        eulerAngEnum.back, 
        eulerAngEnum.none, 
        eulerAngEnum.front 
    };

    void Start()
    {
        numberOfShots = switchAngles.Length + 1;
        //makeSpheres();
    }

    void Update()
    {
        //y-angle from the direction of where the camera is pointed to (direction of sight of the user)
        yAngle = GameObject.Find("Camera (eye)").transform.rotation.eulerAngles.y; 

        /////// CODE ///////
       
        //set begin point of videos
        if (GameObject.Find("[CameraRig]").GetComponent<HPV_Manager>().getPositionMs((byte)step) == 0)
        {
            switch (step)
            {
                case 0: setFilm((byte)step, 101640, false); break;
                case 3: setFilm((byte)step, 18000, true); break;
                case 4: setFilm((byte)step, 18000, true); break;
            }
        }
    }
}
```

### <a name="creating-spheres"> Creating Spheres

On startup the program will create the shots attached with the correct shots.

``` javascript
    void Start()
    {
        numberOfShots = switchAngles.Length + 1;
        makeSpheres();
    }

    private void makeSpheres()
    {
        for (int i = 1; i < numberOfShots + 1; i++)
        {
            obj = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            obj.name = "shot" + i;
            obj.transform.localScale = new Vector3(100, 100, 100);
            obj.AddComponent<HPV_Node>();
            obj.GetComponent<HPV_Node>().filename = i + ".hpv";

            Renderer myRenderer = obj.GetComponent<MeshRenderer>();
            myRenderer.material.shader = Shader.Find("Custom/HPV/Spherical");

            if (i > 1)
            {
                if (i > 3)
                    obj.SetActive(false);
            }
            obj.transform.parent = GameObject.Find("Steps").transform;
        }
    }
```

## <a name="set-video"> Set Video

With this function we can set a video by node (number of shot), startPos (position by frames to start from), and the direction (true =  forward, false = reverse).

``` javascript
private void setFilm(byte node, int startPos, bool direction)
    {
        GameObject g = GameObject.Find("[CameraRig]");
        g.GetComponent<HPV_Manager>().seekToMs(node, startPos);
        g.GetComponent<HPV_Manager>().setDirection(node, direction);
    }
```

## <a name="checking-angles"> Checking Angles

With this function we can detect wether the user (yAngle) overlaps the angle of detection to switch shots. When detection is true, it will switch to the next shot.

``` javascript
private void checkAngles()
    {
        if (yAngle > (eulerAngArr[(int)switchAngles[step]] - 10) && yAngle < (eulerAngArr[(int)switchAngles[step]] + 10)) //angle -10° and +10° gives us an angle of 20° for detection
        {
            if ((step + cacheAmount) < numberOfShots)
                GameObject.Find("Steps").transform.GetChild(step + cacheAmount).gameObject.SetActive(true);

            GameObject.Find("Steps").transform.GetChild(step).gameObject.SetActive(false);
            if (step < numberOfShots - 2)
            {
                step++;
                setFilm((byte)step, 0, true);
            }
            else if (!lastStepStarted)
            {
                lastStepStarted = true;
                setFilm((byte)(step + 1), 0, true);
            }
        }
    }
```

## <a name="switch-on-direction"> Switch shots on direction of sight

By using the function checkAngles(), we can compare the user's angle (yAngle) with the angle to look to for switching shots, and when it's true, will switch to the next shot. The angle to look at, we setted on the [startup](#startup). Here is how we put it in code:

``` javascript
void Update()
{
        if (switchAngles[step] != eulerAngEnum.none) // only if there is an angle to look at for switching shots
        {
            if(step == 3)
            {
                if(step4Finished)
                {
                    checkAngles();
                }
            }
            else if(step == 5)
            {
                if (step5Finished)
                {
                    checkAngles();
                }
            }
            else if(step == 7)
            {
                if (step7Finished)
                {
                    checkAngles();
                }
            }
            else
            {
                checkAngles();
            }
        }
}
```



