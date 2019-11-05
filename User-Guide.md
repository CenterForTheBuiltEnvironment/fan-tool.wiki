![CBE](https://cbe.berkeley.edu/wp-content/uploads/2018/10/CBE-logo-2018.png)
# CBE Fan Tool User Guide

This User Guide is a work in progress.

## Table of contents
* [Scope](#scope)
* [Calculation method](#calculation-method)

## Scope
This tool allows designers to quickly select and layout ceiling fans to meet given airspeed requirements (or other constraints) in a given room.

## Calculation method
The tool uses models to predict the airspeed distribution in a given combination of room and fan related characteristics, along with knowledge about constraints related to these inputs. The tool generates solutions using the following steps.

### Step 1: Assess cell size and aspect ratio constraints:
For the room length and width defined by the user, the tool calculates a set of fan layouts such that:
*  the absolute size of an individual fan cell is within a reasonable range (see Cell size slider in the Advanced Constraints for default values) given the underlying laboratory test dataset, and practically recommended room sizes for fans between 4 and 14 ft in diameter
*  the resulting fan cells are reasonably square, that is the aspect ratio (length/width) is close to 1 (see Maximum cell aspect ratio slider in the Advanced Constraints for maximum default value).
*  the fan diameter to cell size ratio is within a reasonable range of typical applications (see Diameter to cell size ratio slider in the Advanced Constraints for default values). Here the cell (or 'room') size is calculated using the square root of the floor area to account for non-square cells.
* the number of fans in either direction is within the acceptable range defined by the user (see # fans in X or Y direction slider in the Advanced Constraints for default values).

### Step 2: Assess blade height constraints
Given the set of candidate fans selected by the user, the tool calculates whether or not the fan will 'fit' in the ceiling height defined, and at what height it will be mounted. There are several components to this. 
* all fans must be mounted such that the blades are _at least_ 2.1 m (7 ft) from the floor.
* fans that meet UL 507 tip speed and thickness criteria may be mounted at or above 2.1 m (7 ft).
* fans that do not meet the UL 507 criteria must be mounted at or above 3.05m (10 ft). 
* fans should be mounted at a distance from the ceiling that avoids 'starving' the fan. This distance depends on the fan diameter, but one it is larger than 0.25 times the fan diameter there is little effect. (see minimum mount distance slider in the Advanced Constraints for default minimum value).
* in addition to the above, the tool allows the user to constrain the blade height. The fan must be mounted within the acceptable range of blade heights defined by the user (see blade height slider in the basic Constraints for default values).

The tool then calculates the minimum and maximum allowed blade height, and only retains solutions which have a blade height that fits within all of the above constraints - i.e. the minimum allowed height does not exceed the maximum allowed height. For the retained solutions, the tool places the fan in the middle between the min and max allowed heights.

### Step 3: Assess air speeds
The tool calculates the minimum, area-weighted average, and maximum airspeeds in the room using the experimentally derived equations described [in this article](https://escholarship.org/uc/item/4p479663). See the Appendix in that article for a worked example of the calculation for a seated occupant. There are two modifications made to account for the fact that these experiments all took place in square cells, whereas the fan cells in the tool are not typically square. 
1) the tool also divides the minimum air speed estimate by the cell aspect ratio to account for the lower air speeds that can be expected from non-square rooms. Until more experimental data is available, this is our best estimate for this effect.
2) the tool uses the square root of the floor area as the characteristic room width.

Once the tool calculates the airspeeds, it only retains solutions with results that fit within the constraints defined in the 'Which design air speed ranges?' input drop-down. 

### Step 4: Assess additional metrics
In addition to the above, the tool also calculates additional metrics: 
* the Uniformity of the air speeds in the space, using the same method as described in the laboratory experiments: 1 - (difference between max and min airspeed)/(max airspeed). The tool only retains solution with uniformity results within the range defined by the Uniformity slider (under Advanced Constraints).
* the fan air speed, calculated by dividing the rated airflow by the circular area swept by the fan blades.
* the cooling effect associated with the minimum, area-weighted average, and maximum air speed in the space according to the ASHRAE 55 definition.

### Limitations 
The underlying models are based on full-scale laboratory tests. Though these tests covered a wide range of fans and room sizes, for all test cases, the fans were centered in a square room so as to provide the most coverage. Cases with non-square rooms an/or off-centered fans will yield less accurate results.
