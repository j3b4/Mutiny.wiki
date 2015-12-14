Right now sea navigation implicates the following:
The "globe" variable stored in the Sea Room, hard coded into the typeclass
The "head" command which is performed by the vessel.
The "steer" command which a player uses to make the vessel "head" somewhere... too messy

My thing is I think that "steer" is a command attached to the vessel - available to players inside the vessel. (It's actually available and unlocked to anyone in the same room as the vessel but it exits with a message if the caller is outside the vessel. Probably this is convoluted too and should be replaced with a lock)

1. PLAN B
  1. add all commands to vessel command set
  1. steer
  1. get underway
  1. actually steering should be impossible without way
  1. 