# The Battle Map

The GM's **Build battle map** button on the Projects tab draws the Bastion as a battle-map scene of its own, with Foundry walls, doors and lights.

## What's on it

- The first watchtower stands in the middle of the grounds: 4 × 4 squares, with Foundry walls and a door facing the road. More towers go on the corners once there is a wall; before that they stand free.
- No wall ring until the wall is built. Then the palisade or stone wall (buttresses once reinforced, crenellations with the wall walk) with corner towers, a gatehouse (a timber gate without one) and ballistae, the crossed stakes of the spike barricade at its foot, and the ditch or moat with a bridge outside it.
- Every building with its walls, doors and furnishings; keep rooms joined into one block; yards and gardens in the open.
- The road the location has (none, a narrow dirt trail, a dirt road or a cobbled highway) runs in from the map's edge. Until there is a wall it carries on into the grounds; inside a wall the way to the door is paved.
- Real Foundry lights at every hearth, forge, brazier and gate torch, lit only once the scene gets dark.

## The ground

The **Battle map ground** picked in the founding (or edit) wizard paints the ground inside and outside the walls: Automatic (by terrain) or grass, dirt, mud, sand, snow, cobblestone, cave floor or bright rock. Trees, rocks and the like follow it. Changing it redraws the map.

## Keeping it up to date

Buildings keep their place when more are built or the grounds are extended; the walls move out with the grounds. Once the map exists it is redrawn whenever a project finishes (on a turn, a long rest, **Finish now** or **Finish all**), and breaches show in the wall during a siege. The image is saved in `worlds/<world>/bastions/`, and the scene goes in a scene folder called **Bastions**.

A new Bastion map starts with **global illumination** on, so it is lit without switching it on by hand. Redrawing a map keeps the scene's own setting; for a map made earlier, turn it on in the scene's Lighting settings.

Art: tileable textures and top-down props made with ElevenLabs; anything without art is drawn with a plain stand-in.
