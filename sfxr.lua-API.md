The sfxr.lua library exposes the `sfxr.Sound` class, its constructor, which can be called to create instances of the class, and some contants. Everything else will presumably be placed into the class table.

**For the parameter API of the `Sound` class [look here](sfxr-Parameter-Set).**

| Library member | Description |
|----------------|-------------|
| `sfxr.Sound` | The Sound class table. |
| `sfxr.newSound()` | Creates a new table, sets `sfxr.Sound` as its metatable and returns it. |

### Constants ###
| Library member | Value | Description |
|----------------|-------|-------------|
| `sfxr.SQUARE` | 0 | Set `Sound.waveType` to it to use a pulsed base sound. |
| `sfxr.SAWTOOTH` | 1 | Use a sawtooth-formed base sound. |
| `sfxr.SINE` | 2 | Use a sine-formed base sound. |
| `sfxr.NOISE` | 3 | Use white noise as the base sound. |
| | | |
| `sfxr.FREQ_44100` | 44100 | Can be used as the `freq` argument of functions. Output the direct sample values. |
| `sfxr.FREQ_22050` | 22050 | Output half the sample rate using linear extrapolation. |
| `sfxr.BITS_FLOAT` | 0 | Can be used as the `bits` argument of functions. Output floating numbers between -1 and 1 when generating. |
| `sfxr.BITS_16` | 16 | Output integers between 0 and 65535 when generating. |
| `sfxr.BITS_8` | 8 | Output integers between 0 and 255 when generating. |

### Class functions ###
| Class function | Description |
|----------------|-------------|
| `Sound:resetParameters()` | Reset all parameters to the value of the sfxr default sound. |
| `Sound:resetBuffers()` | Clear `Sound.phaserBuffer` and `Sound.noiseBuffer` with zeroes. |
| `Sound:generate(freq, bits)` | Create an iterator which yields the sample data of the sound, intended to be played with a sample rate of `freq` and `bits` bits per sample. |
| `Sound:getEnvelopeLimit(freq)` | Calculate the maximal amount of samples yielded by `Sound.generate(freq, bits)` that the current ASDR parameters allow when using a sample rate of `freq`. |
| `Sound:getLimit(freq)` | Currently only a wrapper for `Sound.getEnvelopeLimit(freq)`. |
| `Sound:generateTable(freq, bits)` | Places the samples that `Sound:generate(freq, bits)` yields into a table and returns it. May be an empty table. |
| `Sound:generateSoundData(freq, bits)` | Creates a `love.sound.SoundData`, places the samples that `Sound:generate(freq, bits)` yields into it and either returns it or nothing if no samples where created. |
| `Sound:play(freq, bits)` | Creates a `love.audio.Source` and plays it. Returns either the Source or nothing if no samples where created. |
| `Sound:exportWAV(f, freq, bits)` | Generates the samples data and exports it in the RIFF WAV format to `f`, which must be either a path for `io.open`, a Lua file handle or a `love.filesystem.File` object. `sfxr.BITS_FLOAT` is not accepted as the `bits` argument. |

### Generators/Randomizers ###
| Class function | Description |
|----------------|-------------|
| `Sound:randomize(seed)` | Set the entire parameter list to a random value based on a number `seed` if given. |
| `Sound:mutate(amount, seed, changeFreq)` | Mutate the sound parameter list by `amount`, which is 1 if it isn't given, based on an optional number `seed`, changing `Sound.frequency.*` only if `changeFreq` is given. |
| `Sound:randomPickup(seed)` | Change the parameter list to form a random pickup-/coin-like sound based on an optional number `seed`. |
| `Sound:randomLaser(seed)` | Change the parameter list to form a random laser-/shoot-like sound based on an  optional number `seed`. |
| `Sound:randomExplosion(seed)` | Change the parameter list to form a random explosion-like sound based on an optional number `seed`. |
| `Sound:randomPowerup(seed)` | Change the parameter list to form a random powerup-like sound based on an optional number `seed`. |
| `Sound:randomHit(seed)` | Change the parameter list to form a random hit-/hurt-like sound based on an optional number `seed`. |
| `Sound:randomJump(seed)` | Change the parameter list to form a random jump-like sound based on an optional number `seed`. |
| `Sound:randomBlip(seed)` | Change the parameter list to form a random blip-/select-like sound based on an optional number `seed`. |