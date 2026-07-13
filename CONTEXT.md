# Modular Board Game

This context describes configurable board games assembled from a catalog of reusable game capabilities and generated from declarative rules.

## Language

**Game Definition**:
A declarative description of a board game that selects and configures component types and board-generation rules.
_Avoid_: Game config, game template

**Published Game Version**:
An immutable, shareable snapshot of a Game Definition from which Play Sessions can be started.
_Avoid_: Published game, release, template

**Component Type**:
A registered kind of game capability that a Game Definition may select and configure. The initial catalog is closed; adding new executable behavior is outside designer configuration.
_Avoid_: Plugin, module

**Game Designer**:
A person who creates and customizes a Game Definition through the visual authoring experience.
_Avoid_: Author, creator, admin

**Board**:
A concrete, seeded arrangement of spaces and connections generated from a Game Definition for one Play Session.
_Avoid_: Map, level, Game Definition

**Space**:
A distinct position on a Board that game pieces may occupy and that may carry configured behaviors.
_Avoid_: Node, tile, square

**Connection**:
A directed or undirected relationship between two Spaces that may permit movement.
_Avoid_: Edge, link, path

**Pawn**:
The single game piece controlled by a player and positioned on a Board.
_Avoid_: Token, avatar, character

**Interaction**:
A configured flow of choices, random outcomes, and state changes triggered during play. Shops, wheels, and fights are kinds of Interaction rather than separate embedded games.
_Avoid_: Special function, mini-game, node action

**Play Session**:
One playable instance of a Game Definition, containing its generated Board and evolving game state.
_Avoid_: Match, room, game

**Turn**:
A bounded opportunity for the active player to take actions through the system's standard lifecycle. A Game Definition configures the lifecycle's available phases and actions but does not replace it.
_Avoid_: Round, move
