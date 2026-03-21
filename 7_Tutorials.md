# Tutorials

Welcome to the Arps Euclidya patching tutorials. These guides are structured in tiers of complexity to help you master the "Neon Slate" modular canvas.

## Tier 1: Your First Patch

The easiest way to understand the di-graph architecture is a straight passthrough.

1. **Add a Midi In Node**: Open the Library sidebar, type "In", and press `Enter`. This node captures incoming notes and chords from your DAW.
2. **Add a Midi Out Node**: Open the Library, type "Out", and press `Enter`. This is the Euclidean Engine.
3. **Connect them**: Click and drag from the right edge (Output Port) of the `Midi In Node` to the left edge (Input Port) of the `Midi Out Node`.
4. **Play**: Hold down a chord on your MIDI controller. The `Midi Out Node`'s Euclidean Rhythm will fire exactly the notes you are holding, in the order it receives them. Try adjusting the `Rhythm Beats` and `Pattern Beats` on the Midi Out ring to hear the synced changes instantly.

## Tier 2: The "Up / Down" Classic Arp

Now let's recreate the classic linear "Up/Down" arpeggiator using multiple sequence combinators.

1. **The Setup**: Keep your `Midi In` and `Midi Out` from Tier 1, but delete the cable connecting them.
2. **Sort and Reverse**: Spawn a `Sort Node` (which places notes in ascending pitch) and a `Reverse Node` (which inverses any sequence).
3. **Route the Input**: Connect the `Midi In` to *both* the `Sort Node`, then the `Sort Node` output to the `Reverse Node` input. You have now copied the input sequence into two parallel timelines.
4. **Concatenate**: Spawn a `Concatenate Node`. This node takes Sequence A and appends Sequence B to the end of it.
5. **The Final Chain**:
   - Connect the Output of `Sort` to Input A on `Concatenate`.
   - Connect the Output of `Reverse` to Input B on `Concatenate`.
   - Connect the Output of `Concatenate` to the input of the `Midi Out`.
6. **Play**: Hold a chord. You will now hear the classic up-and-down sweep.

## Tier 3: Splitting to Two Outputs

You are not limited to one synth. Let's make a patch that drives a bass synth on Channel 1, and a fluttery arpeggio synth on Channel 2.

1. **The Setup**: Create a `Midi In Node`.
1. **Fold Node**: Route the `Midi In` output to the `Fold Node` input, and set the fold value to 10. This will turn up to 10 notes in the input into a single chord.
1. **Chord Split**: Spawn a `Chord Split Node` and set the mode to `Bottom`. This rips the very lowest (bottom) pitch out of any chord and sends it to Output B (the bottom one), passing the remaining upper notes to Output A.
1. **Route**: Connect `Fold` to `Chord Split`.
1. **The Bass**: Spawn a `Midi Out Node`. Set its MIDI Channel to 1. Connect Output B from the `Chord Split` into this `Midi Out`. Give it a slow, steady Rhythm (e.g., 4 Steps, 4 Beats).
1. **The Melody**: Spawn a second `Midi Out Node`. Set its MIDI Channel to 2. Connect Output A from the `Chord Split` into this `Midi Out`. Give it a fast, syncopated Euclidean configuration (e.g., 16 Steps, 7 Beats).
1. **Play**: Hold a 4-note chord. The root note drives the steady Bass synth, while the upper triad generates a complex flutter on your Melody synth.

## Tier 4: Generative Polymeter

Time to use Macros and algorithmic generation.

1. **The Setup**: Connect `Midi In` -> `Octave Stack` -> `Walk` -> `Midi Out`.
2. **Octave Stack**: Set the stack count to 3. This triples your held chord into three distinct octaves.
3. **Walk Node**: This introduces Brownian motion. Instead of the sequence playing linearly step-by-step, the Walker might take a step forward, stay, or step backward.
4. **Macro Mapping**: Right click the "Forward Probability" on the `Walk Node` and assign it to "Macro 1". Right click "Rhythm Beats" on the `Midi Out` and assign it to "Macro 2".
5. **Automate**: In your DAW, map Macro 1 to a slow LFO, and Macro 2 to your keyboard's ModWheel.
6. **Play**: As you hold a single triad, the sequence spans 3 octaves. The DAW LFO continuously morphs the "order" of the notes from chaotic random walks to linear steps, while you manually push the ModWheel to dynamically increase the density of triggers without changing the melodic phase.
