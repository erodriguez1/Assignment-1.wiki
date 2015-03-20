Elizabeth Rodriguez
Phys 50733: Computational Physics
Assignment 1
        
*All codes associated with the following problems are located in a .py attachment 

2) Altitude of a satellite
 A satellite is to be launched into a circular orbit around the Earth so that it orbits the planet once every T seconds.

A) Show that the altitude h above the Earth’s surface that the satellite must have is, h=((GMT^2)/(4*PI^2))^(1/3)-R, where G=6.67e(-11)m^3kg^-1s^-2 (Newton's Gravitational Constant), M=5.97e(24)kg (Mass of Earth), R=6371 km (Radius)

In order to obtain an equation for the altitude of a satellite, h, one must use the Law of Gravitation. Which states, (m*v^2)/r = (G*m*M)/r^2 where v = sqrt((GM)/r)). In addition one must obtain the orbital radius, but we must obtain an equation for the period of a satellite first. Which states, T = (2*PI*r)/v =(2*PI)*sqrt(r^3/(GM)). Once you rearrange for r you'll have the orbital radius. But, not the altitude. Altitude (h) has the following equation, h = r-R, where R is the radius of Earth that you must account for due to escape velocity that a satellite must overcome. As a result, you'll have h=((GMT^2)/(4*PI^2))^(1/3)-R = r-R

C) Use your program to calculate the altitude of satellites that orbit the Earth once a day (so-called geosynchronous orbit), once every 90 minutes, and once every 45 minutes. What do you conclude from the last of these calculations?
When T=90 min,h=279321.625 m
 When T=45 min, h=-2181559.898 m
 In conclusion, the longer the orbital period is then the satellite will have a higher altitude. So moving high enough will make its orbit match Earth's rotation rate which is clearly shown between the +- sign difference

D) Technically a geosynchronous satellite is one that orbits the Earth once persidereal day, which is 23.93 hours, not 24 hours. Why is this? And how much difference will it make to the altitude of the satellite?
When T=23.93 hr, h=35773762.330 m
When T=24 hr, h=35855910.176 m
Difference = 82147.846 m
There are two ways to measure the amount of time that it takes a planet to rotate; the time it takes the Earth to rotate compared to the stars (23.93 hr) and the time it takes the Earth to rotate compared to the Sun (24 hr). Common time on a typical clock measures a slightly longer cycle, accounting not only for the Earth's axial rotation but also Earth's annual revolution around the sun. The difference is not significant to make any changes due to the altitude of the satellite but if there was a higher difference then there would be significant changes.

