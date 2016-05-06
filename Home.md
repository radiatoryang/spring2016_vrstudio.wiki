#### This is a course respository for the NYU Game Center class "VR Studio", Spring 2016
#### DO NOT EDIT THIS SECTION

### VR INSTALLATION PROCESS / TROUBLESHOOTING
https://github.com/radiatoryang/spring2016_vrstudio/wiki/VR-installation-process-and-troubleshooting

***
***

# FINAL PROJECT DELIVERABLE DUE 5/16, submit via Slack message
- make a standalone build (Windows if you are on Windows, OSX if you are on OSX, APK if you are on Android, etc) -- put it all in a .ZIP file
- write 2 short paragraphs: (1) description of your thing, (2) your process (e.g. "first I prototyped the eyeball, but playtesters said it made them sick, so then I changed the eyeball to go slower...")
- record a video of your VR game (use OBS; make sure you have both a webcam view of user wearing VR + in-VR view)... it is also recommended that you TALK A LITTLE in the video
- tell me if you want written feedback on your project; if you say nothing, I will assume "no"


***
***

# WEEK 13 homework, due May 2

### READ: Hamlet on the Holodeck, second half of Ch. 5 (pg 140-153): https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-14:-Hamlet-on-the-Holodeck-ch.-5B-(pg-140-153)

### REMINDER: WE HAVE 2 WEEKS LEFT IN THE CLASS!

### DEVELOP: HAVE A MORE TESTABLE PROTOTYPE NEXT WEEK; BEGIN CUTTING FEATURES AND SCOPING-DOWN

***

# WEEK 12 homework, due April 25

### READ: Hamlet on the Holodeck, first half of CH 5, p. 126-139 (~~reading notes wiki link forthcoming~~ oops I forgot, ummm we'll figure something out)

### DEVELOP: show progress on Monday, playtest on Wednesday; guest speaker probably coming on Wednesday but still waiting for confirmation

***

***

# WEEK 11 homework, due April 18

### READ: ["A Rape in Cyberspace" by Julian Dibbell](http://www.juliandibbell.com/articles/a-rape-in-cyberspace/) (CONTENT WARNING: descriptions of sexual assault + internet harassment)
* ADD SOME READING NOTES HERE: https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-12:-A-Rape-in-Cyberspace

### DEVELOP: show progress on your final project

### ANNOUNCEMENTS:
- no class on Wednesday (April 20)
- GUEST SPEAKER WILL PROBABLY BE HERE ON APRIL 27 (WEDS) but we're still working out the details

***

***

# WEEK 10 homework, due April 11

### code from class this week
* [RobertWater.shader](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week10/Assets/RobertWater.shader)

### DEVELOP: show some progress on your final project
* this can be a sketch or detailed plan
* this can also be a prototype in Unity

### READ: Hamlet on the Holodeck Ch. 4B (second-half of chapter)
* ADD A 50-100 WORD NOTE ENTRY: https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-11:-Hamlet-on-the-Holodeck-ch4B-(p-110---125)

***
***

# WEEK 9 homework, due April 4

### code from class this week
* [DanceLayerDemo.cs code](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week09/Assets/scripts/DanceLayerDemo.cs)
* [Director.cs code](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week09/Assets/scripts/Director.cs)

### READ: the FIRST HALF (p.97-109) of Hamlet on the Holodeck ch. 4 "Immersion" (see Slack for PDF)
- fill-in a "notes" entry on the class wiki https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-10:-Hamlet-on-the-Holodeck,-ch.-4-A-(pg-97-109)

### DEVELOP: a short *gaze-triggered* scripted sequence with humanoid figures
- you can build off your scene from last week, but it'll probably be faster to start from scratch
- use the "gaze trigger" HMD-based raycasting ([RaycastTrigger.cs code](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week04/Assets/scripts/RaycastTrigger.cs)) to let the player progress through the sequence
- have at least 1 character walk around, ideally using the NavMesh techniques we learned
- DIALOGUE IS OPTIONAL but encouraged
- PLAYER MOVEMENT IS OPTIONAL

***
***

# WEEK 8 homework, due 3/28

## READ: ch. 3 Hamlet on the Holodeck (check Slack for PDF)
- contribute to the class wiki notes https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-08:-Hamlet-on-the-Holodeck,-Ch.-3

## DEVELOP: a very short conversation "vignette" between 2 humanoids

### create 2 rigged humanoid characters:
- build and export a character in Adobe Fuse (Creative Cloud) http://www.adobe.com/products/fuse.html
- ... or use the (free) Autodesk Character Generator https://charactergenerator.autodesk.com/
- ... or use a character from the Asset Store https://www.assetstore.unity3d.com/en/#!/search/page=1/sortby=popularity/query=category:8
- ... or use a character you made yourself in Maya etc.

### generate a short conversation (4+ lines of dialogue):
- record you and a partner, talking (you and partner can use same audio)
- ... or use text-to-speech to synthesize voice over https://www.google.com/search?q=text+to+speech+free+online&ie=utf-8&oe=utf-8
- ... or take audio from a TV show or movie

### code the choreography and movement
- for now, don't waste time on lipsync (if you are a code nerd and really really want lipsync, here's a cheap way: https://gist.github.com/wilg/12456d4bf54bcbc52b99 )
- use animator IK functions to move arms / feet around http://docs.unity3d.com/Manual/InverseKinematics.html
- use animator LookAt function to change look direction http://docs.unity3d.com/ScriptReference/Animator.SetLookAtPosition.html (remember to put it inside OnAnimatorIK(), not Update)
- trigger other scripted animations if you want, too -- get free animations from the Mixamo store
- let us "experience" the conversation, be ready to show something on Monday

***

***


# WEEK 7
# MIDTERM DELIVERABLE DUE ON MARCH 14 (MONDAY)

- make a standalone build (Windows if you are on Windows, OSX if you are on OSX) -- put it all in a .ZIP file
- write 2 short paragraphs: (1) description of your thing, (2) your process (e.g. "first I prototyped the eyeball, but playtesters said it made them sick, so then I changed the eyeball to go slower...")
- record a video of your VR game (use OBS; make sure you have both a webcam view of user wearing VR + in-VR view)... it is also recommended that you TALK A LITTLE in the video

## TO TURN IT IN: message it all to me on Slack

***
***

# WEEK 6
- playtest on March 7 (Monday)
- short presentations / public stuff on March 9 (Wednesday)
- deliverable (Standalone builds + 1 video + 1 screenshot + 1 paragraph description) due on March 14 (Monday)

***
***

# WEEK 5, due Feb 29
code from class:
- [MouseLook.cs (simple)](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week04/Assets/scripts/MouseLook.cs)
- [RaycastPaint.cs](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week04/Assets/scripts/RaycastPaint.cs)
- [RaycastTrigger.cs](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week04/Assets/scripts/RaycastTrigger.cs)
- [VRUtility.cs](https://github.com/radiatoryang/spring2016_vrstudio/blob/master/week04/Assets/scripts/VRUtility.cs)

### work on midterm prototype
- next week, bring a midterm prototype in Unity to test in class (remember: this is due in TWO WEEKS, do not make a big project) -- BE READY TO TEST *SOMETHING* WITH YOUR CLASSMATES

### read game feel ch. 1 + ch. 9
- read (or skim, at the very least) Game Feel ch. 1 and ch. 9 (check Slack #general for PDFs)

***
***

# WEEK 4, due Feb 22

### read Oculus Best Practices https://developer.oculus.com/documentation/intro-vr/latest/concepts/book-bp/

### begin midterm project: "room experience"... prototype the basic space in Unity
- what is your experience goal? (scare the player? replicate a real world space? make a theoretical argument?)
- collect reference material (visual targets, inspirations) for your midterm project into a small moodboard
- what will the interaction be? how does that fit with VR "best practices"?

***
***

![](http://cdn2-www.craveonline.com/assets/uploads/2012/06/file_191033_0_Deadmouse-Veldt-642x362.jpg)

# WEEK 3, due Feb 15
### take at least 2 photos of the classroom (for reference)

### recreate our classroom inside Maya and let us experience it in Unity VR
- model a chair (we'll do this in lab)
- model a table 
- model the whole room (focus on proportion, color, and scale -- what details are important? you decide)
- in Unity, assign proper materials to everything (blue, white, gray; transparent glass windows; etc.)
- in Unity, make copies of the chair and tables, and arrange it like a classroom

### read a short story called "The Veldt" by Ray Bradbury http://www.veddma.com/veddma/Veldt.htm (note: this transcription is wrong, "bad" should read "had") https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-03:-The-Veldt

# WEEK 2, due Feb 8

![allegory of the cave](https://dl.dropboxusercontent.com/u/19887116/allegory.jpg)

### build a cave allegory experience in Unity
- learn about the allegory of the cave https://www.youtube.com/watch?v=Xkkarygi650 / https://en.wikipedia.org/wiki/Allegory_of_the_Cave
- using the Unity terrain tool and Environment package, build a cave and a landscape (remember: there cannot be holes in a terrain, the "cave" will have to be built out of cubes on top of a terrain) http://docs.unity3d.com/Manual/script-Terrain.html
- the player should start in the cave, facing the wall
- the cave should have a light source, and objects moving behind the player, and casting shadows onto the cave wall http://docs.unity3d.com/Manual/ShadowOverview.html
- the player should be able to turn around and hold spacebar to leave the cave, and "achieve philosophical transcendence in the sunlight"
- MAKE SURE YOU ENABLE SHADOWS ON YOUR DIRECTIONAL LIGHT + TORCH LIGHT

### install and activate Maya 2016 (free 3 year license with @nyu.edu email address) http://www.autodesk.com/education/free-software/maya

### read Hamlet on the Holodeck ch. 1 (check Slack for PDF excerpt) and add notes to our wiki page about the reading https://github.com/radiatoryang/spring2016_vrstudio/wiki/Week-02:-Hamlet-On-The-Holodeck,-Ch-1

***

***

# WEEK 01 homework / lab, due FEBRUARY 1st (next Monday)
- sign-up on the class Slack (link above)
- bring your laptop from now on, especially on wednesday
- install Oculus runtime 0.8 (Windows) or 0.5 (OSX) https://developer.oculus.com/downloads/ (OSX users: it is highly recommended to install Windows and use that for Oculus development; talk to Kevin Spain for a Windows 7 installation USB)
- check out a DK2 from Game Center, and try to run the test scene in the Oculus Configuration Utility
- install, download, and activate Unity v5.3.1p4 http://unity3d.com/unity/qa/patch-releases
- watch + respond, Star Trek The Next Generation episode 1x15 “11001001” (free on Hulu: http://www.hulu.com/watch/441981)