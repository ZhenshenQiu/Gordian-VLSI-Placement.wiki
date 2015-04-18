#Reference
GORDIAN: VLSI Placement by Quadratic Programming and Slicing Optimization, Jurgen M. Kleinhans, Georg Sigl, Frank M. Johannes, and Kurt J. Antreich, Senior Member, IEEE IEEE TRANSACTIONS ON COMPUTER-AIDED DESIGN, VOL. IO, NO. 3, MARCH 1991

#Placement of 1600 modules
##level 1
##level 3
##final result

#How to improve
The result depends on how you partition the region for each level. I simply partition the region by the weight of the modules. There exists some excellent partition algorithms such as Min-Cut, which can give a more optimal placement result.
