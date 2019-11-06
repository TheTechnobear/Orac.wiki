
There are 10 chain slots available in Orac labelled A1, A2, A3, B1, B2, B3, B4, C1, C2, and C3. The Chain Slots are where you can load modules as you design your own Orac presets. They differ from the System Slots that only contain the Router and Clock utility modules, and the Pre/Post slots that typically will be an effect applied either to everything after or before the Chain Slots. 

On the Organelle we can see how they are laid out over the keyboard.
(To access a Chain Slot in Orac on the Organelle hold down on the encoder while pressing the corresponding key shown in the image above.)
![](https://aws1.discourse-cdn.com/standard17/uploads/critterandguitari/optimized/2X/a/ab62badc138168d600eff58c2d9e30804ed677ef_2_690x210.jpeg)



# Note Thru

Each chain slot has a Note Thru property. Note Thru is necessary when MIDI note messages need to be passed along the chain to subsequent modules. For example:

A1 seq2 -> A2 brds mono -> A3 basic mono -> (chain midi output enabled)

Without Note Thru, just A2 plays (brds mono), not A3, and no midi is sent out.

If Note Thru is 'on', on A2 only, we A2 and A3 respond to the sequencer producing a unison effect, but no MIDI is sent out. If Note Thru is 'on', on A2 and A3, then A2 and A3 play (unison effect) and also MIDI is sent out as well.

Note Thru is off by default because it can create unusual side effects. Imagine seq2 -> brds mono -> clds. The clds module will respond to note messages by changing its pitch. This may be unexpected by many users, but might also be a desirable outcome.  