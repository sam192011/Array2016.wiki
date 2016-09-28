Welcome to the Array2016 wiki!

This post basically concentrates on different areas and methods of implementing and modifying a two dimensional matrix using JAVA. The code does not follow a block to block pattern and is written in free flowing or rather in a straight forward pattern without using any extra functions (This increases Space complexity but since it's a code below a "few" thousand lines, it is rather negligible). 
The following is a way of printing a 2D array:

System.out.println("Original Matrix :");

for(i=0; i<M;i++)

{

for(j=0;j<M;j++)

{

a[i][j]=Integer.parseInt(br.readLine());

System.out.print(a[i][j]);
}


System.out.println();
}



***


As you can see, a[][] is an array variable that stores integers inside a matrix with a maximum range of M.