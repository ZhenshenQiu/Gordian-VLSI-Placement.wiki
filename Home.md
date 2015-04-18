#Reference
GORDIAN: VLSI Placement by Quadratic Programming and Slicing Optimization, Jurgen M. Kleinhans, Georg Sigl, Frank M. Johannes, and Kurt J. Antreich, Senior Member, IEEE IEEE TRANSACTIONS ON COMPUTER-AIDED DESIGN, VOL. IO, NO. 3, MARCH 1991

#Placement of 1600 modules
##Goal
Input the Netlist of 1600 modules with different size and IO port.
Output the placement of all modules in one square region.
##level 1
![](https://github.com/ZhenshenQiu/Gordian-VLSI-Placement/blob/master/Figs/f1.png)
##level 3
![](https://github.com/ZhenshenQiu/Gordian-VLSI-Placement/blob/master/Figs/f2.png)
##final result
![](https://github.com/ZhenshenQiu/Gordian-VLSI-Placement/blob/master/Figs/f3.png)

## Evaluation
Wire length and CPU time usage for each level.
According to the result, the wire length tends to constant and the CPU time usage is around 16 minutes for each level's calculation.
Testing machine:
Dell Xps, CPU: 2GZ.
![](https://github.com/ZhenshenQiu/Gordian-VLSI-Placement/blob/master/Figs/f4.png)

#How to improve
Using the slicing tree is a smart way to do the floor planning, which is flexible and portable, and can always get a final unique gordian result in each case. The only problem remain is how to partition each sub-region efficiently. In this case, I partition each region at the average position of all included modules, but it seems that the result is still not so even. There exists some excellent partition algorithms such as Min-Cut, which can give a more optimal placement result.