The [opcode table page] has some filters usable directly from the URL by setting some parameters, by postfix the original URL with a `?key=value` pair. When combined an `&` is used as separator.

Parameters are:
- `q` (query) can be any alphabetic string
- `v` (version) one of `1`, `2`, `aria`, `cakewalk` and `linuxsampler`
- `c` (category)

E.g.: `https://sfzformat.com/opcodes/?q=cc&v=1&c=lfo` to search for cc lfo sfz v1 related opcodes

Categories can be any of the IDs defined in the [opcode database] under categories and types:
- `scr` Real-Time Instrument Script
- `spl` Sample Playback
- `ins` Instrument Settings
- `vlc` Voice Lifecycle
- `map` Key Mapping
- `mid` MIDI Conditions
- `int` Internal Conditions
- `trg` Triggers
- `amp` Amplifier
- `eq`  EQ
- `flt` Filter
- `ptc` Pitch
- `eg`  Envelope Generators
- `lfo` LFO
- `crv` Curves
- `efx` Effects
- `ldg` Loading
- `wos` Wavetable Oscillator

[opcode table page]: https://sfzformat.com/opcodes/
[opcode database]:   https://github.com/sfzformat/sfzformat.github.io/blob/source/_data/sfz/syntax.yml#L56
