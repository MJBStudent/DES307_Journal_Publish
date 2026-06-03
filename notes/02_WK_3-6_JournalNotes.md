# Week 4 
## Entry 1

### measuring the crowd

A core part of anxiety in non-places is sensory: the visual noise of brands and products, the beeps of registers, trolleys clanging. Those are external. But anxiety also has an internal dimension — the lone struggle, the work of keeping up appearances — that's harder to externalise.
The ideal version of the project currently called 'Hello Stranger' makes both visible at once. Each person in the CAVE2 spawns a proximity sphere — a small bubble of "okay" projected onto the environment around them. Inside their bubble, the world is calmer. Outside it, in the periphery, the corruption builds. This mirrors the actual experience: when you're anxious, you tunnel-vision. Your immediate field shrinks to a manageable bubble while the edges of perception fill with movement and threat.

![alt text](../images/FaceCounter.png)

Each person's movement controls the size and integrity of their own bubble. More people in the space pushes up the global SocialLoad — anxiety grows faster — but each person can only manage their own bubble. The pressure is shared, the agency isn't. Visitors feel the room get worse without knowing why. They might assume it's about them.
At full overload, the bubble itself starts failing — the edges close in, until the periphery dancing is all there is. The light snuffs out. There is no calm space left, only the management of how fast it collapses.
It feels like you're suffocating.

### (equirectangular) ###
Projecting at this aspect ratio could be difficult. 9:1 doesn't capture a 320 panaromic like I had hoped.

16:9 might work better here even if its not 'correct' ratio

HighResShot 8000x500
Very valuable command from unreal!


# Week 5
## Entry 1 

![alt text](../images/image-12.png)


The second test in Cave2 was purely to test if the cave computer could run a packaged build of the project as converting it to 5.5 was suprisingly hard given a shift to post process effects pivot.

Continuing on 5.7 does have risk (can't troubleshoot on the spot) 
However I might ask Dr Toby Gifford about the possibility of upgrading the engine RE: Cave2 , certainly in an ideal world the package works quite well and is the only thing needed to execute.

Since the OSC reciever worked, I began thinking more about the environment and essentialy the design brief, what am I trying to achieve, why is this interesting for the Cave2, is it flexible, who is my audience.

The last is an interesting one, the more I look into anxiety and listen to podcasts on the matter it is a suprisingly isolating thing given how prevelant it is and does not discriminate accross any level of society or walk of life. 

This can create a thread of connection and community about unseen struggles but how commonalities in visual discomfort are shared, even just the cool engineering of these types of projects but also  for me is purely awareness. Awareness and exploring the mechanisms of Anxiety maybe even admitting it as an issue for myself is selfish, however I don't know how to design something that doesn't hav

![alt text](../images/image-13.png)

Having the stack working brought me back to the visuals faster than I was anticipating. Currently it isn't o not Overwhelming, or creating visual strain. I liked the fragment shader but as electric stressors, However it wasn't really an interaction if there is a barely perceptable interaction, I doubt it would be discovered organically.

---

I wanted to ground the visual language and simplify it, Bridget Riley has some stunning examples which really confirmed to me the idea of zebra striping as the effect - e.g the scene becomes discombobulating

![alt text](/images/image-15.png)

So this works, and is interesting how migrane inducing this effect could be but I need to clarify my messaging and not throw too many ideas into the installation, being simple should be a core tenant.

Zebra striping was easy enough to  this does make sense as pershader would be exensive, but since the poles are created and the banding generated it should extend beyond the actual material (what the shop is made of) to something a bit more inexplicable there but not there in the world invading a persons perception of the world as an emotional state, not a literal this is what I 'see' but this is what I feel.

Creating this in Unreal took some time however solved an interesting problem that had been creeping up, where the environment is that zebra striping discomfort comes from movment. I really do not want to have a looping camera as that turns it into more of a theme park ride, where I want an exploration of a synthetic space.

![alt text](../images/DES_backtoback.png)

When testing this on a TV (22nd I was unable to test at Cave2) stillness wasn't uncomfortable but the poles moving are, concentric bands of influence really fit with more organic human energy, these spheres of influence or bands could crunch or tighten with frequency and intensity based on the amount of faces detected in a scene.
This has a comfortable nod to the pressures of people witnessing you in this environment adds pressure, but is a spiral of often 'imagined' things in the periphy a freeze response.

![alt text](../images/WK_3-6_paintover.png)

 
Idrew the scene at maximum overload to see what was happening visually, and noticed the calm zone in the centre I'd painted instinctively — the design rearranged around that observation

Doing screencapture draw overs are a quick way to try and develop the visual language. Interestingly it has retianed a lot of elements that I thought would be placeholder (pastel purple substrates) but these kind of layers are interesting in hte way the binary 'bleeps' and 'blops' are simply squares, but create a foggy depth as the 'pulse' radiates out and fades (computer, shifting binary pressures of money) they appear on the rooms surface, but are only really revealed by the anxiety banding which is more human and not of the this space but more esoteric in nature, moving it more towards these things are there, but how much they affect different people varies.

Experimenting a lot with softer water ripples, but when drawing over the captures it really did become clear that less is more, trying to throw to many interactions or visual language in one space would just be confusing.

Creating a drawover was interesting as it showed the core of the interaction really is holding ground with an aproximation of a persons position in the Cave2 - what does that look like? 

This sketch has a lot going on, but the top opressive dark roof, start whites of halftone lights on the environment and perifery does reveal parts of the Ikeda eyes fragmenting below - the beeps, fluroscent builbs, pressure to get in, perform get out. The box pulses aren't bad entities watching, they just are beeps and boxes, but the pastel world we hold onto is a kind of banal respite but being clear that movement is the answer as simple as that is, the more the stress the more you have to fight it but it is managable.

## Entry 2

![alt text](image-1.png)

Really taking the time to learn some of the math and theory behind a desired effect has been really insightful, but I find I really have to write it down documenting in a journal for it to really stick.

Generally I can ask AI or online how to achieve a radiance mask which will be the centre 'calmish' grounded substrate of Anxiety Mart, attempting to capture the wear or grime is likely the most comfotable fractals you can look at, but also talk to the passage of time.

Currently unsure of how to pulse this mask.
Pastl substrate material has been created but not finalised however the space itself doesn't need to be detailed or overworked especially when the 'dirty anxiety' or 'stressors' are very noisy in themselves.

In conclusion focusing on a 'safe' zone with better feedback and clearer visual language is the best call here going forward.


# Week 6
## Entry 1

![alt text](image-2.png)

The Unreal material that drives the postprocess is getting highly layered. Progress has been steady, slowly shifting the effect along.

Experimenting, thinking much more about the user interaction again. Possibly a simple pulse or wobble on the 'calm' focus view would be helpful.

Will also need to look at controlling lights in Unreal with social load as well as a movement or presence value from Touchdesigner to drive the safe zone view.
