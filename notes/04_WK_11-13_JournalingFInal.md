# Week 11
## Entry 1
![alt text](image-8.png)

Testing visuals in Blender renders for Task 3 pitch documents. Personally I have found previsualisation the best way to think through the users experience. Likely I will need another value output for /movement or /movepulse from TouchDesigner currently it is a hard balance visual responsiveness and clarity without being too obvious as Im being careful to not gamify the interaction too much. Typically I like to be clear with any instruction though I like the idea of people treating the installation with curiousty and experience.

***

***
![alt text](image-7.png)



![alt text](image-9.png)

The postprocess material is becomming quite dense, I paired back the base material to be simply flat. however the pulses and blips do work as an indication of a binary stressor in the scene. Other stressors are kept to the 'Anxious' periphy.

Will look to push the material to be the 'white' band fill and have harsh black lines (will likely need another layer that pushes the edges to white)

---

![alt text](image-5.png)

The grand grand idea for more pole coordinates tracked by users detected, one skeleton is selected (no control over this mediapipe) However I feel that works if the banding would show and interfer with the pattern intensity values, increasing stripping or even appearing (up to 3) would be interesting group dynamic.
It still holds a lot of relevance as Anxiety, and social anxiety adds to the pressure.

From the previsalations and Cave2 tests the panding isn't as overwhelming as I first thought, I will need to revisit some of the litrature to make sure the final banding is doing its work.
---

# Week 12
## Entry 1

![alt text](image-6.png)

Post processing effects are very powerful in Unreal, though using them can tend to dull the effect.

Safezone pocket works, there is a lot of visual information in these layers which means it has to be fairly simple (the effect) otherwise it is lost.

## Entry 2
Lerp(rest, peak, SocialLoad) 

# Week 13
## Entry 1

Audio has been implemented but it is a simple mix of Supermarket noises layered into one .wav file. 
In reality with more time Audio is such a massive part of the work, recording actual Supermarket audio and layering it in Unreal would be great given more time. 

https://www.checkhearing.org/pulsatiletinnitus.php

![alt text](image-10.png)

Pulsatile Tinnitus has a webtool I can reference for my audio. Has MP3's that can also be *downloaded (its paid but would be an easy recreation).

1. Heartbeat increasing on a down pitch seems good
2. Hum has a heatbeat but with static, likely better. Pitching up and having loudness fluctuation is also very interesting and for a version 2.0 
3. 'Continuous' is really great also. High speed with loudness flucation creates a really interesting effect.

```
BPM   = Lerp(60, 120, SocialLoad)
Pitch = Lerp(0, +a few semitones, SocialLoad)
```

Straight Heartbeat is probably the most effective at increasing pressure.

![alt text](image-11.png)

Ambient sound can get this class in the level Blueprint, currently wired in with Driftspeed and Driftradius as that is the Start of the interacation 'Person Detected'.

![alt text](image-13.png)
![alt text](image-14.png)

Happy pulse clears the banding, is based on movement intensity.

## Entry 2

Testing interaction, unable to drive up to the The Sunshine Coast however Toby Gifford was kind enough to test for me. Feedback was the interaction works (keybindings are hooked up wrong for configuration will need to be fixed).

Movement jumps a lot on the Dopamine pulse, likely the same behaviour of mediapipe losing wrists (jumps around and aproximates which causes a large spike). Will need a way to cut off the high bands of movement however likely fine for now.