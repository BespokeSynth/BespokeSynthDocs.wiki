# Frequently Asked Questions

There are usually multiple ways to achieve the same result.

Some of the actions rely on using the keyboard, there is no menu item for every action.

## Terminology:

Bespoke synth sometimes uses different terminology than other DAWs or it uses familiar words in unusual way.

There you can find where to look when you are looking for something:

-   **control voltage** - pulse
-   **filter** - _biquad_ or _butterworth_ in _effectchain_, but most complex synths has filter already built-in
-   **oscillator** - Bespoke oscillator is in fact full featured synth, use _signalgenerator_ if you want low level oscillator
-   **reverb** - look for _freeverb_ in _effectchain_
-   **sequencer** - look to _instruments_ menu
-   **transpose** - use _capo_ for transposing notes by semitones, _noteoctaver_ for transposing by octave and _transposefrom_ for transposing according to scale
-   **oscilloscope** - _waveformviewer_ or _spectrum_

## Adding modules

-   choose from main menu
-   hold first letter of module name (e.g. o for `oscillator`) and then choose from the menu
-   if you cannot find desired module, see [terminology](#terminology) to find out what you really need

## Cable types

### Note (orange)
![Example of note cables](https://github.com/BespokeSynth/BespokeSynthDocs/assets/211381/bbd61322-0fc0-42bb-ab51-0b635b09d07c)

Note cables carry the following data:
- Note as a number from 0 to 127 similar to the MIDI standard
- Velocity as a number from 0 to 127 similar to the MIDI standard
- Voice Id as a number from -1 to 15 allowing voice selection in modules that support it (or output as midi channel information)
- Modulation which contains the following parameters:
  - Pitchbend
  - Modwheel
  - Pressure (also known as after touch)
  - Pan as a number between -1 and 1 allowing per note panning

### Pulse (yellow)
![Example of a pulse cable](https://github.com/BespokeSynth/BespokeSynthDocs/assets/211381/4095053f-181c-4105-ad10-cbdfc2f1b89b)

Pulse cables carry the following data:
- Velocity as a number from 0 to 127 similar to the MIDI standard
- Flag with the following options:
   - None
   - Reset
   - Random
   - SyncToTransport
   - Backward
   - Align
   - Repeat

### Audio (mono: cyan. stereo: cyan and purple)
![Example of audio cables](https://github.com/BespokeSynth/BespokeSynthDocs/assets/211381/f65f4b55-26e0-4ad3-9de9-1b87d68c9a37)

Audio cables hold either a single channel or a stereo pair of audio.

### Modulation (light purple)
![image](https://github.com/BespokeSynth/BespokeSynthDocs/assets/211381/b49ad73a-ce06-4f4f-95b3-6e358c412282)

There are two types of modulation cable one is referred to as a "value setter" cable which you can see in action with the `valuesetter` module and a couple of others. And the other modulation cable type you can see in for instance the `macroslider` module.

The difference is slight and usually you don't actually need to know that they are different but value setter cables usually need to be triggered to send their value to the target while the other always sets the value immediately.

### Grid (grey with grid graphic)
![Example of a grid cable](https://github.com/BespokeSynth/BespokeSynthDocs/assets/211381/bc503cb2-7609-420f-b996-e76b48cf7722)

A grid cable can connect grid controllers to modules that can receive grid like information like for instance a `midicontroller` to a `drumsynth`. In most cases the functionality can also be done with notes instead.

### Special (grey)
![Example of a special cable](https://github.com/BespokeSynth/BespokeSynthDocs/assets/211381/9afb287b-5953-4418-b26a-97ea20f74861)

There are some cables that have completely custom behavior such as the `snapshots` module connector or the `looperrecorder` looper connection cables.

## Copying modules

-   hold alt and drag module by it's title bar

## Deactivating and activating modules

-   click dot before module name in title bar

## Deleting modules

-   lasso select modules you want to delete and then press backspace
-   use triangle menu in module title bar and _delete module_ button

## Patching cables

-   drag from dot at the bottom of source module to destination module
-   click the dot at the bottom of source module and then dot in title bar of destination module
-   note that you can only connect which have right type of signal (e.g. cannot connect `notesequencer` output to `gain`)

## Splitting cables

-   hold shift and drag from where you want to split cable
-   if you are splitting audio cable, `send` module is created

## Deleting cables

-   drag cable from either end and hit backspace

## Inserting a module into cable path

-   hold shift and then drag bottom dot of module to target

## Setting the precise value for a slider

-   hover the mouse over slider, enter the desired value using number keys and hit enter

## Setting the precise value for an envelope

-   press F2 to switch envelope from graphics view to sliders view

## Creating an LFO on a slider

-   right click slider and LFO popup appears

## Turning an LFO into a regular module

-   click _pin_ in LFO popup

## Managing VST plugins

-   choose 'manage VSTs...' from the 'vst plugins' dropdown in the title bar
