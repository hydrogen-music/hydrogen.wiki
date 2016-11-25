# NEW FEATURES

#### User can now use a relative path to save playlist
See: https://github.com/hydrogen-music/hydrogen/issues/362 .

#### The drumkits can now have a describing image
See: https://github.com/hydrogen-music/hydrogen/pull/339 and https://github.com/hydrogen-music/hydrogen/issues/212 .

#### Fixed midi mapping
See: https://github.com/hydrogen-music/hydrogen/pull/371 .

#### Midi hihat support & Cymbol choke
Hydrogen is now able to support midi hihat pedals which are using cc midi commands to communicate velocity information (pressure control). In addition, it interprets aftertouch messages to emulate the choking of cymbals.

#### Coloring of Song pattern squares
It is now possible to specify a custom coloring for the "squares" of the song editor. You can choose between different coloring methods in the Preferences dialog ("Coloring method for Song editor elements" on the last tab). 

#### Non session manager
Hydrogen supports the basic functions of the non session manager.
See: https://github.com/hydrogen-music/hydrogen/issues/32

#### Support for instrument "components"
Hydrogen now supports instruments which have multiple components. Components represent containers for layers and can be used to model several aspects of one instrument, for example different microphone positions of a drum. 
Different components of an instrument can be mixed while playing simultaneously.

#### Lilypond export
Initial support for Lilypond export given there is no triplet and the song is made of GM Kit. Tempo change is not supported yet.
See: https://github.com/hydrogen-music/hydrogen/pull/343 .

#### MIDI action
A new MIDI action is now here: SELECT_PREV_PATTERN_RELATIVE

#### Windows
New windows cross compilation script

#### Support for images in sound libraries
Hydrogen now supports the use of images in sound libraries.

#### Choice of sample selection algorithms
Users can now choose between different sample selection algorithms. The current algorithms describe how Hydrogen selects between samples that are defined for the same velocity.
On an user perspective, this feature helps a huge lot in providing a more natural (read: human-made) sounds with a drumkit.
See: https://github.com/hydrogen-music/hydrogen/issues/247 .

#### Make the hihat instrument a group one
See: https://github.com/hydrogen-music/hydrogen/pull/294 , https://github.com/hydrogen-music/hydrogen/issues/295 and https://github.com/hydrogen-music/hydrogen/issues/246.

#### Apply Velocity
Apply velocity check-box which can disable the relationship between the velocity of a note and the volume of the corresponding sample. 
See: https://github.com/hydrogen-music/hydrogen/pull/359 .



# BUGFIXES

## All platforms
* on 0.9.5, it was possible to send CC messages to Hydrogen without play the notes. Since then, this option has somehow disappears. It's back on 0.9.7 - https://github.com/hydrogen-music/hydrogen/issues/195
* Alt + P / Alt + J to open a project / show the preferences dialog - https://github.com/hydrogen-music/hydrogen/issues/393 .
* Jack Transport buttons are now shown when "auto" engine is used (and when it selects JACK) - https://github.com/hydrogen-music/hydrogen/issues/392
* The general mixer's MUTE button wasn't indicating if it's muted or not (while it was or not) - https://github.com/hydrogen-music/hydrogen/issues/233
* Fixes Raptor2 compile issue - https://github.com/hydrogen-music/hydrogen/pull/395 & https://github.com/hydrogen-music/hydrogen/issues/342
* The translation were including the full license which was an overkill stuff since no translator translated these. This license part has been removed from the translation *.tr files - https://github.com/hydrogen-music/hydrogen/issues/149
* Loading drumkit does not clean up previous drumkit - https://github.com/hydrogen-music/hydrogen/pull/338 and https://github.com/hydrogen-music/hydrogen/issues/332
* "About" ML links update - https://github.com/hydrogen-music/hydrogen/pull/405

## Windows
* Path issues for drumkits on Windows - https://github.com/hydrogen-music/hydrogen/issues/326
* FX not showing up in 0.9.7 - https://github.com/hydrogen-music/hydrogen/issues/341
* Was possibly opening an unnecessary CMD window - https://github.com/hydrogen-music/hydrogen/issues/372

## GNU-linux
* Man page added - https://github.com/hydrogen-music/hydrogen/pull/407


# MANUAL
* Mention PulseAudio and CoreAudio - https://github.com/hydrogen-music/hydrogen/issues/193
