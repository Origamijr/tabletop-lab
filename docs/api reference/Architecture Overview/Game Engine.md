# Game Engine

## Overview

The core of this project is extensible wrapper-independent game state management. Gameflow is modeled as a nondeterministic finite automata (to accomodate hierarchical state machines).

## Game State

Game state is uniquely determined by

- The set of active NFA states
- The zone (and order if applicable) objects occupy
- universal state variables (including signals)
- TODO determine how object state should best be stored, in the object or objectScript

Game state is serializable as a json allowing portability between environments.

The initial state is defined by the set of initial NFA states, initialized variables, and the init script defined in a game's json file.

## State Transitions

The NFA calls step() at every external signal (e.g. player action submission or timer). Transitions are defined as a map from a condition (conjunction of expressions that evaluates to a boolean) to a set of next states.

During step(), the NFA iterates until the next stable state is reached. State is stable either when there are no active states (automatically inferred as the end of game). Upon entering an NFA state, the state's on_enter script is executed (a la Moore FSM). 

While states are handled via FIFO queue and on_enter execution is execution sequentially within block, there is no gaurantee on execution transition order of states should more than one state be active at a time. To ensure sequential execution of states, signals should be set and used to gate transitions.

## Players and actions

Players are uniquely identified by an id upon entering a game.

Actions are functionally defined as a 3-tuple of a gamestate condition required for the action to be usable, a set of targets (possibly empty), and script that gets executed.

Valid targets are dynamically determined from the current game state using a list of candidate targets, a filter function on the candidates, and a range of number of targets needed to be selected for a valid action. When actions involve targets, the existence of the correct number of valid targets become an implicit.

In a given game state, available actions are checked from two sources.

- Globally available actions defined in the game's json file
- Dynamically available actions determened by which object scripts are loaded in

## Zones, Objects, and Object Scripts

Zones are defined as an ordered set of objects. Each game can have multiple zones. Zones are typically initialized from the game's json file, but can also by dynamically added and removed.

Objects are the main game piece primitive. Objects must always exist in exactly one zone, and contain a history of the zones they existed in. Objects can be extended should additional functionality be required.

Card is a library defined extension of Object with the additional visibility property, which maps which players can see the front face of the card.