## Initialization

There are many ways you can initialize Matrices in Stats.NET

### Multidimensional Arrays

```cs
var MultiDimArray = new double[,]
    {
        {1, 2, 3, 4, 5},
        {6, 7, 8, 9, 10},
        {11, 12, 13, 14, 15},
    };
var testMatrix = new Matrix(MultiDimArray);
```

### Jagged Arrays

```cs
var JaggedArray =
    {
        new double[]
            {
                1, 2, 3, 4, 5
            },
            new double[]
            {
                6, 7, 8, 9, 10
            },
            new double[]
            {
                11, 12, 13, 14, 15
            }
    };  
var testMatrix = new Matrix(JaggedArray);   
```

### List of Rows
```cs
var rowOne = new List<double>() { 1, 2, 3, 4, 5 };
var rowTwo = new List<double>() { 6, 7, 8, 9, 10 };
var rowThree = new List<double>() { 11, 12, 13, 14, 15 };

var rows = new List<List<double>>() { rowOne, rowTwo, rowThree };

var testMatrix = new Matrix(rows);
```

All these matrices have 3 rows and 5 columns and here is their visual representation

![Visual Representation of testMatrix](https://i.imgur.com/nCkdAVS.png)