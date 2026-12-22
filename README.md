# kicad-practice

My KiCad PCB design practice boards.





\## LED practice board



!\[LED board top](images/led-image-1.png)

!\[LED board bottom](images/led-image-2.png)



\*\*What I learned:\*\*

\- The full KiCad workflow: schematic, footprints, layout, routing

\- `PWR\_FLAG` tells ERC that power enters the board through a connector

\- Rotating a part can remove trace crossings before routing





\## 74HC595 7-segment display board

Drives a 7-segment display from 3 Arduino pins using a shift register.



!\[7-segment board top](images/7-segment-1.png)

!\[7-segment board bottom](images/7-segment-2.png)



\*\*What I learned:\*\*



PCB design

\- Using net labels and no-connect flags to keep a schematic readable

\- Making a custom footprint by widening a DIP-10 to 15.24mm to match my display

\- Arranging parts to reduce crossings before routing

\- Using vias to cross traces on a two-layer board

\- Using a ground pour on the back layer to connect all the GND pads



Debugging

\- DRC flagged vias placed on through-hole pads, which already connect both layers

