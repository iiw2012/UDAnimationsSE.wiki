### How to define existing animations from SLAL Pack
An example how to define existing animations from SLAL Pack to use in UD struggling.

![image](https://user-images.githubusercontent.com/110040088/202886471-d6bd63d3-e2d0-4d67-8586-3fbe0a365d53.png)
1. Button to create JSON file from selected rows.
2. Button to create FNIS file from selected rows.
3. Animation event name (like in original FINS***.txt from SLAL Pack) for the first actor (the one who struggling).
4. Animation event name (like in original FINS***.txt from SLAL Pack) for the second actor (the one who helping).
5. An indication that the animation is part of a sequence (for SLAL Pask this is always the case). So when the file is generated, an array of animation events will be created and written (using the _S# replacement).
6. Rate of aggressiveness (from the second actor towards the first). Could be negative. Currently not in use.
7. Rate of lewdiness. Currently not in use.
8. A table with marks of DD for which this animation is suitable. Any number greater than 1 will do.
9. A table with marks for the constraints on the first actor that are appropriate for this animation. The number 1 indicates an optional constraint, 2 indicates a mandatory constraint.
10. A table with marks for the constraints on the second actor that are appropriate for this animation. The number 1 indicates an optional constraint, 2 indicates a mandatory constraint.

Consider the third line in the example. It defines the animation that will be selected for attempts to struggle from devices with zad_DeviousBra or zad_DeviousYoke keywords. At the same time, the actor must be equipped with Devious Yoke. Other than that, the actor is not allowed to wear anything other than Hobble Skirt, Mittens or Ankles Chains.

### How to define solo animations
...
![image](https://user-images.githubusercontent.com/110040088/202887564-4b0f5a03-6afc-4485-9cb5-35f7dab0a29a.png)


### How to define animation with variants
...
![image](https://user-images.githubusercontent.com/110040088/202887669-e99afd5d-b022-40b6-bb6b-a0934f839577.png)
