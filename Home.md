#  Analyzing Ionospheric Disturbances with Incoherent Scatter Radars 

Incoherent scatter radars are great for observing the [ionosphere](https://en.wikipedia.org/wiki/Ionosphere). They are great because they are not confined to the E-region of the ionosphere. However, due to large range, the resolution of the signal is weak and requires large transmitter power. 

This project uses data from [Millstone-Hill ](https://en.wikipedia.org/wiki/Millstone_Hill)radars from the [HayStack Observatory ](https://en.wikipedia.org/wiki/Haystack_Observatory) in Westford, Massachusetts and analyzes electron density, ionospheric temperature, and line of sight velocity to infer about ionospheric disturbances. It is important to know that the Millstone-Hill radars consist of a [Zenith](https://astronomy.swin.edu.au/cosmos/Z/Zenith) Single-Pulse radar and a steerable antenna. The steerable antenna is capable of performing an [azimuthal](https://en.wikipedia.org/wiki/Azimuth) sweep as well as an elevation sweep. They are used in combination to perform experiments. 

[Wonderful Visualization of the Antennae](https://www.youtube.com/watch?v=0IAr4XlvBkE)



# Accessing Data 

The Madrigal Database at Haystack Observatory offers functions to download data through an API. It is recommended that one downloads in hdf5 format since MATLAB has built in functions designed to work with these. 

 




