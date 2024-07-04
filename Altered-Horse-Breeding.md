Horse breeding is modified to make foal's stats more similar to their parent's stats. The altered breeding can be turned off and the values that affect breeding can be configured as well.
  
- A random number between 0 and 1 is generated as a random weight so the initial foal stat can be anywhere between the two parent stats.
- A random number between the max and min percentage of the base vanilla stat is generated as a bonus to be added to the foal's stat.
- The actual calculation is:
  ```
  foalStat = ((parent1Stat)*randomWeight) + (parent2Stat*(1-randomWeight)) + bonus
  ```
- Finally, the stat is checked to make sure it is between the max and min allowed stats. If the new stat is too high or too low, it is set equal to the max or min value it goes past.