---
order: 4
---
### Understanding the States

The move has 4 possible phases: 
- the startup (4f), the loop or active (33f), the mid-absorption (25f), and the release (12f)
  - The shortest possible empty use will be 49 frames total, with GnW becoming actionable on frame 50.
  - The shortest possible absorption length will be 74 frames total, with GnW becoming actionable on frame 75.
    - This presumes a projectile is absorbed on frame 5. After the mid-absorption animation, GnW begins the loop animation. If you exclude the startup, absorbing a projectile will always result in GnW being inactionable for 70 frames.
  - The mid-absorption animation is fully intangible, which can sometimes throw people off.
  - Turning around does not possess a unique animation like the above states, but it takes 30 frames for GnW to visually turn around, but he actually does so instantly. This means he can be facing the opposite direction even when it does not look like it. The easiest way to tell is to pay attention to the camera, as it will always try to be inclusive to the direction GnW is facing, panning outward if he faces away from the stage, and inward if he faces toward it.

- Although the release animation is 13 frames, that does not mean the 'endlag' is 13 frames from when you let go of the button. The loop animation does just that - loops for 33 frame intervals, so the release animation will only trigger in cycles of 33.
For example, if I let go of B when I'm 10 frames into a loop cycle, I still have to wait 23 frames before GnW actually stops 'holding' the bucket. Similarly, if I let go of B when I'm 32 frames into a loop cycle, then I only have to wait 1 frame for GnW to stop holding the bucket. Because of this, the recovery time on bucket can feel a bit random.


### Damage Output, & Irregularities

Damage formula is ((d x 1.5) + 5%) - Each absorbed projectile will be multiplied by 1.5, and then the final damage output of the bucket attack will have 5% added onto it.
For example, Fox laser when unstaled does 3%. 3% x 1.5 = 4.5%. If you absorb laser 3 times, that would make it's total 13.5%. Add an additional 5% and the final output is 18.5%.


## The Airborne version of Oil Panic Attack (OPA) does not work properly

Internally, the hitboxes on all versions of OPA are set to 1%, but there is a flag in the attack that pulls total damage and applies it to the hitboxes. For whatever reason, the developers forgot to give this flag to specifically the second and third hitboxes on the air version of the attack, resulting in them always dealing 1%. The first hitbox, however, DOES work properly, and it's actually tremendously stronger knockback-wise compared to the grounded OPA, making it the superior option if you intend to kill outright.
(Grounded OPA KB - Base: 30, Growth: 80 | Airborne OPA KB - Base: 40, Growth 100)

## Losing a stock will reset the absorbed damage total back to 0%
Using the Fox laser example from earlier - if we had that bucket that was set to do 18.5% and then we lose our stock, we don't lose the bucket charge, but we do lose the damage from the projectiles we absorbed, in this case, Fox's lasers. However, we don't lose the additional 5% that gets added to our final output, so the bucket does 5% in all instances of losing a stock mid-charge.
Basic Frame Data & Hitboxes
All versions of empty bucket are, at minimum, active frames 5-37. The animation is 49 frames long, recovering on frame 50.
All versions of Oil Panic Attack are active 2-37. The animation is 49 frames long, recovering on frame 50.
- *Hitbox split: 2-10, 11-22, 23-37.*


Below are the 2011 standardtoaster hitbox visualizations for the empty bucket, and Oil Panic attack, respectively.




*All credits goes to Mickey aka @houseoffastfood aka Miranda for documenting bucket in a concisive way*