Recording, creating, and editing audio.

Recording good MIDI and audio is essential to the final product, as the audio is what
the audience is listening to, and the MIDI will drive the animation scripts.

## Recording

Use a MIDI keyboard or other MIDI input and record whatever piece or song to a MIDI file.

## Synthesizing

Download a piano soundfont for the MIDI synthesizer. There are many good ones on
[SoundFonts4U](https://sites.google.com/site/soundfonts4u).

If you are using FluidSynth and FFmpeg, run this command to generate the audio:

`fluidsynth -T raw -g GAIN -F - SOUNDFONT MIDI | ffmpeg -f s32le -i - AUDIO`

Replace capitalized words with respective values or file paths. A gain of 1 to 2 usually
works.

## Processing

Use an audio editor to process the audio until you are fine with it.