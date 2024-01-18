GRTK: Data Visualization Software

GRTK as known as .GR File TK GUI, originally designed to open .GR files and perform calculations. The program is entirely written in Python and was proposed and developed by The Ding Lab Tweezer Group at UC Irvine.

Items 1-5 in the directory are the basics of using the software, while the remaining features can assist users in editing, creating, and exporting.

# Directory

1. Introduction to Standard GR Data Format
2. Opening and Saving
3. Operations on the Chart
4. Layers and Structure Tree
5. Line Preferences and Global Preferences
6. Changing Settings
7. Lasso Selection Tool
8. Fast Legend
9. Calculations
10. Injection and Custom Functions

# Introduction to Standard GR Data Format

The GR data format consists of three main elements: `X values`, `Y values`, and `line declarations`. In the file, each curve **can only contain one set** of `X` and `Y` values (representing a point), and points **must be separated by a newline** `/n`. 

Within a curve, values should be separated by a single space `" "`, with the first number being the `X value` and the second number the `Y value`. The order of the curves can be random, but **each curve must contain these two values**. <u>None of the lines in the file can be empty</u>, so it's important to remove any empty final lines when exporting data from other platforms. 

Since a single file can contain multiple curves, the last line of the file must be a `line declaration`. The notation for line declarations is `[GRTK]`, and it includes the span of each curve and information.

The information includes curves' `names` and `types`. In the current version, the difference between types is only in how the user calls it; **there is no difference in processing**. However, by setting `type` to specific names, the setting of curve preferences can be simplified (as described in <u>Chapter 5</u> of the directory). Each curve's information must include both a `name` and `type`.

```
0.1 1
0.5 2
1.0 3
5.0 10
[GRTK],4,data/01
```

A complete GR file must have a number of curves equal to `line span * number of curves + 1 (information line)`. The example above records a line named `01` of the `data` type with a span of `4`. **It's important to note that all curves within a single file must have the same span**, or in other words, they must have the same shape.

```
0.23 4.5
0.68 3
0.34 9
0.21 8
[GRTK],2,data/01,data/02
```

The example above records **two curves**, both with the same span of `2` and belonging to the `data` type. The line named `01` has <u>two coordinate</u>: `(0.23, 4.5)` and `(0.68, 3)`. The line named `02` <u>also has two coordinate</u>: `(0.34, 9)` and `(0.21, 8)`.

```
0.66 1
0.89 2
0.55 101
0.99 102
[GRTK],2,background/01,data/02
```

Although the same file does not support curves with different spans, different curves **can be defined with different types**. The example above records a curve with type as `background`, named `01`, with a span of `2`, and a curve with type as `data`, named `02`, also with a span of `2`. More about types will be introduced in the sections of structure tree and plugin injection.

# Opening and Saving

If you are not using a distribution version, then `main.py` is the launcher. GRTK runs in a **Python environment**, and all versions above <u>Python 3.8</u> have been tested and are compatible. For optimal performance, <u>it is recommended to use the latest Python 3.12</u>.

`main.py` can be opened on both `Mac (M1/M2/Intel)` and `Windows`, but if you are using a distribution version, **please be aware of the system requirements**.

Before using the `.py` launcher, ensure that <u>all</u> the following libraries are installed:

1. [tkinter](https://docs.python.org/3/library/tkinter.html)
2. [matplotlib](https://matplotlib.org/stable/)
3. [numpy](https://numpy.org/install/)
4. [sqlite3](https://docs.python.org/3/library/sqlite3.html)

Once the software is successfully running, the top `toolbar` contains all functionalities. Use `File > Load GR File` to open a **.GR file**, `File > Load DB File` to open a **packaged storage database**, and `File > Load GZ File` to open a **compressed file**. 

If the format is correct, <u>types will be rendered according to their presets</u>, and types that are not in the pre-set **will be rendered in randomly selected colors**. Users can track the rendering progress through the `progress bar` at the bottom right corner.

# Operations on the Chart

Below the coordination, there is a `built-in navigation bar` with buttons arranged from left to right as follows: `Home`, `Back`, `Forward`, `Free Movement`, `Zoom`, `Setting`, and `Screenshot`.

- The `Home` button returns the chart to its **initial rendering state**, where all coordinates are simultaneously present, and it also resets any zoom and displacement.
- The `Back` and `Forward` buttons are used to **return to the previous or next** chart state, respectively, restoring <u>the last changes</u> in zoom and displacement.
- `Free Movement` and `Zoom` are two **modes**, <u>only one of which can be chosen at a time</u>. In `Free Movement` mode, **holding and dragging** the mouse on the chart allows for movement. The `Zoom` mode provides <u>a selection box</u>; holding the left mouse button and dragging **selects a new rendering area**.
- The Screenshot button saves the current view of the chart as a `.png` image.

Chart operations also support the use of **shortcut keys**. The left `⭠` and right `⭢` arrows are used for <u>horizontal movement</u>, while the up `⭡` and down `⭣` arrows are used for <u>vertical stretching</u>.

It's important to note that the advanced features at the menu bar level **usually require switching** the chart mode to `Free Movement` to be effectively accessed, as the `Zoom` mode has a <u>higher priority over any other operations</u> on the chart.

# Layers and Structure Tree

In chart rendering, layers follow a **sequential priority**. When multiple curves are present in a file, the last line declared has the <u>highest</u> `Z-axis` value. When multiple files are rendered simultaneously, the last rendered file has the <u>highest</u> `Z-axis` value. To change the `Z-axis` value, modify **any preference setting of the target line**.

The structure tree helps users organize curves. The flow is fixed, ranging from the <u>outermost</u> `type` layer to the <u>innermost</u> curve `name`, with the `file` layer in between. When a user selects a line in the tree, the line **preferences settings automatically open** below.

If a user creates a new curve that does not belong to any file, it will belong to <u>a separate category</u>. The automatic preference settings for new curves can also be accessed through the tree.

Users can control the complete <u>expansion or fold</u> of the structure tree through the top menu bar: `Tools > Expand Tree` or `Tools > Fold Tree`.
