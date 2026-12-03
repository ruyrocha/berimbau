# berimbau

One string, the whole band :)

## What?

`berimbau` is a multitrack studio that runs entirely in the terminal, written
in Rust with a Ratatui interface. It records, mixes and exports four kinds of
tracks: vocals, guitar, bass and drums.

- A tracks view with waveforms drawn in braille characters and a live playhead
- A mixer view with faders, pan, meters and EQ curves
- A transport with loop, punch-in and a metronome
- Takes with comping on every track
- A piano roll and a drum grid with swing and humanization
- Export to WAV and FLAC

Ratatui is the only dependency. The audio engine, the DSP, the file formats and
the ALSA backend are written from scratch; a CoreAudio backend for macOS fits
behind the same trait later. The engine runs on its own thread, and Ratatui
only paints its state, so the 60 fps interface can never block audio.

## Why?

Recording an idea shouldn't need a 2 GB app or a GUI at all. `berimbau` works
over SSH, on an old ThinkPad, on a machine on Ilha do Mel.

Every DAW project file is a black box. In `berimbau`, the session is
content-addressed: every take, every comp decision and every fader move is an
immutable object in an append-only DAG, like git for audio. Sessions are
reproducible and can be diffed, and they sync as plain objects.

## Hardcore feature

One deterministic engine, with real-time safety you can prove:

- **Same graph, two modes:** live playback and offline rendering evaluate the
  same processing graph on the same fixed blocks, so a render is reproducible
  bit for bit from the project and its seeds.
- **A real-time safety checker:** in CI, a trapping allocator and a lock
  watchdog prove the audio callback never allocates, never takes a lock and
  makes no system call other than the device I/O.
- **Vocals:** pitch detection (YIN) and pitch correction with PSOLA that snaps
  the voice to a key or to notes drawn in the piano roll, plus de-essing and
  doubling
- **Guitar:** an amp model with a nonlinear preamp and 8x oversampling, a
  cabinet and room simulation by partitioned FFT convolution with impulse
  responses (own FFT), a noise gate, and pedals (overdrive, chorus, delay)
- **Bass:** a direct-input chain with compression, and a synth bass for parts
  written in the piano roll
- **Drums:** a fully synthesized kit with no bundled samples (kick, snare and
  hats modeled from scratch), a seeded groove sequencer, and General MIDI
  import
- **Mix:** EQ, a feed-forward compressor, convolution reverb, a master limiter
  and an EBU R128 loudness meter

## Verifiable

Graded by outside references:

- The loudness meter passes the EBU Tech 3341 and Tech 3342 conformance test
  signals within the tolerances those documents set.
- Pitch detection on the MIR-1K dataset reaches at least 90% raw pitch accuracy
  against its labels, scored with `mir_eval`. After pitch correction, sung notes
  land within 10 cents of their targets.
- Every FLAC file `berimbau` exports passes `flac -t` and decodes to the same
  samples as the WAV export.
- The EQ's frequency response matches the RBJ Audio EQ Cookbook formulas within
  0.01 dB, measured with sine sweeps.

Graded by its own checkers:

- **Bit-exact rendering:** the same session and seeds always export a
  byte-identical WAV, with the hash pinned in CI. A live pass recorded through
  ALSA's `snd-aloop` digital loopback is sample-identical to the offline render
  of the same session.
- **Real-time safety:** a 10-minute, 32-track stress run with effects on every
  track, at 48 kHz with a 64-sample buffer and the interface redrawing at
  60 fps, shows zero underruns reported by ALSA and zero allocations or locks
  seen in the callback.
- **Latency:** round-trip latency, measured with a physical loopback cable, is
  under 10 ms and is published with each release.
- **DSP:** the FFT convolution matches direct time-domain convolution within
  -120 dB; the compressor's measured static curve matches its threshold, ratio
  and knee settings; the amp model's aliasing stays below -90 dB on a sine
  sweep up to 10 kHz; and fuzzing with hostile input (denormals, extreme values)
  never produces NaN, unbounded output or a denormal slowdown.
- **Session integrity:** comping and undo never change a recorded take, and
  thousands of random edit sequences replayed from the DAG always land on the
  same state.

## Scope

About 8 weeks: ALSA backend, ring buffers and latency harness; processing
graph, WAV and FLAC, and offline render; Ratatui tracks, waveforms, transport
and mixer; punch-in, takes, comping and the content-addressed session; drums,
bass and the groove sequencer; guitar amp and convolution; vocal pitch
detection and correction; loudness metering, checkers and stress suite.
