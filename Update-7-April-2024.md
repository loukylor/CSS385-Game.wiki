# CSS385 Game

This is a game created in several parts for my CSS385 class.

It can be played [here](https://loukylor.github.io/CSS385-Game/).

## Controls

The controls are simple:
 - **WASD** to move around
 - **Mouse** to look around
 - **Space** to jump
 - **Shift** to sprint
 - **E** to grapple

If the controls aren't working, make sure to click inside the player window
(not the tab itself, but the 3d environment) so that your mouse disappears.

## Mechanics

Since last week, I added a grappling hook, double jump, and fixed slidy movement present in the first version.

The grappling hook works by just directly changing the velocity of the player and can be used to gain a lot of speed.

The double jump allows for far greater control in air.

The slidy movement fix makes the character more responsive and overall just better feeling.

## Challenges

The slidy movement fix was relatively simple and only took maybe 15 minutes.

However, the grappling hook took me 2.5 hours since I spent a lot of time tinkering how it works and how it generally feels to use. I found out that changing acceleration or using a spring joint wouldn't work as they would just all feel "off". I'm not entirely sure how to describe it, but the way the grappling hook felt too restrictive, too powerful, or too weak. So I settled on changing velocity.

I though the double jump would be a simple addition, but it was really difficult to perfect how a second jump would change or redirect your speed, since I wanted it to be a way to give more control in air. I ended up rotating the velocity of the player to the direction the player was facing, and reducing the velocity of the player relative to the amount turned. The double jump also completely negates y velocity. This created a nice snappy feel that doesn't give the player too much control, but still a good amount. This feature ended up taking a handful of hours, probably around 3.
