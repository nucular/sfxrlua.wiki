This page both tries to explain the main parameters of sfxr and how to change these parameters of a sfxr.lua `Sound` object. The understanding of the basics of sound generation is assumed.

| Parameter | Description | Main range | The higher the... | `Sound` instance member |
|-----------|-------------|------------|-------------------|-------------------------|
| Attack Time | How fast the sound "swells up", i.e gets to the peak volume. | 0 - 1 | slower | `Sound.envelope.attack` |
| Sustain Time | How long the sound stays on the peak volume. | 0-1 | longer | `Sound.envelope.sustain` |
| Sustain Punch | Increases the peak volume at the start of the sustain. Creates a hit-like effect. | 0 - 1 | stronger | `Sound.envelope.punch` |
| Decay Time | Adds a fade-out to the end of the sound, after the sustain time. | 0 - 1 | longer | `Sound.envelope.decay` |
| | | | | |
| Start Frequency | The tone height the sound starts at, before sliding and stuff. | 0 - 1 | ...higher | `Sound.frequency.start` |
| Min Frequency | The sound gets cut off when it reaches this frequency or lower. | 0 - 1 | higher limit | `Sound.frequency.min` |
| | | | | |
| Slide | Makes the sound frequency slide up or down when not 0. | -1 - 1 | more upwards | `Sound.frequency.slide` |
| Delta Slide | Modifies the slide speed while playing. Allows changing the slide direction. | -1 - 1 | faster upwards | `Sound.frequency.dslide` |
| | | | | |
| Vibrato Depth | How much the sound frequency gets modified in a sine-wave while playing. | 0 - 1 | more vibrato | `Sound.vibrato.depth` |
| Vibrato Speed | How fast the vibrato is. Can give funny effects. | 0 - 1 | faster | `Sound.vibrato.speed` |
| | | | | |
| Change Amount | Allows to change the frequency once while playing. For coin effects and stuff. | -1 - 1 | further upwards | `Sound.change.amount` |
| Change Speed | After how many time the frequency change happens. | 0 - 1 | earlier | `Sound.change.speed`  |
| | | | | |
| Square Duty | Modulates the square wave duty when that wave form is used, i.e the width of one pulse cycle. | 0 - 1 | shorter cycle | `Sound.duty.ratio` |
| Duty Sweep | Slides the square duty while the sound is playing. | -1 - 1 | more upwards | `Sound.duty.sweep` |
| | | | | |
| Repeat Speed | When != 0, the sound gets repeated. The envelope and all sweeps except the frequency one still apply. | 0 - 1 | faster repeats | `Sound.repeatspeed` |
| | | | | |
| Phaser Offset | How much the phaser effect is offset from the current sound. | -1 - 1 | stronger phaser | `Sound.phaser.offset` |
| Phaser Sweep | Slides the phaser offset while the sound is playing. | -1 - 1 | more upwards | `Sound.phaser.sweep` |
| | | | | |
| LP Filter Cutoff | Blocks the frequencies from the output that are lower than this value. | 0 - 1 | less is cut off | `Sound.lowpass.cutoff` |
| LP Filter Cutoff Sweep | Slides the LP filter cutoff while the sound is playing. | -1 - 1 | more upwards | `Sound.lowpass.sweep` |
| LP Filter Resonance | Peaks a certain part of frequencies near the cutoff frequence. Can give an interesting phaser effect. | 0 - 1 | louder | `Sound.lowpass.resonance` |
| HP Filter Cutoff | Blocks the frequencies from the output that are higher than this value. | 0 - 1 | more is cut off | `Sound.highpass.cutoff` |
| HP Filter Cutoff Sweep | Slides the HP filter cutoff while the sound is playing. | -1 - 1 | more upwards | `Sound.highpass.sweep` |
| | | | | |
| Master Volume | Well, the master gain. | 0 - 1 | louder | `Sound.volume.master` |
| Sound Volume | Additional amplification (0.5 means no volume boost) | 0 - 1 | louder | `Sound.volume.sound` |