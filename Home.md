Welcome to the G9Synth wiki!

Pre-built releases are at [https://github.com/yilin-zhang/G9Synth/releases](https://github.com/yilin-zhang/G9Synth/releases)

# Synth Sections

## Oscillators and Modulation

This section contains the control parameters for three oscillators: sine wave, sawtooth wave, and triangular wave. Each oscillator has a volume/amplitude control and a detune control. The modulation part is a ring modulation module consisting of a modulator frequency and mix control for wet and dry signals.

The oscillators (including the ring modulator) are implemented as wavetable oscillators. Anti-aliasing is not implemented.

## Filter

The filter is a State Variable Filter (SVF) with three types of filtering to choose from: lowpass, bandpass, and highpass. A toggle button can bypass the filter on the interface.

## ADSR Envelope

Four sliders on the interface control the ADSR envelope.

## Vibrato

The vibrato FX is implemented based on delay-line with the modulation of the read pointer by a sine LFO. The vibrato depth and frequency and the mix of dry and wet signals are available on the interface. We can easily create a simple chorus effect or frequency modulation using this module.

## Delay

The delay FX is also based on a delay-line with a controllable delay length. The amount of feedback, as well as mix, are also available.

## Impulse Response

The impulse response allows users to load a wave file and control the mix. The loaded impulse response is normalized by default. Users can choose to bypass this section to reduce the CPU workload. The path of the wave file can not be stored and will be lost when reopening the DAW. This functionality can be implemented as future work.

## Bitcrusher

The idea of Bitcrusher adapts the requirement of downsampling and quantization to an audio effect. Since the audio plugin has no control over the sample rate, the downsampling is done by sampling the input signal using a lower sampling rate and upsampling by a zero-order hold interpolator. The DSP implementation can be improved by considering the offset of the first sampling point, but it is not implemented due to the time limitation.

The quantization effect allows users to use floating number quantization steps to smooth the modulation of the parameter. Users can choose to use dithering by switching on the toggle button, which is switched off by default.