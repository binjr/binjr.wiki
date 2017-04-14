# Table of content
[Reference](https://github.com/fthevenet/binjr/wiki/Reference)
* [Adding a source](https://github.com/fthevenet/binjr/wiki/Reference#adding-a-source)
* [Adding a Worksheet](https://github.com/fthevenet/binjr/wiki/Reference#adding-a-worksheet)
* [Adding series to a worksheet](https://github.com/fthevenet/binjr/wiki/Reference#adding-series-to-a-worksheet)
 * [Adding series a new worksheet](https://github.com/fthevenet/binjr/wiki/Reference#adding-series-a-new-worksheet)
 * [Adding series to the current worksheet](https://github.com/fthevenet/binjr/wiki/Reference#adding-series-to-the-current-worksheet)
* [Working with time-series](https://github.com/fthevenet/binjr/wiki/Reference#working-with-time-series)
 * [Navigating the chart](https://github.com/fthevenet/binjr/wiki/Reference)
	* [Scaling the Y axis](https://github.com/fthevenet/binjr/wiki/Reference)
	* [Zooming the chart](https://github.com/fthevenet/binjr/wiki/Reference)
	* [History](https://github.com/fthevenet/binjr/wiki/Reference)
 * [Time-series order and appearance](https://github.com/fthevenet/binjr/wiki/Reference)
	* [Selecting active series](https://github.com/fthevenet/binjr/wiki/Reference#selection-active-series)
	* [Changing series order](https://github.com/fthevenet/binjr/wiki/Reference#changing-series-order)
	* [Changing series color](https://github.com/fthevenet/binjr/wiki/Reference#changing-series-color)
 * [Taking snapshots](https://github.com/fthevenet/binjr/wiki/Reference#taking-snapshots)
* [Managing workspaces](https://github.com/fthevenet/binjr/wiki/Reference#managing-worksapces)
     
# Expanding the menu bar

Expand the menu bar by clicking the “menu” icon to reveal label for menu
items.

Click the icon again to hide the label and collapse the menu bar.

![](http://www.binjr.eu/assets/images/expand-menu.png)

# Adding a source

A “source” is link to the data provider for the time-series you’ll be
manipulating with binjr.

To add a new source to a workspace, use the menu bar to navigate to
Sources&gt; New Source and select the type of source to add:

![](http://www.binjr.eu/assets/images/new-source.png)

Alternatively, if there are no sources in the current workspace yet, you
can click on the icon on the left pane:

![](http://www.binjr.eu/assets/images/new-source-2.png)

If one or more sources have already been added, you can add another one
by clicking on the “+” icon next to the last tab:

![](http://www.binjr.eu/assets/images/new-source-3.png)

## Adding a JRDS source

If you selected to add a JRDS instance as a source, the following dialog
will show:

![](http://www.binjr.eu/assets/images/new-source-4.png)

Fill in the desired URL, time zone and type of view filter to open the
source.

# Adding a worksheet

A “worksheet” is where you’ll be adding from various sources the
time-series you want to visualize.

It mainly contains a chart view where the time-series data will be
plotted and a table view listing the various series that were added to
the worksheet:

![](http://www.binjr.eu/assets/images/worksheet.png)

To add a worksheet to the current workspace, use the menu bar to
navigate to Worksheet and select New Worksheet (or press Ctrl+W):

![](http://www.binjr.eu/assets/images/new-worksheet.png)

Similarly to sources, clicking on the backgound chart icon on an empty
pane or on the “+” tab, will also invoke the new worksheet dialog.

![](http://www.binjr.eu/assets/images/new-worksheet-2.png)

When creating a new worksheet, you’ll be prompted to specify:
-   A name for the woksheet.
-   The type of chart it will host, to choose from:
    -   An area chart
    -   A stacked area chart
-   The label of the unit that the Y axis will represent
-   The unit prefix to use for Y axis value, to choose from:
    -   Metric: values on the Y axis will be divided by factors of 1000
        and use mertric prefix, such as Kilo, Mega, Giga, etc…
    -   Binary: values on the Y axis will be divided by factors of 1024
        and use binary prefix, such as Kibi, Mebi, Gibi, etc…
-   The time zone for the time (e.g. X) axis
-   The initial time interval of the series

# Adding series to a worksheet

Adding series a new worksheet
-----------------------------

Adding series to the current worksheet
--------------------------------------

# Working with time-series
## Editing the worksheet’s name
Double-click on a worksheet’s tab to edit it name:

![](http://www.binjr.eu/assets/images/edit-worksheet-name.png)

## Navigating the chart
### Scaling the Y axis
### Zooming the chart
### History
## Time-series order and appearance
### Selecting active series
### Changing series order
### Changing series color
## Taking snapshots

# Managing workspaces
