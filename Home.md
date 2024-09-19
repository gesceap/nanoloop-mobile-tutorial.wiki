# Nanoloop Mobile Tutorial

This is a unofficial text Nanoloop Mobile Tutorial. 

It's goal is to be used as a more in depth reference to the built-in help screen of the app.

The hope is that one can quickly review sections to learn specific features of the app.

This tutorial should be sufficient for users of iOS and Android. If there are any fundamental differences they will be mentioned in the sections below.

## General Guide

Let's go over the fundamental aspects of the nanoloop mobile app.

### Interface 

The fundamental nanoloop mobile interface based on a 4x4 grid. It is a 16 step sequence put into a square. 

All aspects of creating sounds comes by using this grid step sequencer.

![4x4_grid]

#### Size & Color

By pressing the ![size_color_menu] button you can change the size of the text. The default value is `96` which will change if you increase or decrease.

|Decrease Text Size|Increase Text Size|
|-|-|
|![s]![i]![z]![e]![minus]|![s]![i]![z]![e]![plus]|

By pressing the black or white mode it will change the interface default colors. 

|Color|black|white|
|-|-|-|
|Screen|![black_mode]|![white_mode]|

Both `size` and `color` are a global app setting.

#### Help
 
To get help use the `?` Menu by tapping ![?] 

It will display a good overview of the app and how to get started.

If at any time you need more details about a button just tap and hold for tips to be displayed.

#### Pattern Mode

By tapping on the pattern mode button ![pattern] you can modify the currently playing pattern in the step sequencer. This is the default screen when starting a new project.

![step_sequencer] 

Pattern mode is the default when starting. Sometimes it is referred to as live mode.

##### Notes

Adding a note is done by tapping any square on the pattern grid. the default value is `C`. You can change the note by touching the square on the grid and dragging up or down. 

    IMAGE NOTES

A note will change by semitones/half steps. There is no "flat" symbol and all notes are shown in their "sharp" form by adding a symbol ![sharp].

Here are some examples:

|Example|Flatted|Sharped|Nanoloop|
|-|-|-|-|
|Note|$D\flat$|$C\sharp$|![c]![sharp]|
|Note|$A\flat$|$G\sharp$|![g]![sharp]|

**Note Parameters**

Each parameter for the notes are shown directly below the 4x4 pattern grid. They will change depending on which instrument is chosen for each channel.

Check out the instruments section to learn more about specific parameters.

The parameters can be changed on a per step basis by tapping first the parameter then sliding up and down on the note. 

![parameters_changing_gif]

The changes to the parameters on the note in a pattern apply additively to the global parameter settings for the instrument. For more information read the section about instruments. 

**Muting & Cutting**

A note can be muted by taking the volume down to zero which changes the note to a equals symbol ![equals]

This has the additional effect of muting all notes playing in that channel when the step plays.

**Random**

To add randomness to any pattern tap multiple times on any parameters, including the notes. This will modify each step randomly.

The more you tap 👇 the more random it becomes.

     Randomness gif 

**Meta step**

A meta step can be achieved by flicking left or right on a step in a pattern. It shows up as a note which occupies only half of the step in a pattern.

    Meta step images

Meta step plays every other time when a patterns play. All patterns play the left/right step together either in live or song mode. (i.e. a global modulo 2 for every other time patterns play)

When a meta step is on the left it plays the first time, when it is on the right it plays the second time.

Meta step is not available on older versions of Nanoloop.

##### Pause & Play

By default the patterns are all playing.

Pausing the patterns will stop them all from playing. 

|Button|Meaning|
|-|-|
|![pause]|Pause the pattern|
|![play]|Play the pattern where you paused it|
|![pattern_return]|Return the pattern to the beginning|

Returning the pattern to the beginning does not start it. You still will have to press `play`.

##### Pattern Length

A patterns length can be shortened by dragging the ![pattern_length] icon down or up.

![pattern_length_gif]

##### Pattern Shift

To shift all notes in a pattern left/right drag ![shift_pattern] down/up respectively.

![pattern_shift_gif]

##### Shuffle

A shuffle can be added to any pattern by swiping up and down the ![dot] on the left of the pattern grid. It can change values from `.` which is `0` up to `1.0` by tenth intervals `[0.0, 0.1, 0.2, 0.3 ... 1.0]`

Shuffle moves every other 16th step forward a fraction of a step whereas `1.0` would shift the note to the next step.

##### Octave

The octave of all the notes can be shifted up or down by swiping the `0` on the bottom right of the grid up or down. The range is from `-4` to `4` meaning four octaves lower or four octaves higher respectively.

##### Copy & Paste

Copy and paste can happen on a pattern or a channel. 

When copying a pattern, you copy all notes and parameters for that pattern

When copying a channel, you copy all patterns, parameters and instrument for that channel.

##### Channels

A channel is an organization of sequences for a instrument. You have 8 channels in total which appear below the 4x4 grid at the bottom of the screen with the letters a-h

|![a]|![b]|![c]|![d]|![e]|![f]|![g]|![h]|
|-|-|-|-|-|-|-|-|

To rename the letter just hold down 👇 the channel letter and a keypad will show up. You can choose a different letter.

![rename_gif]

###### Instruments

To choose the instrument for the channel, tap the channel then tap the instrument editor ![instrument_editor]

Instruments are associated to a channel, there are four types of instruments to choose from:

|Instrument|Pulse wave|FM|Noize|Sample|
|-|-|-|-|-|
|Image|![pulse]|![fm]|![noize]|![sample]|

Tap the instrument in the upper left hand corner to change the types 

|**Pulse wave instrument**|
|-|
|![pulse_wave_instrument]|

Choosing the pulse wave ![pulse] gives you the following parameters in the instrument editor

|Volume|Attack|Decay|LFO|LFO Frequency|Cutoff|Pulse width|Resonance|
|-|-|-|-|-|-|-|-|
|![volume]|![forward_slash]|![backslash]|![lfo]|![lfo_freq]|![cutoff]|![pulse]|![resonance]| 

Slide them up and down the change the global instrument parameters. 

The `LFO` and `LFO Frequency` apply to the `LFO Shape` chosen above the instrument window

|LFO Shape|Downward|Upward|Alternating|
|-|-|-|-|
|Image|![backslash]|![forward_slash]|![sine]|

The `LFO shape` is applied to what appears next to it in the instrument. Holding down on the icon shows the associated hints.

|LFO Shape|Pitch|Pulse width|Cutoff|
|-|-|-|-|
|Image|![pitch]|![pulse]|![cutoff]|
|Hint|`lfo -> pitch`|`lfo -> pwm`|`lfo -> cutoff`|

For example:

|LFO Shape Name|LFO Shape|Used with|Produces|
|-|-|-|-|
|Down|![backslash]|![pitch]|Decreasing pitch when played|
|Up|![forward_slash]|![pulse]|Increasing pulse width when played|
|Sine|![sine]|![cutoff]|Alternating cutoff will increase and decrease when played|

    TODO ADD POLY NOTES

|**FM Instrument**|
|-|
|![fm_instrument]|

Choosing FM (frequency modulation) ![fm] gives you the following parameters in the instrument editor

|Volume|Attack|Decay|LFO|LFO Frequency|Modulation|Modulation Frequency|Amplitude Modulation|
|-|-|-|-|-|-|-|-|
|![volume]|![forward_slash]|![backslash]|![lfo]|![lfo_freq]|![cutoff]|![fm]|![resonance]|

`Amplitude Modulation` may not be available on older versions of Nanoloop.

The `LFO` and `LFO Frequency` apply to the `LFO Shape` chosen above the instrument window

|LFO Shape|Downward|Upward|Alternating|
|-|-|-|-|
|Image|![backslash]|![forward_slash]|![sine]|

The `LFO shape` is applied to what appears next to it in the instrument. Holding down on the icon shows the associated hints.

|LFO Shape|Pitch|Modulation Frequency|Modulation|
|-|-|-|-|
|Image|![pitch]|![fm]|![cutoff]|
|Hint|`lfo -> pitch`|`lfo -> modulation freq`|`lfo -> modulation`|

For example:

|LFO Shape Name|LFO Shape|Used with|Produces|
|-|-|-|-|
|Down|![backslash]|![pitch]|Decreasing pitch when played|
|Up|![forward_slash]|![fm]|Increasing modulation frequency when played|
|Sine|![sine]|![cutoff]|Alternating modulation will increase and decrease when played|

    TODO ADD POLY NOTES

|**Noise instrument**|
|-|
|![noize_instrument]|

Choosing noize ![noize] gives you the following parameters in the instrument editor

|Volume|Attack|Decay|LFO|LFO Frequency|Phase|
|-|-|-|-|-|-|
|![volume]|![forward_slash]|![backslash]|![lfo]|![lfo_freq]|![noize]|

The `LFO` and `LFO Frequency` apply to the `LFO Shape` chosen above the instrument window

|LFO Shape|Downward|Upward|Alternating|
|-|-|-|-|
|Image|![backslash]|![forward_slash]|![sine]|

The `LFO shape` is applied to what appears next to it in the instrument. Holding down on the icon shows the associated hints.

|*NOTE*|
|-|
|`!`|

There is only pitch available for the LFO on the noize instrument. The change to pitch really modifies the frequency distribution of the noize. Lower pitch sets a lower bar to the randomness creating a lower pitch sound. 

Raising the pitch only has effect if starting from a lower note.

|LFO Shape|Pitch|
|-|-|
|Image|![pitch]|
|Hint|`lfo -> pitch`|

For example:

|LFO Shape Name|LFO Shape|Used with|Produces|
|-|-|-|-|
|Down|![backslash]|![pitch]|Decreasing pitch when played|
|Up|![forward_slash]|![pitch]|Increasing pitch when played|
|Sine|![sine]|![pitch]|Alternating pitch increase and decrease when played|

    TODO ADD POLY NOTES

|**Sample instrument**|
|-|
|![sample_instrument]|

Choosing sample ![sample] gives you the following parameters in the instrument editor

|Volume|Attack|Decay|Offset|Loop Length|Fine Tune|Base Note|
|-|-|-|-|-|-|-|
|![volume]|![forward_slash]|![backslash]|![offset]|![loop_length]|![fine_tune]|![pitch]|

    TODO COPY FROM OTHER INSTRUMENT AND UPDATE

#### Song Mode

Song mode can be used by pressing the button ![song_mode]

You will be shown the following screen 

![song_editor]

You can see a few things in this screen.

There is a sequence editor which is made of eight rows, one for each channel.

|Channel|![a]|![b]|![c]|![d]|![e]|![f]|![g]|![h]|
|-|-|-|-|-|-|-|-|-|
|Empty Channel Sequences|![minus]|![minus]|![minus]|![minus]|![minus]|![minus]|![minus]|![minus]|

Below the sequence editor is the following buttons

|Page Up|Page Down|Paste|Loop Play|Play|Stop|Pattern|Empty|
|-|-|-|-|-|-|-|-|
|![page_up]|![page_down]|![paste_song_mode]|![loop_play]|![play]|![stop]|![pattern]|![minus]|

Below that are the numbers for the sequences.

|![1]|![2]|![3]|![4]|![5]|![6]|![7]|![8]|
|-|-|-|-|-|-|-|-|

##### Composing

There are eight channels in nanoloop, and in song mode there are eight columns.

The eight columns represent each one of the channels, and the number below the sequence editor

By tapping any channel, the cursor becomes orange, you can then tap one of the sequence numbers on the bottom of the screen to add a pattern sequence in that channel.

For example; if I have two sequences in channel `a` and four in channel `b`, I could play them all together in song mode by repeating channel `a` twice and `b` once by making the following sequence

```
  1  1  -  -  -  -  -  -
  2  2  -  -  -  -  -  -
  1  3  -  -  -  -  -  -
  2  4  -  -  -  -  -  -
```

##### Looping

To loop a section in song mode, tap and drag the section in the page of the song editor that you want to loop. It will turn pink.

Then push the loop play button ![loop_play]

![looping_song_mode_gif]

##### Copy & Paste

If you select a section to loop play in the song editor, it is automatically copied. 

Tap the row in the song editor where you want to paste the selected loop and press the paste button ![paste_song_mode] below the song editor.

##### Pages & Cursors

A page is the pattern sequence of all channels. What you see in song mode.

There are 16 pages you can use to make a song.

On the upper left of the pattern sequence window, there are up two three number that are shown

1. The white number is the page which you see.
2. The green number is the page where the song is playing.
3. The pink number is the page where a loop is set.

The order of the numbers is not fixed.

#### Additional features

##### Bank mode

Bank mode allows a single channel to have up to four instruments. It also allows you to use up to sixteen patterns.

When using a sample in one of the channels in bank mode, only that sample can be used in any one of the banks.

To turn on bank mode tap and hold any pattern and press `banks`.

    Bank mode enable gif

You will then see the patterns split into two sections, pattern numbers and banks.

|Pattern|Pattern|Pattern|Pattern|Bank|Bank|Bank|Bank|
|-|-|-|-|-|-|-|-|
|![1]|![2]|![3]|![4]|![upper_a]|![upper_b]|![upper_c]|![upper_d]|

## Advanced Topics

Let's go over some more advanced topics of the nanoloop mobile app.

### Synth programming

#### Monophonic

Monophonic synths are when the `voice` setting is set to ![one_poly] in the instrument screen.

In monophonic (1 voice mode) each new note cuts off the previous note.

Monophonic mode is good for leads and basses.

#### Polyphonic

Polyphonic synths are when the `voice` setting is set to ![two_poly] or ![three_poly] in the instrument screen.

The maximum polyphony for any synth is 3 notes.

When a fourth note is played, the least recent note is disabled. 

Here is an example of a four note pattern:

|sequence|
|-|
|![poly_four_note_sequence]|
 
In the above sequence :point_up: when the `b` note is played, the `c` note is disabled.

|*TIP :moneybag: *|
|-|
|`!`|

You can use the polyphany cut to play multiple chords!

In the previous example, when the fourth note is played, you have changed from a c-major (`c` `e` `g`) to a e-minor (`e` `g` `b`).

##### Arp chords

A way to fake polyphony is by rapid arpeggiation of notes. The sequencer does not allow for speed multipliers so you can play multiple notes quickly and export wave loops for later imports. 

    TODO image or gif of arp + export

* Make an arpeggiation of notes
* Export the sequence
* Import into a channel

The imported arp chord can be looped for more sustain.

#### Layering

One methodology for creating a more right polyphonic synth is layering. This can be done by making a channel with a few sequences, copying the channel and modifying the parameters in the second channel.

    TODO copy paste and modify gif

Some potential things to change in the second channel can be:

* Octave
* Instrument type
* Oscillation
 
#### Detuning

Detuning is taking the synth and slightly changing the pitch. This can only really be done in two ways:

1. Using a sample fine tune ![fine_tune]
2. Using LFO ![forward_slash] & pitch ![pitch] on step

Detuning with (1) is just a step paramter change of fine tune in the sequencer.

    TODO gif pitch sample change in sequence

Detuning with (2) is a LFO parameter change in the sequencer. It requires the LFO being set on the instrument.

    TODO gif LFO in on instrument and sequence

### Bass programming

Bass programming can be done using any instrument type. You can get very good bass sounds by layering or simply using step based parameter changes.

In this section, I will mainly give some tips and suggestions on making bass sounds with different instruments.

For the most part you are going to want to use monophonic mode ![one_poly], otherwise your bass sounds will overlap and become difficult to distinguish. Generally lower bass sounds (sub frequencies) are when the octave is set to `-2` or lower.

#### FM

To get a nice sub sound, FM is the way to go. If you want a simple sub set the modulation ![cutoff] param very low (`0-10`) and the modulation ![fm] to `2`. Modulation values in mid-ranges give nice overtones. 

```
TODO gif with sub bass sound FM
```

modulation values in the mid range loose lower frequencies but are great for layering.

If you want more punchy or clicky sounds, set `lfo` to `lfo -> pitch` then `lfo down` and modifying `lfo amount` and `lfo frequency` will give you a pitched down sound when the note is started. This can be layered with kicks to give a good punch.

```
TODO gif with pitch down FM
```

If you want a more, dirty or acidy sound, set `lfo` to `lfo -> modulation` then `lfo down` or `lfo up` and change your `lfo amount` and `lfo frequency`. If you are using `lfo up` you can get a nice rich sub by also setting the `modulation` to a mid range which will sweep sub frequencies up.

```
TODO gif with modulation and lfo up/down
```

#### Pulse
#### Samples
#### Layering

There are a few types of layering which are interesting to try:

* Multiple instrument layering
* Detuned layering
* Octave layering
* Fixed transpose layering

Any of these techniques can be used together, let's talk about them.

#### Detuning

If you read any section, this is the one to read. Adding a detuned bass, especially a layered detuned bass will give a really rich full bodied sound. To get a bass which is detuned you set `lfo` to `lfo down` or `lfo up`. Then set to `lfo -> pitch`. Finally set the lfo amount low `1-10` and `lfo frequency` very low `1-5`.

What this does it makes the initial tone slightly higher (`lfo up`) or slightly lower (`lfo down`). The note will be slightly detuned and when layered on another bass, it will give a lot of unique overtones. It sounds similar to the chorus effect.

```
TODO gif detuned layered bass.
```

### Wave programming

#### Importing, Loading & Recording
#### Note looping

### Drum Programming

There are two main methodologies to program drums, using wave `synthesis` or wave `samples`.

#### Synthesis

Drum programming using wave synthesis takes advantage of the instruments types available to create drum like sounds to use in the patterns.

#### Samples

Drum programming using wave samples takes advantage of loading pre-recorded waves into a instrument to create drum patterns.

For example, you can load a wav with drum loops or drum stabs into an sample instrument. Drum loops would be a continuous recorded drum loop from a recording, something like a classic drum break. Stabs would be single sounds one after another such as bass drum, snare drum, hihat.

### Effects

There are no built in effects and no way to apply any effects to channels. Therefore to create certain types of effects you have to use multiple channels, samples, or other tricks to create them.

#### Chorus

A chorus effect can be produced by playing two channels with slightly different pitch settings.

#### Delay

A delay effect can be produced by playing the same note at repetitive intervals and changing the note parameters in a sequence such as volume or cutoff.

#### Flanger

A flanger effect can be produced by playing two channels as the same time with the same sample with one having a slightly different pitch setting, specifically fine tune.

#### Distortion

A distortion effect can be produced only by exporting at a instrument or sample at a high volume and then reimporting the new sample into a channel.

[comment]: <> (Screen shots reference images)

[black_mode]: https://user-images.githubusercontent.com/33520071/229642393-e2a49bab-db84-4c24-857d-56a56e38debd.jpg
[white_mode]: https://user-images.githubusercontent.com/33520071/229642411-cb0fb691-31d3-4e01-a9cc-f04cf2e2ee1e.jpg
[file_menu_screen]: https://user-images.githubusercontent.com/33520071/229642395-26a6277a-73d3-4fae-addc-d1dc3bf302b7.jpg
[fm_instrument]: https://user-images.githubusercontent.com/33520071/229642396-9c96603d-6577-4de6-bd51-b731c3ef9a27.jpg
[noize_instrument]: https://user-images.githubusercontent.com/33520071/229642402-efb2dabe-0cf3-4eb7-81cc-c69e17cd32e3.jpg
[pulse_wave_instrument]: https://user-images.githubusercontent.com/33520071/229642403-9807404b-a219-44eb-b694-6bb02e931769.jpg
[sample_instrument]: https://user-images.githubusercontent.com/33520071/229642404-1aca5e22-c147-4b58-a5f4-a01ee8d60084.jpg
[step_sequencer]: https://user-images.githubusercontent.com/33520071/229642410-e9fdcc83-d22e-4f02-9772-26e645770c88.jpg
[song_editor]: https://user-images.githubusercontent.com/33520071/229642407-5c422656-a77a-4e4b-bb84-c727cdd39199.jpg
[song_parameters]: https://user-images.githubusercontent.com/33520071/229642409-84b328d9-ab08-42a7-9ad0-786a84275aab.jpg
[muted_channel_a_instrument]: https://user-images.githubusercontent.com/33520071/229642398-69054226-d001-44f4-a92e-d64e12981927.jpg
[muted_channel_a_song_parameters]: https://user-images.githubusercontent.com/33520071/229642399-8934cbb3-e898-4066-95b0-34497e498ed4.jpg

[4x4_grid]: https://user-images.githubusercontent.com/33520071/229873533-4e926850-6402-4856-a097-3d0e0019c3ff.jpg

[comment]: <> (Font images)

[(]: https://user-images.githubusercontent.com/33520071/229681575-23ffbc0d-07e8-48b5-9863-a79f12540e30.jpg
[)]: https://user-images.githubusercontent.com/33520071/229681576-67322b52-bf2b-4a4d-b14a-d825c6306d64.jpg
[?]: https://user-images.githubusercontent.com/33520071/229681577-cc91ba2d-217d-4d1b-b650-4993a626fe75.jpg
[0]: https://user-images.githubusercontent.com/33520071/229681578-3f812195-f9db-4a04-bc5c-f7bff077eac2.jpg
[1]: https://user-images.githubusercontent.com/33520071/229681579-6c7f3dd3-6394-4a7b-a34f-bda1978ff007.jpg
[2]: https://user-images.githubusercontent.com/33520071/229681580-d1e6f370-ef2a-4db4-8d6d-bf0aa2bbe36e.jpg
[3]: https://user-images.githubusercontent.com/33520071/229681590-9c29fbc7-c156-4a19-844b-e8cb170b86af.jpg
[4]: https://user-images.githubusercontent.com/33520071/229681602-a1756479-04bd-460f-9186-7bc726da9ce6.jpg
[5]: https://user-images.githubusercontent.com/33520071/229681614-4cd39b22-69a8-4fd1-a62f-2ecf9a170359.jpg
[6]: https://user-images.githubusercontent.com/33520071/229681627-3d4c6f9d-e6e7-4226-8d12-64cbabe2ffbd.jpg
[7]: https://user-images.githubusercontent.com/33520071/229681629-6af4aad6-a2b7-42c6-b21c-aded110c5f9f.jpg
[8]: https://user-images.githubusercontent.com/33520071/229681634-ae433101-bf05-4056-8c72-490e3d1b5c68.jpg
[9]: https://user-images.githubusercontent.com/33520071/229681637-3e9c3a4d-0cbd-418b-9f06-7234d9d553e4.jpg
[upper_a]: https://user-images.githubusercontent.com/33520071/229681676-fa202bbf-4733-487b-852d-3b1e70c09dd2.jpg
[upper_b]: https://user-images.githubusercontent.com/33520071/229681681-6cf1ce5e-dad2-4306-afbd-9ca76da6f1e0.jpg
[upper_c]: https://user-images.githubusercontent.com/33520071/229681683-0f11707b-9de8-4062-a20a-5c6e63ff2b8c.jpg
[upper_d]: https://user-images.githubusercontent.com/33520071/229681687-074db2b2-3803-4a98-afa0-bf84a65a513c.jpg
[a]: https://user-images.githubusercontent.com/33520071/229681675-6baa97cc-7432-439b-af79-5ed798d6e826.jpg
[b]: https://user-images.githubusercontent.com/33520071/229681678-76a6df96-ec0f-49c2-a6e6-8e54018205a5.jpg
[c]: https://user-images.githubusercontent.com/33520071/229681682-4ace14f7-d9a8-4917-ba7f-aa5066f88be2.jpg
[d]: https://user-images.githubusercontent.com/33520071/229681684-9f93da83-88b7-4f03-b089-343faf209aac.jpg
[e]: https://user-images.githubusercontent.com/33520071/229681689-51f1941c-7a3a-423e-b751-89f8754d7d4c.jpg
[f]: https://user-images.githubusercontent.com/33520071/229681690-9ca6409a-65f7-46d9-9575-1d88db572f3d.jpg
[g]: https://user-images.githubusercontent.com/33520071/229681691-39a260c7-14c3-41bb-b8c4-41d447ba0491.jpg
[h]: https://user-images.githubusercontent.com/33520071/229681692-ae1c698a-e6b5-4e3c-a89d-b7d6c9942780.jpg
[i]: https://user-images.githubusercontent.com/33520071/229681693-6e78c06c-4420-4422-b94f-6e9afecc080e.jpg
[j]: https://user-images.githubusercontent.com/33520071/229681694-a9e79c69-41f1-4457-8725-d7680cbfa90a.jpg
[k]: https://user-images.githubusercontent.com/33520071/229681695-2ffac7f0-4230-4bba-b293-db8a57f5f9a3.jpg
[m]: https://user-images.githubusercontent.com/33520071/229681697-d77fc084-85d4-407f-b2f8-8a3e87b41909.jpg
[n]: https://user-images.githubusercontent.com/33520071/229681698-e8e5d2de-8e96-49fe-8ef1-9340a350def5.jpg
[o]: https://user-images.githubusercontent.com/33520071/229681699-c570fd60-5329-40ce-b111-99315d618bf0.jpg
[p]: https://user-images.githubusercontent.com/33520071/229681701-7f2c6d33-e00b-4288-a41f-a0060f71e74c.jpg
[q]: https://user-images.githubusercontent.com/33520071/229681702-65c03a7e-e38a-45d3-88ab-f6ef472eb0fe.jpg
[r]: https://user-images.githubusercontent.com/33520071/229681703-c25ee604-933a-4a5b-9960-c5d50e5e3586.jpg
[s]: https://user-images.githubusercontent.com/33520071/229681705-bd17767c-20e8-479b-bc8f-27e9548daaf3.jpg
[t]: https://user-images.githubusercontent.com/33520071/229681706-6013532d-6840-461f-92be-356cb24c9067.jpg
[u]: https://user-images.githubusercontent.com/33520071/229681707-0fadda15-e8c4-426c-a874-dddaf6820cf1.jpg
[v]: https://user-images.githubusercontent.com/33520071/229681710-248857b1-882e-43af-b4b5-57853c8ec4ff.jpg
[w]: https://user-images.githubusercontent.com/33520071/229681714-a4a2e9a6-e298-40b0-bd7d-651195175d34.jpg
[x]: https://user-images.githubusercontent.com/33520071/229681716-d724dced-6516-4b19-a6c8-e45cf910e557.jpg
[y]: https://user-images.githubusercontent.com/33520071/229681717-5f4e9364-6378-4d02-9643-e46bc509d016.jpg
[z]: https://user-images.githubusercontent.com/33520071/229681720-42435ce0-ba8b-4280-9f9c-b3c39f3b4517.jpg

[page_up]: https://user-images.githubusercontent.com/33520071/233695318-815cc2c2-747a-4c84-9bcf-fa10ad0b6246.png
[page_down]: https://user-images.githubusercontent.com/33520071/233695383-e492bc8a-832e-4073-b34c-79417a7f0633.png
[size_color_menu]: https://user-images.githubusercontent.com/33520071/232339497-903a60f3-2cb4-4eca-829b-42cab42c9fb3.png
[low_bracket]: https://user-images.githubusercontent.com/33520071/229681582-e5c4e86c-3c20-4a0c-a863-832aa70ecab0.jpg
[plus]: https://user-images.githubusercontent.com/33520071/229681583-9188f145-66d1-4629-ba0b-3e48c77036cd.jpg
[loop_play]: https://user-images.githubusercontent.com/33520071/229681584-bd3d72c2-9332-45c5-9fd9-c16356cc7704.jpg
[minus]: https://user-images.githubusercontent.com/33520071/229681587-e4123f93-150e-4364-9d40-f6ca1d27b8ea.jpg
[dot]: https://user-images.githubusercontent.com/33520071/229681588-ceffbe15-578b-4002-8351-9e4918d1498e.jpg
[hyphen]: https://user-images.githubusercontent.com/33520071/229681589-e356cb9f-a3dd-4407-942e-86ef77b4800a.jpg
[stop]: https://user-images.githubusercontent.com/33520071/229681592-c79a262c-da16-49b9-8ae4-fb50e4815da6.jpg
[one_poly]: https://user-images.githubusercontent.com/33520071/229681595-6e2bad04-627d-4231-99e8-c03c05ef4b75.jpg
[two_poly]: https://user-images.githubusercontent.com/33520071/229681596-fd8c4305-85a5-44cb-943e-4d042e3f949b.jpg
[three_poly]: https://user-images.githubusercontent.com/33520071/229681598-ebbe3282-45ae-454a-ab01-0eafccc8281d.jpg
[mono_effect]: https://user-images.githubusercontent.com/33520071/229681599-731e7313-d433-48bf-a7f4-cb86a57e718c.jpg
[stereo_effect]: https://user-images.githubusercontent.com/33520071/229681600-3ae57342-d100-42e7-af26-556c81e48a7a.jpg
[backslash]: https://user-images.githubusercontent.com/33520071/229681604-0e5e3e14-ba48-4c43-a7d7-bb51ffa39189.jpg
[cutoff]: https://user-images.githubusercontent.com/33520071/229681605-5e6786f2-d72b-4ca9-b5bd-cec3775115f1.jpg
[side_divide]: https://user-images.githubusercontent.com/33520071/229681606-192e361d-d4db-4583-89ca-8b5fc99a87c3.jpg
[lfo]: https://user-images.githubusercontent.com/33520071/229681607-0aafd2b9-df1f-4721-97c4-3bd76477167f.jpg
[lfo_freq]: https://user-images.githubusercontent.com/33520071/229681611-f10f74c3-6cc4-44bf-8db4-e46d26eccd0e.jpg
[pitch]: https://user-images.githubusercontent.com/33520071/229681612-69e9cac6-7fc5-4c7d-83be-322df63922e7.jpg
[pattern]: https://user-images.githubusercontent.com/33520071/229681615-04219148-1dbb-4f5a-9e1c-f66a8ee3430f.jpg
[loop_length]: https://user-images.githubusercontent.com/33520071/229681617-5fefb02c-57ce-4caf-92d9-ac3f74a4ecfc.jpg
[fine_tune]: https://user-images.githubusercontent.com/33520071/229681620-4e05d251-6156-40a0-9097-4d92060a4021.jpg
[divide]: https://user-images.githubusercontent.com/33520071/229681621-7c4c4df1-5df9-4be7-a685-fe191b55af6c.jpg
[record]: https://user-images.githubusercontent.com/33520071/229681625-cf2aa939-64dc-4854-b728-a7de7c0d1a90.jpg
[mono2]: https://user-images.githubusercontent.com/33520071/229681628-bc95f056-a218-4875-a124-90306b12cacb.jpg
[equals]: https://user-images.githubusercontent.com/33520071/229681631-90f25dbd-66ff-44ee-8d85-7cda25e452bf.jpg
[size_color]: https://user-images.githubusercontent.com/33520071/229681632-d2b5db4c-7c3f-4dfe-8e80-f416410fbda5.jpg
[size_color2]: https://user-images.githubusercontent.com/33520071/229681638-32d18e84-8c65-4c29-b66d-5e9ca1c7e43d.jpg
[squares1]: https://user-images.githubusercontent.com/33520071/229681640-cc249357-c1a1-4e1b-be14-955971eb2f95.jpg
[sharp]: https://user-images.githubusercontent.com/33520071/229681644-ec6d012e-fb74-4ebd-a6e6-3e65c488d2d7.jpg
[pulse]: https://user-images.githubusercontent.com/33520071/229681645-cc1d93ef-3e22-40e9-82cb-daf279c860e0.jpg
[fm]: https://user-images.githubusercontent.com/33520071/229681647-fe36f66e-f408-443c-808a-61affe5a191b.jpg
[noize]: https://user-images.githubusercontent.com/33520071/229681648-9c47d490-75c8-45cf-87e6-0104195882d6.jpg
[sample]: https://user-images.githubusercontent.com/33520071/229681649-ba4063d8-708b-47e2-b8d7-4820bb7cc12e.jpg
[resonance]: https://user-images.githubusercontent.com/33520071/229882478-da07f499-e8e6-46e0-9104-480ef4a2aaf3.jpg
[paste_song_mode]: https://user-images.githubusercontent.com/33520071/229681650-29e97eaa-1700-48d3-8202-8152a3bbfb6f.jpg
[top_bracket]: https://user-images.githubusercontent.com/33520071/229681651-6a35b8e5-d4e5-4dfb-bcef-3014f91643ac.jpg
[offset]: https://user-images.githubusercontent.com/33520071/229681653-f9be9ff3-45f9-40d3-bc9f-bf1c3001abe0.jpg
[play]: https://user-images.githubusercontent.com/33520071/229681655-cf191adf-5272-4d13-b2ff-1fc9f7acb514.jpg
[pause]: https://user-images.githubusercontent.com/33520071/229681657-42838c1a-c692-4e06-bf27-e2ab38a4738e.jpg
[pattern_return]: https://user-images.githubusercontent.com/33520071/229681660-bef9f33b-6215-4f32-bf16-542d337ca1c0.jpg
[sine]: https://user-images.githubusercontent.com/33520071/229925398-cbe97d59-786e-4d44-9c08-ccbe3224eaa1.jpg
[volume]: https://user-images.githubusercontent.com/33520071/229681661-4e25f2a5-beb3-403d-9bcf-aab4ca97e9db.jpg
[forward_slash]: https://user-images.githubusercontent.com/33520071/229681662-cc6de864-a713-4215-b249-0b0be54da731.jpg
[pattern_length]: https://user-images.githubusercontent.com/33520071/229681663-f6a61b2b-0d93-4a13-be85-0e9b2ef9d002.jpg
[shift_pattern]: https://user-images.githubusercontent.com/33520071/229681664-2ab1435a-042c-4625-bcf1-e8b020a56920.jpg
[double_slower]: https://user-images.githubusercontent.com/33520071/229681666-cc126496-61a0-4d98-a6e6-a86aef3a3ed8.jpg
[file_menu]: https://user-images.githubusercontent.com/33520071/229681667-693e2174-e734-4b21-844d-60876a764bda.jpg
[double_faster]: https://user-images.githubusercontent.com/33520071/229681668-7c221224-6146-4e35-bc2d-eef58daf5b54.jpg
[slower]: https://user-images.githubusercontent.com/33520071/229681669-582590d9-ab8d-4a53-80e9-ec4340ea9101.jpg
[faster]: https://user-images.githubusercontent.com/33520071/229681671-0b9ebf2c-dbef-4f7a-b822-02b6fe9b7718.jpg
[song_editor]: https://user-images.githubusercontent.com/33520071/229681672-0a1f9dfb-539f-4cca-8375-2ddf39ff06f5.jpg
[instrument_editor]: https://user-images.githubusercontent.com/33520071/229681673-8a4e12e3-1598-4b7a-b5b3-fe062dd4b291.jpg
[shift_pattern2]: https://user-images.githubusercontent.com/33520071/229681674-48102665-5348-4b29-a89c-edd1f6a0d1f7.jpg
[song_mode]: https://user-images.githubusercontent.com/33520071/231838660-79960f5b-979a-47ff-a73b-dc288b92dff3.png
[poly_four_note_sequence]: https://github.com/gesceap/nanoloop-mobile-tutorial/assets/33520071/67f4def4-c8f6-4bbe-aa74-789f91071d51

[comment]: <> (GIFs)

[pattern_shift_gif]: https://user-images.githubusercontent.com/33520071/230663496-f468c0b5-efee-4c2b-ab18-a4598393b4f0.gif
[pattern_length_gif]: https://user-images.githubusercontent.com/33520071/230664029-c55ba576-b0f9-441b-a1e6-3b3e8757d233.gif
[parameters_changing_gif]: https://user-images.githubusercontent.com/33520071/230664731-b9b2f194-cb53-453c-a6fc-edceb9bd9951.gif
[rename_gif]: https://user-images.githubusercontent.com/33520071/231287137-e949ef79-967d-4b02-95a9-e4ca5c2d23e0.gif
[looping_song_mode_gif]: https://user-images.githubusercontent.com/33520071/233696617-e854f37a-7d87-47b7-a24b-151c6095d606.gif
