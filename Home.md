Welcome to the UKbiobank wiki!

The GAUSS simulation
(1)Descending order all the Z score of the SNPs in the Gene-set (the P value was from association analysis and then inverse normally transform the P value to the Z score)
 z1, z2, …, zm  (So z1 is the biggest)
 
(2)Then the compute S using the following formula, starting with k =1, for all k = 1,2,3……m
Embedded Image
 
(3)Finally they choose the biggest Sk to represent this gene-set.
maxk∈{1,..,m} Sk


Summary: Pick up the subset to represent to set by sum/sqrt(i)