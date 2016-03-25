# New features

#### Midi hihat support & Cymbol choke
Hydrogen is now able to support midi hihat pedals which are using cc midi commands to communicate velocity information (pressure control). In addition, it interprets aftertouch messages to emulate the choking of cymbals.

#### Coloring of Song editor squares
It is now possible to specify a custom coloring for the "squares" of the song editor. 

#### Non session manager
Hydrogen supports the basic functions of the non session manager.

#### Support for instrument "components"
Hydrogen now supports instruments which have multiple components. Components represent containers for layers and can be used to model several aspects of one instrument, for example different microphone positions of a drum. 
Different components of an instrument can be mixed while playing simultaneously.

#### Lilypond export
Initial support for Lilypond export given there is no triplet and the song is made of GM Kit. Tempo change is not supported yet.
See https://github.com/hydrogen-music/hydrogen/pull/343

#### MIDI action
A new MIDI action is now here: SELECT_PREV_PATTERN_RELATIVE

#### Windows
New windows cross compilation script

#### Make the hihat instrument a group one
See : https://github.com/hydrogen-music/hydrogen/pull/294 and https://github.com/hydrogen-music/hydrogen/issues/295

# BUGFIXES
windows : https://github.com/hydrogen-music/hydrogen/issues/326
