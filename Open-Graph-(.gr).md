```
File >> Load Gr File >> Select a file to load >> load/done
```

<img width="192" alt="image" src="https://github.com/UCI-Ding-Lab/grtk/assets/74623731/0f33a959-d11f-457f-af38-99c0ca4f2ab2">

GRTK support text file with a `.gr` extention. Data will be plot instantly after the user confirms to load it. The structure will appear on the right side of the window, under the GRTK Layout Tree.

<img width="1125" alt="image" src="https://github.com/UCI-Ding-Lab/grtk/assets/74623731/c4706ff0-7bfd-4a55-a3b2-6a1780b09664">

`.gr` file is a text file including specific syntax, each batch of data are seperated by a SEPERATOR which is default set to be ten dashes ("----------"), and can be changed in the setting menu. The next line of the seperator are defined as the identifier of this chunck of data. Both of the seperator and identifier are required, otherwise the program will not open it correctly. For the very first and very last chunck of data, a seoerator on the top is not needed, but identifier is still required. Please check out the following example.

```
data exp(2023/01/01).        <------ identifier
0.1                          <------ data
0.2
0.3
0.4
0.5
----------                   <------ seperator
data exp(2023/01/02).        <------ identifier
0.7                          <------ data
-0.8
0.9
10
8.8
2.0
----------
data exp(2023/01/03)
11.2
33.4
55.6
77.8
33.4
```

Negative value and scientific notation (e) is allowed. If each row have 2 data number seperated with a space, they the intepreter will think it as a complete X,Y cordinate, if the row only have 1 data number, it will be intepreted as the Y value, and X value will be assigned by index, each increment is 1.