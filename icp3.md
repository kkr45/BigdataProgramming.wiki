Advanced Map Reduce algorithms:
## Advanced MapReduce Algorithm-MatrixMultiplication.

* After completion of basic word count algorithms we have moved on to advanced algorithms.
* One such algorithm was to multiply matrices of any dimension.
* Algorithm has been applied to emit (i,k) from mapper as keys and values contains matrix name index j and value of given matrix at specific index based on i,j and k.
 
*  Java programs by the names Map.java, Reduce.java and MatrixMultiplication1.java

* Map.java
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_Map.PNG)

Reduce.java
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_Reduce.PNG)

MatrixMultiplication1.java
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_Code.PNG)

* Create input file of form name,i,j,aij--->where aij corresponds to value at i,j.
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_HDFSOutput.PNG)

*  Hue can be used foe visulaization of data

Input file:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_input.PNG)

Output file:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_output.PNG)
