---
order: 7
---


## **Shadow Ball Charge Mechanics**

_Credit to Chandy for the writeup, credit to Yung Skitty, VVonders and mkp for research_

Assuming you press b on frame 1, Shadow Ball becomes cancellable or throwable on frame 17. The charge hitbox appears on frame 18, meaning a frame perfect cancel will prevent the charge hitbox from appearing. The charge hitbox is always the same size regardless of how much charge you have stored. During the first "loop" of the charge hitbox, the hitbox is active for 2 frames and then disappears for 2 frames, but subsequent loops have the hitbox active for 3 frames and then inactive for 2.
For example:

| Frame | Info | 
| :--: | :--------: |
| 1 | press B to initiate charge |
| 2-16 | forced charge start-up |
| 17 | last frame of start-up (cancel or throw possible) |
| 18 | charge hitbox active |
| 19 | charge hitbox active |
| 20 | charge hitbox inactive |
| 21 | charge hitbox inactive |
| 22 | charge hitbox active |
| 23 | charge hitbox active |
| 24 | charge hitbox active |
| 25 | charge hitbox inactive |
| 26 | charge hitbox inactive |
| 27 | charge hitbox active |
| 28 | charge hitbox active |
| 29 | charge hitbox active |
| 30 | charge hitbox inactive |
| 31 | charge hitbox inactive |

![](https://i.ibb.co/3Tmf7Gf/ssss.png)

The frame data for throwing Shadow Ball is exactly the same regardless of charge level. Assuming you press B on the first possible frame (17), you will enter the throw animation without any charge hitboxes appearing. The first active hitbox for the thrown shadowball appears on frame 26. Fully charged shadowball does not require a second B press, and will automatically transition into the throw animation after the 17 frame forced wind-up.

| Frame | Info | 
| :--: | :--------: |
| 1 | press B to initiate charge |
| 2-16 | forced charge start-up |
| 17 | last frame of start-up (press B again to throw) |
| 18 | throw animation starts (if no throw, charge hitbox appears) |
| 19-25 | throw animation |
| 26 | thrown ball hitbox appears, recoil pushback applied |
| 27-41| throw wind-down animation |
| 42 | Mewtwo is actionable |

Pressing L, R or Z on Frame 17 will cancel Shadow Ball before the charge hitbox appears. The cancel animation lasts for 8 frames, after which Mewtwo becomes actionable.

| Frame | Info | 
| :--: | :--------: |
| 1 | press B to initiate charge |
| 2-16 | forced charge start-up |
| 17 | last frame of start-up, press L/R/Z to cancel |
| 18 | cancel animation starts (if no cancel, charge hitbox appears) |
| 19-25 | cancel animation |
| 26 | mewtwo is actionable |

For combo purposes, it’s often advantageous to delay your charge cancel for at least one frame so that the charge hitbox comes out on frame 18. The first cycle of the charge hitbox only lasts for 2 frames before it disappears, so the optimal timing to input your cancel is either on frame 18 or 19. Canceling on 20 or 21 will not extend the window for landing the charge hitbox, and just makes it harder for you to follow-up afterwards.

## **Charge Levels**

Shadowball will not accumulate any charge if you cancel it between frames 18 and 34. It will only advance to the next level of stored charge at frame 35. Starting with uncharged, this cycle can be repeated up to 7 times before achieving full charge.
Uncharged shadowball deals 3% damage, with 15 base knockback and 35 knockback growth. Each subsequent level of charge increases base knockback and knockback growth by 5. All levels of charge have a launch angle of 361 (Sakurai angle). Complete data for each level of charge is as follows:

| Charge Level | % done | Base Knockback | Knockback Growth|
| :--: | :--: | :--: | :--: |
| Uncharged | 3 | 15 | 35 |
| SB1 | 5 | 20 | 40 |
| SB2 | 8 | 25 | 45 |
| SB3 | 11 | 30 | 50 |
| SB4 | 14 | 35 | 55 |
| SB5 | 17 | 40 | 60 |
| SB6 | 20 | 45 | 65 |
| SB7 (Full Charge) | 25 | 50 | 70 |

As more charge is accumulated, M2 will receive incrementally more recoil pushback from throwing the shadowball. Aerial pushback is double grounded pushback. 

Your grounded grounded velocity is:

Charge Level  * 0.2 - friction. 

Aerial pushback velocity is:
Charge level * 0.4  - Air friction. 

(Charge level is indexed by 0, meaning baby shadowball produces no pushback) 

## **Shadowball Trajectory**

When the shadowball is spawned (i.e. when the thrown ball hitbox first becomes active), it chooses a random trajectory between 45 and -45 degrees from horizontal. Every 12 frames thereafter, the shadowball will embark on a new axis of oscillation.

The object that the shadowball hitbox is attached moves at a constant rate in the x direction however the hitbox itself oscillates on an axis relative to that object. In the game files the object is called a JObj or joint Object its also commonly called a bone. It's like how your base position/ECB can differ from where your model actually is.

As you can see in this gif, the hitbox moves in a 12 frame cycle, 6 frames forward and 6 frames back before changing direction. The speed at which it oscillates is random and decided when you throw the shadowball. This random oscillation speed can be between 2.0 and 3.0 Mm/s.

The change in oscillation velocity is always 1/6 the initial velocity so that by frame 6 the current velocity is 0, and then by frame 12 its back to its initial position relative to the JObj/bone it is attached to. After 12 frames a change in angle between +/-45deg  is rolled and a random whooshing sound effect gets played.

![](https://cdn.discordapp.com/attachments/198509058305556480/855449581617938472/shadowball.gif)

This gfy further illustrates the random initital trajectory with which shadowball can be thrown:

https://media.cookbook.gg/61d4b13e10b4761b0691505d/64c0282176487479d1a9be53.mp4