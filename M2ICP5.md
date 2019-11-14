# M2ICP5

**Name:** Rupesh Sai Ram Doddala

**Class I'D:** 7

**Input & Output:**

Q1: Import Data set:

Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/importcode.PNG)

Q2: Concatenate chunks into list & convert to DataFrame

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/concatcode.PNG)

Output: 

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/concatchunks.PNG)

Remove duplicates

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/doccount_code.PNG)

Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/dockcount.PNG)

Name Columns

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/namecol_code.PNG)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/namecol_code2.PNG)

Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/namecol.PNG)

Show some vertices

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/show_ver%20and%20edges_code.PNG)

Vertices Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/showvertices.PNG)

Edges output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/show_edges.PNG)


Vertex in-Degree

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/indegree_code.PNG)

Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/indegree.PNG)

Vertex out-Degree

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/outdegree_code.PNG)

Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/outdegree.PNG)


Apply the motif findings:


The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.


![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/motif_code.PNG)

OUtput:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/motiffinding.PNG)


**Bonus:**


Vertex Degree:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/vertexdegree_code.PNG)

Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/vertexdegree.PNG)


What are the most common destinations in the dataset from location to location


This is being done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.



![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/commondest_code.PNG)


Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/commondest.PNG)


What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.


This is being implemented using the join operation.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/hi_in_low_out_code.PNG)


Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/hi_in_low_out.PNG)


Save graphs generated to a file


The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/filesave_code.PNG)


Output:

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/M2ICP5/Documentation/filesaveoutput.PNG)



**Github Link:**   https://github.com/RupeshDoddala/BDP_module1/tree/master/M2ICP5