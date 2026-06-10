# Point Enumerator

Shapes for the final dig are supplied by any Point Enumerator. Any formula that fully scans the shape you want will work. I built a square by holding a Point, iterating through each point where both coordinates are less than the stated Size.
I could have used a modulo based coordinate iterator but ultimately figured just keeping and modifying a Point would be a bit cheaper than making a fresh Object for each Point.