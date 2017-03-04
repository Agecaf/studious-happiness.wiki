# By Speed

A bullet's speed (and change of speed) greatly influences how a bullet behaves and how it can be used. Faster bullets require good reaction speed, slow bullets remain longer which can increase the density of bullets.

Speeds tend to be relative to the player's own speed. Could they outrun a bullet? But it also has to do with the reaction speed of the player, and the rate at which bullets are shot. 

## Fast

They tend to make the player move and react to the bullets. Though they can also be used for area denial, or to fix a player in place if not shot directly at the player.

Depending on how close the player is expected to be from the source, you might want to add a "staging" period to the bullets. That is make the bullet be slow for half a second, then either speed up or just speed jump to the desired fast speed. This can give more time to player to react, avoiding "cheap deaths". 

That being said, if the player is expected to be far, there is no problem with having fast bullets from the get go. The time it takes to travel from source to player should be enough to react.


## Moderate

Bullets with moderate speed can be used as both fast and slow bullets, while decreasing / changing some of the difficulty involved with them being fast (requires reaction) or slow (causes bullets to remain longer).

This is especially important for games with multiple difficulty settings; the speed of bullets is an important difficulty "slider" to tweak.

Furthermore, if the main difficulty of the bullet does not come from its speed (e.g. it comes from its trajectory, randomness, etc), then having bullets at moderate speed makes the bullets fairer.

## Slow

Slow bullets remain on the stage for longer, so they are the perfect ones to accompany other bullet types. It is also very easy to make a large density of bullets with slow ones (since the distance between bullets generated at different times is smaller).

Large density of slow bullets make the player want to move very little, or challenge the player to move through  a minefield if there's other bullets pressuring them to do so.

Furthermore, since they stay longer, you can make patterns which start with slow bullets, then throw in a different set of bullets. That effectively makes so that there's two groups of bullets in-screen at the same time, but the players were introduced to the separately and can react to them.

Frozen / Static bullets fall in this category.

## Individual Variable Speed

This does not refer to when bullets have a "staging" phase and then move fast. That still falls in the "fast" category. This usually refers to bullets that are fast then slow down, or go through various phases of speed.

This effectively sections the screen into fast and slow patterns. It gives the player the choice of which bullet patterns they'd like to face. If one such patterns is much harder than the other, this effectively forces the player to move towards the easier one... which can then be used to set up for the next pattern.

## Group Variable Speed

This means having groups of bullets with different speed. This allows for waves of bullets to spread themselves as time goes by. The more extreme cases can have the benefits of fast bullets (fast reactions) and slow bullets (remain for the next patterns).

# By Shape

The shape of a bullet greatly affects how the players can and should deal with them. This includes size, but also distinguishes "lasers" from "projectiles".

As a side note, bullets of different "type" which appear simultaneously should have a different sprite, to ease bullet identification.

Bullets whose direction of movement changes should have a corresponding sprite that can be directed (i.e. not circles), to make them fairer.

Bullets which go one after the other in line could have a more "rectangular" sprite and shape (e.g. knifes) to emphasize that.

## Large

Large bullets are generally harder to dodge. They can require fast dodging, planning, fast reaction, or precision. They would function mostly as forcing the player to move, or dissuading the player from being where they are.

Groups of large bullets should generally be small in number unless each group functions effectively as a "single larger bullet", such as a "worm".

## Medium

Medium bullets should be used for bullets whose difficulty does not rely on the shape, such as bullets with curved trajectories, etc.

## Small

Small bullets, much like slow bullets, are great for having them in large groups, or in conjunction with other bullet patterns.

Here, randomness is key; having the patterns being pure greatly increases the difficulty of patterns, since they simply require great skill to traverse. However, adding randomness makes it so that "holes" appear in the pattern, which makes it so that the key of the pattern is finding these holes rather than actually going through them.

## Laser / Beam

Lasers, Beams, Worms and so on are essentially used to make the player move out of the way. It is a great method to force the player to move, and one that requires the players to react fast to the direction the beam is coming from. This is especially true if they are targeted towards the player.

If, however, the lasers are not aimed at the player, the pattern becomes one about "finding the safe spots".

## Needle / Javelin

These are the bullets of significant length that still travel linearly. The important thing about them is that they remove some of the player's movement options for a short but significant amount of time; Since when the player is between two needles, they can only move in the direction of the needles.

This effect is especially useful combined with other bullets, but needles can be used for their "find the safe spot" effect even if they're mostly on their own.

# By Direction

The key distinction here is... where does the bullet want to go? 

## Everywhere

Bullet groups that go in all directions aim to not leave safe areas in the screen. They are in a way fit for most purposes.

In general, however, they tend to not force the player to move much, since the place where they are tends to be equally dangerous to all other areas.

This depends, though, on the sources of generation, and changes in speed the bullets might have: It might be that "far from the source" is safer, which then encourages players to move or stay away from the source.

## Towards Player

Bullets towards the player incite the player to move, in a direction perpendicular from the bullet's direction. This is probably the best way to keep the player moving.

## Towards Area

If an area is more dangerous than another, players will usually tend to move towards the safer area. Thus, the dangerous area is "denied" from the player. This is used for setting up for future patterns, in a restricted, previously safe, area.

Essentially this reduces the playing field of the player.

## Towards Near Player

Shots aimed near the player give players two choices; Either stay where they are and let the bullets pass by, or move fast enough to get past the bullets. The "correct" answer to this choice will depend on other bullet groups present in the screen.

These thus can be used as a strategic test to the player, but can also be used as bullets to make the player stay where they are, pinning them down.

# By Trajectory

What path does the bullet follow? How does it move? The simpler trajectories are easier to predict and extrapolate, whereas more complex trajectories require some "reaction" from part of the player.

## Linear

Linearly moving bullets are the simplest for players to dodge. This is especially useful when a bullet's difficulty comes from it's speed or size.

It's main drawbacks are it's lack of flexibility with the fact that its trajectory heavily depends on where the bullet is being generated. So, for example, you won't be able to challenge the player to dodge from off-angles if you keep generating bullets at the center, and they all move linearly.

## Physics Driven

Physics driven bullets (with effects similar to gravity, electrostatic force, fluid mechanics, etc.) can still relatively easy to predict, while at the same time giving the bullets a "twist". 

These are best used when there's many of them, to make the underlying physical phenomena clear.

## Player Driven

These are bullets that keep changing their trajectories towards the player, or whose trajectory (not generation) depend heavily on the player's position. These can be used for "bullet management" challenges, which effectively require the player to proactively move not only to dodge the bullets, but to make the bullets move in such a way that they're dodge-able.

They can be used on their own, or together with other bullets, depending on the pattern's complexity and difficulty.

## Randomly Affected

Having a bullet's trajectory be affected in a random way is a way of giving randomness to a bullet pattern. Again, this can be used to create "holes" in otherwise dense patterns, for example.

These bullets generally make a pattern that is harder than if bullets are generated at a random place, since the player has to react to the bullet's motion at virtually every instant.

## Curved

Curved trajectories give us a way to attack the player from different angles even if the bullets are generated at the same place. 

## Composite

Bullets with composite trajectories essentially work as "bullets generated by bullets" where each bullet only generates another. That is, they give us an opportunity to have a group of bullets generated at many distinct places, attacking the player from potentially many angles.

# By Generation

Where and how the bullets are generated greatly affect "from where" the bullets are approaching the player (especially in the linear motion case). It also affects the regional density of bullets.

## Single Point Source

## Area Source

## Path Source

## Multiple Point Sources

## Bullets that make Bullets

# By Randomness

The bullets' randomness or purity can greatly affect the difficulty and required strategy to face a pattern. For example, a pure dense wall is harder to cross than a randomized dense wall (since the latter will have holes). However, bullets coming from all directions, if those directions are random, that makes it harder.

## Pure Patterns

## Random Origin

## Complex Origin

## Random Trajectory

# By Dimension

Finally a discussion of a bullet pattern's dimension.

## Dimension 0

## Dimension 1

## Dimension 2

## Fractal Dimension

I mean... you *could* make a bullet pattern with fractal dimension...