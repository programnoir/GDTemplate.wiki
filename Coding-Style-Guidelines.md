Program://Noir's coding style was developed at the same time as the infancy of the best practices of other developers. As a result, it's a little different from other Godot projects and addons.

# Folders

Folders use snake_case. The folder organization is as follows:
| name | description |
| ---- | ----------- |
| actors | Interactive entities for gameplay. Player, NPCs, doors, etc. |
| addons | This is where plugins are developed. |
| assets | Content files that are used by nodes in the game project. |
| data | Information files that plugins may export or the game uses. |
| info | Project management folder, meant for documentation. | 
| rooms | Scenes intended to serve as maps the player can traverse. |
| ui | Scenes contaning GUI that the player interacts with. |

# Files

Files, scenes, and scripts use hyphen-case with prepended terms.
| prepend | description |
| ------- | ----------- |
| actor- | Actors used in rooms. |
| base- | Parent templates (scenes, classes, code); mainly for actors. |
| global- | "Global" code (in scope). |
| level- | Denotes intended layer of graphics and tilesets. |
| room- | Rooms. |
| ui- | User interfaces. |

# Groups

Groups use TitleCase, with the word "Group" prepending each group.

# Node and Scenes

Most nodes should not be renamed. The exceptions are listed below:

* Nodes are named with TitleCase.
* Filenames and node names should match. As a pair, they should be unique.
  * ui-menu and UIMenu should be completely unique in the project.

## Actors and Collisions

* Actors should have either a CharacterBody2D/3D or a generic Node2D/3D node (if stationary) as the owner, prepended with "Actor".
* Area2D nodes are named with "A2D" prepending a TitleCase name, ideally what the detection should be for. A door detecting a player would have A2DPlayer. Use a multi-line comment to detail what other things an area should detect.
* CollisionShape2D nodes work like Area2D but use CS2D instead (-3D uses same rules).

## Rooms

* Rooms should have a generic ControlNode as the owner, prepended with "Room".
* In 2D games, rooms should have two Node2Ds intended for grouping around the player actor, titled "Below Player" and "Above Player"
 * Tilesets should use a unique, descriptive name.
* All rooms should have a Node node for grouping exit door actors ("Exits").

## UI

* UI scenes use a generic Control node as the owner, prepended with "UI".
* Layout nodes should be named preemptively when they are expected to be used in a script. Nodes must be named before referenced in code.

# Other cases

* Custom input names use Capital Case.
* Animations (in the AnimationPlayer and AnimatedSprite2D) are named with snake_case. Use _L or _R at the end for left/right facing sprites in 2D games.