# How do I launch the code ?
The code needs three different input files in ASCII format :
* The geometry files which defines the geometry of the problem (default name: "geometry.dat")
* The data files which defines the shot/station layout and the time arrivals (default name: "data.dat")
* The control file which defines the inversion type and level required (default name: "precision.dat")
Once these three files defined, you may run the code simply calling 

**hostname%> invfe**

if you are using the default names or using the following syntax:

**hostname%> invdfe geom=where.iam data=whatis.that prec=howdoyou.do**

The order between geom, data, and prec in the command line has no effect. Please use file names with less than 50 characters.

# The input files

the control file and the geometry file are a succession of association between a keyword and its value. The compilation of the files
obeys to the following rules
* Each keyword is unique
* Only one keyword per line
* a keyword may be associated to different parameters, separated by a comma.
* A line starting by '#' is a comment line
* The order of the keyword is free.
* Warning: some keywords are incompatible and the number of parameters may vary

## The control file "precision.dat"
### mode
### search
### stop
### apriori
### cstr
### prob
### freeze
### verbose

## The geometry file "geometry.dat"
### dnum
### nxc
### nzc
### nxt
### nzt
### topo


