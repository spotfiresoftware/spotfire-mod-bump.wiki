This Mod for TIBCO Spotfire® is a special type of line chart designed for exploring changes in ranking over time. It is useful to compare the position / performance / ranking of multiple observations rather than the actual values itself.

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-bump/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-bump/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-bump) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

The bump chart can be used to visualize any dataset that contains items ranked at different time points. In order to make it work properly a data table with at least three columns is required:

* One column should identify the items, for example, names of teams, countries, people or objects.
* One column should contain a time point, for example years, or weeks.
* One columns should contain the rank of the team, country, person or object at different times.

# Setup

Let's say we have data about the popularity of different fruits:

|Year|Rank|Fruit|Vote|
|----|----|-----|----|
|2018|1|----|----|
|2018|2|----|----|
|2018|3|----|----|
|2018|4|----|----|
|2018|5|----|----|
|2018|6|----|----|
|2018|7|----|----|
|2018|8|----|----|
|2018|9|----|----|
|2018|10|----|----|