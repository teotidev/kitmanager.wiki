* This needs to be a self contained StackScreenNavigator that could be loaded into
another application's base Screen.

# Screens

## Setup
* newTargetCheck unselected - browse for directory
* newTargetCheck selected - browse for .caustic file

Selecting new target will clear the targetFile for the session, a directory must be selected.

## Add

## Export

- Slots - display used/unused slots for insert selection
- Package - find .cpack manifest to load into session(1..*) kits to load in Kit screen
- Kit - select the kit to load into selected slot

## Notes

- find target .caustic file (for now just supporting empty files, need to manage 2+ kits
  for kits IE BeatBox that need 2 slots to be filled)
- get all machines in MachineSlotItem instances (can be emtpy or has existing machine)
- select which empty slot to insert a packages preset/midi
- find the source package kit/preset, this will allow .xml files that are package manifests
- select the manifest's kit/preset to load
  - (if a BeatBox preset has more than on kit, for now, select the kit)


- create the machine BeatBox/PCMSynth into the selected slot
- load the preset into the machine
- load the midi into the patterns, if 2 kits (Maschine), paste the MIDI correctly 0..7, 8..15

- back to main screen, allow the sequence to repeat
- save the .caustic file target

