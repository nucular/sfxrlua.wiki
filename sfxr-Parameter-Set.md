**NOTE: [The project documentation has been moved here](http://nucular.github.io/sfxrlua/).**

This page both tries to explain the main parameters of a sfxr sound and how to use them on a sfxr.lua `Sound` instance. Basic knowledge of sound generation is highly recommended.

| Parameter | Description | Main range | The higher the... | `Sound` instance property |
|-----------|-------------|------------|-------------------|-------------------------|
| Attack Time | How fast the sound "swells up", i.e reaches the peak volume. | 0 - 1 | slower | `Sound.envelope.attack` |
| Sustain Time | How long the sound stays on the peak volume. | 0-1 | longer | `Sound.envelope.sustain` |
| Sustain Punch | Increases the peak volume at the start of the sustain time. | 0 - 1 | stronger | `Sound.envelope.punch` |
| Decay Time | Adds a fade-out/release to the end of the sound, after the sustain time. | 0 - 1 | longer | `Sound.envelope.decay` |
| | | | | |
| Start Frequency | The tone height the sound starts at, before sliding and stuff. | 0 - 1 | higher | `Sound.frequency.start` |
| Min Frequency | The sound gets cut off when it reaches this frequency or lower. | 0 - 1 | higher limit | `Sound.frequency.min` |
| | | | | |
| Slide | Makes the sound frequency slide up or down when not 0. | -1 - 1 | more upwards | `Sound.frequency.slide` |
| Delta Slide | Modifies the slide speed while playing. Allows changing the slide direction. | -1 - 1 | faster upwards | `Sound.frequency.dslide` |
| | | | | |
| Vibrato Depth | How much the sound frequency gets changed in a triangle-wave-like manner while playing. | 0 - 1 | stronger | `Sound.vibrato.depth` |
| Vibrato Speed | How fast the vibrato oscillates. | 0 - 1 | faster | `Sound.vibrato.speed` |
| | | | | |
| Change Amount | Allows to change the frequency once while playing. E.g for coin-like effects. | -1 - 1 | farther up | `Sound.change.amount` |
| Change Speed | After how much time the frequency change happens. | 0 - 1 | earlier | `Sound.change.speed`  |
| | | | | |
| Square Duty | Modulates the square wave duty, i.e the width of one pulse cycle. Has no effect to other generator wave forms. | 0 - 1 | shorter | `Sound.duty.ratio` |
| Duty Sweep | Slides the square duty while the sound is playing. | -1 - 1 | more upwards | `Sound.duty.sweep` |
| | | | | |
| Repeat Speed | When not 0, the sounds frequency slide gets repeated multiple times until the envelope curve ends. All other sweeps still apply. | 0 - 1 | faster | `Sound.repeatspeed` |
| | | | | |
| Phaser Offset | How much the phaser effect is set off from the playing sound. | -1 - 1 | stronger | `Sound.phaser.offset` |
| Phaser Sweep | Slides the phaser offset while the sound is playing. | -1 - 1 | more upwards | `Sound.phaser.sweep` |
| | | | | |
| LP Filter Cutoff | Blocks the frequencies from the output that are lower than this value. | 0 - 1 | less cut off | `Sound.lowpass.cutoff` |
| LP Filter Cutoff Sweep | Slides the LP filter cutoff while the sound is playing. | -1 - 1 | more upwards | `Sound.lowpass.sweep` |
| LP Filter Resonance | Peaks a certain part of frequencies near the cutoff frequence. Can give an interesting effects. | 0 - 1 | louder | `Sound.lowpass.resonance` |
| HP Filter Cutoff | Blocks the frequencies from the output that are higher than this value. | 0 - 1 | more cut off | `Sound.highpass.cutoff` |
| HP Filter Cutoff Sweep | Slides the HP filter cutoff while the sound is playing. | -1 - 1 | more upwards | `Sound.highpass.sweep` |
| | | | | |
| Master Volume | Well, the master gain. | 0 - 1 | louder | `Sound.volume.master` |
| Sound Volume | Additional amplification (0.5 means no volume boost) | 0 - 1 | louder | `Sound.volume.sound` |