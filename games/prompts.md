# Games prompts and skills

Repos and one-line descriptions come from [@everyonebpup](https://x.com/everyonebpup)'s X Article "How to Build Almost Anything with AI: 228 GitHub Repos, Skills & Prompts" (https://x.com/everyonebpup/status/2137120456121409974). Descriptions are kept as the article wrote them.

The prompts and skills below are quoted verbatim from the article.

## The short browser game

```text
Build a playable browser prototype named Last Shift using simple shapes.
Use an 8 by 6 meter room. The player starts near a locked north door. Place a
service cart in the center and a battery near the southeast corner. Keep a
walkable route on either side. Use WASD or arrows to move and E to interact.
Add a touch stick and a large action button on touch devices.

The player controls a small inspection robot with a chest lamp.
The panel explains that power is missing. Picking up the battery turns off
the chest lamp. Light under the door stays visible. Returning to the panel
with the battery powers the door. Crossing its threshold wins. R restarts.
Start with no timer, enemies, inventory screen or network dependency.

Deliver a playable build and a recording of a successful run. Flag anything
you could only check by reading the code.
```

## My playable-route skill

```text
Reset to a known state. Walk the shortest winning route, then try the locked
door, held input and a restart while carrying. Save the input sequence and
state transitions. Record manual checks separately from automated checks.
```

## Player controller

```text
For my player controller, keep top speed and collision shape identical. Add a debug switch between A,
instant response, and B, a short acceleration ramp with stronger braking.
Use time-based motion. Normalize diagonal input. Show current speed, distance
to stop and a trail of recent positions. Test a straight run, a tight turn
and releasing input near the battery. Keep the camera fixed for the comparison.
```

## Chase camera

```text
Make a chase camera with a stable follow target. Keep the lens, feet and next
few meters of floor in view. Test backing into a corner, circling the cart,
passing under the doorway and stopping suddenly. Prevent walls from hiding
the player. Offer a reduced-motion mode with no head bob or impact shake.
Capture the same route with each camera. Don't change movement tuning.
```

## A bigger world without a bigger mess

```text
Build a playable night market district in my existing game engine. The
player is carrying a parcel to the last ferry. Give me 2 routes from the
tea stall to the pier. The main street is easy to read but crowded. The
alley is faster and harder to spot. Keep the ferry visible from high points.

Reuse modular stalls and signs. Separate decorative crowds from characters
that affect movement. Make the ferry departure readable without a HUD.
Save the parcel state between areas and let the player retry immediately.
Record a complete run on each route and flag any loading pause or camera
collision. Keep the world editable in the engine.
```

## A pixel game with its own personality

```text
Make a small 2D game in Phaser about a rooftop courier delivering soup.
The bowl tips when the player brakes hard. Reward smooth landings and
shortcuts. Give the courier a readable 32 x 32 silhouette, a scarf that
shows direction and a bowl whose fill level doubles as the health display.

Use a consistent sprite origin and equal animation cells. Include one short
route, a spill, a successful delivery and an instant retry. Make the game
playable by keyboard or touch. Let me replace the sprite sheet independently
of the movement code. Return a playable build and a clean gameplay clip.
```
