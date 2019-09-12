![CBE](https://cbe.berkeley.edu/wp-content/uploads/2018/10/CBE-logo-2018.png)
# CBE Fan Tool Frequently Asked Questions (FAQ)
This document contains frequently asked questions about the CBE Fan Tool. Users can find more information in the [About page](https://github.com/CenterForTheBuiltEnvironment/fan-tool/wiki/About), [User Guide](https://github.com/CenterForTheBuiltEnvironment/fan-tool/wiki/UserGuide), and CBE Ceiling Fan Design Guide.

##### [What if the floor plan is not a rectangle?](#what-if-the-floor-plan-is-not-a-rectangle)
##### [What if the ceiling height varies?](#what-if-the-ceiling-height-varies)
##### [What is a fan 'cell'?](#what-is-a-fan-cell)
##### [How accurate are the air speed predictions?](#how-accurate-are-the-air-speed-predictions)

### What is a fan 'cell'?
We define the 'cell' around a fan as the volume closest to that fan. For a room with a single fan, the cell matches the room dimensions. For an array of fans in a room, the dimensions of each fan match the on-center spacing between fans in the x- and y- directions.

### What if the floor plan is not a rectangle?
Use the average width and length of the room, ensuring that the total floor area remains the same as the actual floor plan.

### What if the ceiling height varies?
Use the average ceiling height of the space.

### How accurate are the air speed predictions?
It depends. For a square (or close to square) floor plan or fan cell, with the fan mounted at the center of each cell, and without furniture in the room, we expect the accuracy will closely match that of the models underlying the tool described [in this article](https://escholarship.org/uc/item/4p479663). These models are simple linear regressions based on a large dataset of laboratory experiments described in more detail here. In brief, the typical (i.e. median) accuracy is approximately +/- 10% for the lowest airspeed and area-weighted averages in the room. For the highest air speed in the room the accuracy is approximately +/- 20%. This is less accurate as the highest air speed occurs directly under the fan, and is depends on the blade geometry of the selected fan type.

However, there are few real-world applications where each fan will be perfectly centered in a square 'cell' and where there is no furniture present. The less the real-world situation fits with those assumptions, the less accurate the results will be. We cannot say how much poorer further laboratory tests, and without requiring far more input from the user than is feasible for a quick, easy-to-use web tool.

That said, we can estimate the effects based on reasonable assumptions.

For fan cells that are far from square, we believe it likely that the lowest air speed estimate (and uniformity) will be lower than estimated by the model. However, the  area-weighted average airspeed will likely remain similar as long as the cell aspect ratio is below 1.25 (the default maximum constraint on this parameter). However, the accuracy of the highest air speed estimate will probably remain similar. That is because the highest air speed occurs directly under the fan and is primarily driven by the fan, not the room geometry.

Similarly, fans often must be placed 'off-center' within their cell due to practical constraints. For reasonably off-center fans (e.g. those that are less than 0.1 times the cell width or length off-center), we expect similar effects as with non-square cells above.

In cases with furniture directly under the fan, the highest airspeed will likely be higher, as will the area-weighted average air-speeds. More information and measured data can be found [in this article](https://escholarship.org/uc/item/3pq2j9mh).
