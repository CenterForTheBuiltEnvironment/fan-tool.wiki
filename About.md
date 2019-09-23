![CBE](https://cbe.berkeley.edu/wp-content/uploads/2018/10/CBE-logo-2018.png)

## What does this tool do?
This tool allows designers to quickly select and layout ceiling fans to meet given airspeed requirements (or other constraints) in a given room. 

## How do I use it?
The tool loads with an example use case for demonstration purposes. The user inputs are all contained in the left frame,  within the area that has a light blue background. This includes expandable sections for describing: the room dimensions (e.g. ceiling height), fan related constraints (e.g. limit the percentage maximum fan speed), airspeed related constraints (e.g. the range of desired minimum airspeeds in the room), and advanced settings (e.g. the acceptable minimum mount distance). The inputs section ends with a table within which the user can select candidate fans from a list. We have populated this list with the characteristics of 9 anonymous (but real) fan types. Using the 'Add' button above the table, users can add specific fan types that they are considering, and then select the newly added candidate(s) for consideration. 

The 'Solutions' table (top right) then shows the set of solutions that are considered viable given the selected inputs - e.g. for this size room, for the selected candidate fan(s) - and selected constraints - e.g. this range of acceptable minimum air speeds in the room. Here, a viable solution is defined as one in which the ceiling fan meets safety requirements, conforms with recommended guidance, and provides results that are within the constraints defined by the user. 

## How does the tool work? 
The tool's intent is to provide a relatively even coverage of air speeds across an entire room. With a single fan, the best way to achieve that is to place the fan at the center of the space. With multiple fans, the best way to achieve that is to locate adjacent fans at equal center-to-center spacing, with half that spacing between the fan center and any wall that is immediately adjacent to a fan. Thus, these are the solutions that the tool identifies. However, it is important to note that ceiling fans can be installed anywhere that meets manufacturer, safety and code related requirements for that fan and application - they certainly do not _need_ to be centered in a room, or to be laid out in a perfectly uniform grid. Ceiling fans can be located so as to better co-ordinate with aesthetic, lighting and/or structural requirements. However, due to the limitations of the measurement data-set on which the models underlying this tool were built, the further the actual fan layout differs from that identified by the tool, the less accurate the airspeed estimates will be.

Note also that in some cases there may not be a viable solution for a selected fan at all. For example, starting from the example use case that loads automatically, selecting a 4.3m (14 ft) diameter fan as a candidate fan will not add any new solutions to the Solutions table. This is because there are no viable solutions - the selected 3.7 m (12.1 ft) ceiling height is too low given the blade height requirements (this fan must be mounted with blades above 3.1m or 10 ft) and recommended mount distance (this fan requires a distance of 2.8 ft from blade to ceiling) for a fan of this size.

- For more detailed information, read the [User Guide](https://github.com/CenterForTheBuiltEnvironment/fan-tool/wiki/User-Guide). 
- For quick answers to questions, please take a look at the [FAQs](https://github.com/CenterForTheBuiltEnvironment/fan-tool/wiki/FAQ). 

If these resources don't provide the information you are looking for, or if you would like to contribute to this tool, please contact [Paul Raftery](https://cbe.berkeley.edu/about-us/people/paul-raftery/) directly.
