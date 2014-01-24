##Synthesizer structure
###Generator

Sampler
*     Sample layers editor
*     Playback mode (for each layer): forward, forward loop, backward, backward loop, alternating loop

Oscillator
*     Analog modeling oscillators
*     THINK: maybe take the BLOP LADSPA oscillators

###Pitch
* Pitch settings (coarse, fine)
* Pitch envelope (DAHDSR)
* Pitch LFO

###Filter
* THINK: maybe take the Moog VCF LADSPA filter (LP/HP) from Fons Adriansen
* Filter settings (cutoff, resonance)
* Filter envelope (DAHDSR)
* Filter LFO

###Amp 1
* Amplifier 1 settings (gain)
* Amp envelope (DAHDSR)
* Amp LFO

###Shaper
* Integrated X-Shaper from WASP

###Plugin
* LADSPA effect unit (editor / same as in rack, control parameter chooser)
* Parameter envelope (DAHDSR)
* Parameter LFO

###Amp 2
* Amplifier 2 settings (gain)
* Amp envelope (DAHDSR)
* Amp LFO

###Destructor
* Rectifier (mode: off/half/full)
* Non-linear amplifier (curve)
* Booster (gain)
* Bit/samplerate reducer (depth, rate)

###Output
* FX Rack sends (FX1..8 send)
* Pan
* Output gain
* Mute group (0..31)