# The Universal Project File

**First off, the credit for this idea goes to [Isogash](https://www.reddit.com/u/Isogash) and their comment in [this Reddit thread.](https://www.reddit.com/r/edmproduction/comments/6mbm4c/why_dont_we_as_musicians_have_a_platform_similar/)**

## They presented and idea that I want to help bring to life: a universal project filetype.

### I've come up with a framework for such a format:
* It must be open-source and community-based (Probably will be GitHub-based and the community can fork, improve, etc.)
* It will contain a way to match "DAW-specific plugins" (compressors, EQs, etc.) and will store the settings of such plugins plainly and openly so they can be easily applied to different types of plugins.
* It will also contain data for specific VSTs and will have a way to inform the user of incompatibility due to them not owning 'X' plugin.
* There would be no channels or plugin lists, just a routing tree with input and output nodes. Channels are just a series of plugins with fader and pan, it's up to the DAW to interpret it as a channel. (This may also contain metadata such as channel names) All nodes are mono, but plugins can define two input and output nodes for stereo routing. Sends are just done as connecting an output node to input nodes. Mixing is also a separate output node going to a single input node. (the master fader)
* Nodes should only support one data type, but the extensibility allows you to easily run midi next to audio. Hybrid midi/audio tracks would just be 2 separate tracks combined with custom hybrid metadata, where the audio output nodes go through each audio plugin, and the midi nodes go into/through each midi plugin.
* Tracks would ideally be a list of audio/midi/automation clips of defined lengths at particular points in time, but really a clip is the same thing, so there would be no differentiation between tracks and clips, just that a clip is nested within a track. Automation can, therefore, be on a track, or embedded into a clip without having to be distinctly defined as separate things.
* It wouldn't force the use of MIDI. Nodes should be able to route custom data-types, event-queue or stream based without having to change the standard. This way MIDI successors could be supported easily. It would simply save any MIDI, audio, or other data as accompanying files that it would read.

### These are the areas that would need to be researched and worked on:
* Timing compatibility (MIDI timing, global tempo and changes to it, timecode placement, etc.)
* File hierarchy for accompanying files and the most efficient, organized, and open way to sort them and read them.

### Short-term goals:
* Develop a DAW that utilizes this filetype as a proof-of-concept.
* Develop something to convert existing project filetypes to this new filetype and vice versa.

### Long-term goals:
* Create a substantial, working filetype that can be presented to the developers of popular DAWs for implementation.

### The end goal:
* Native support in DAWs
* Universal compatibility between DAWs

## Together we can reach this end goal!