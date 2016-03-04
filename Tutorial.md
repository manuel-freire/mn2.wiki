
# Tutorial

This tutorial will guide you step by step in analyzing a simple dataset from a ManyNets installation. It links to the main user manual for more in-depth explanations, but the illustrations here should be enough to get you on your way with minimal reading.

The tutorial uses a reduced version of the [[Movielens dataset]] (see the datasets page for more details and license information), containing 10000 movie ratings from 390 users during several months, and compares the distribution of ratings by self-identified students to that of self-identified educators. This is only one of a (very large) number of analysis that can be performed on the dataset.
Opening the Dataset

To open the dataset, the user must invoke the "Open File" dialog by pressing in File > Open File.

Then press the "Select" button in the "Descriptor or dataset folder" field and look for the config file inside the dataset directory. It should be a .xml file. Select it and press "Choose".

An instance named "MovieLens" should be added to the "Select Instances" field. Having it selected, press in "Accept". This should create four tabs that we will be explaining below.

## Tabs and Tables

The first tab contains information about the big graph, its entities and relationships. It has graph metrics like component, node and edge counts. It also has histograms of the different fields in the graph: the timestamp, node degree, rating and others.

The second tab contains the entity table for the users. This one has specific information about each user such as their age, gender, job and zip code. The table contains histograms with the distributions of each column in the top.

The third tab has the entity table for the movies that the users rate. It contains specific information about each movie being rated such as its name, release date, gender and its URL.

The fourth table contains the relationship table: the relationship between the user and the movie they rate. It has the ID of the entities and information about the link that connects them: the chosen rating.

## Building the Student and Educator Ego Networks

From the user-film graph tab, press the "split network" icon in the toolbar (see image below).

When the popup dialog appears in the screen, choose split by ego, check 'use a node filter to select seed nodes', give the expression `[[Source]]=='users'` and press in "Apply". This will generate all the 1.5 ego networks for all the user entities in the dataset.

Then, a new tab will appear with a list of all the ego-networks and their attributes and stats.

Press in the "filter rows using expression" icon in the toolbar to filter in all the networks created by educators and students.

Now, you need to filter the networks and leave only the ones that are created by students or educators. To do this, the first step is to add the attribute "job" to the ego networks' table. To do this, click in the "add or remove columns" icon in the toolbar.

When the dialog appears in the screen, please click in the dropdown menu of the "available columns" area and select "entity table: users".

Then, click in the "entity column:JOB" row and click in the checkbox labeled "remove". This will add the selected row to the "Current columns" section. Click in "Confirm Addition/Removals" button at the button of the dialog.

Now, a column with the name name "Entity JOB" should appear in the Ego Networks table. After having the job attribute present, you can filter to leave only the networks created by students and educators. To do this, you need to click in the "filter nodes and edges" icon in the toolbar.

When the dialog appears, first choose the "Keep Only" option from the"nodes that match..." dropdown menu at the top of the dialog.

Then, go to the "node filter" section and write down the following expression:

```
      [[users:JOB]] == 'educator' or [[users:JOB]] == 'student'
```

Alternatively, you can use the drop-down menus in this section to auto-insert python expressions. Press in OK and wait for the networks to be filtered.

A new table will appear in a tab with the name of the expression entered to filter the networks. You can rename this tab to a more recognizable name by pressing in the "R" icon in the toolbar. Now you have a table with all the ego networks created only by students and educators.

## Comparing the Ratings in Both Networks

Manynets offers a way to visually compare column overviews. In this section we will learn to compare the ratings made by students and educators using a heatmap overviews. Each user node has rated a number of movies and the ratings of each user can be aggregated as a distribution Outgoing RATINGS and it can be shown in ManyNets tables as distribution column. We are interested to see if users from particular job rate differently than users from other job. And here we will compare ratings pattern from students and educators.

First, go back to the main graph tab, select it and click in the "open nodes table" icon in the toolbar.

A new tab will be added to the workspace, containing the information of all the nodes in the big graph. Here the nodes are either films or users. Now, you need to filter the nodes and leave only the user nodes where the value of the user:JOB field is either student or educator. The first step is to add the attribute "job" to the node table table. To do this, click in the "add or remove columns" icon in the toolbar.

When the dialog appears in the screen, please click in the dropdown menu of the "available columns" area and select "entity table: users".

Then, click in the "entity column:JOB" row and click in the checkbox labeled "remove". This will add the selected row to the "Current columns" section.

Now click in the dropdown menu of the "available columns" area, select "Relationship Table users-film". Click in the "user-film Outgoing RATING" row and click in the checkbox labeled "remove". Click in "Confirm Addition/Removals" button at the button of the dialog.

Now you need to extract both students and educators in separate tables. While in the node table, click in the "filter rows using expression" icon. Write down the following expression:

```
  [[users:JOB]] == 'educator'
```

Press in apply. Repeat this last procedure but this time replace the word "educator" by "student". You will have the following expression:

```
  [[users:JOB]] == 'student'
```

Now two tabs will be added to the workspace, one containing the nodes corresponding to the educators, and the other containing the nodes corresponding to the students. Now you need to open one details window for students' ratings and other for educators' ratings.

Go to the educators tab and click in the histogram shown in the top of the column labeled "user-film Outgoing RATING". A blue border will be drawn around the histogram. This indicates this is the current selected column for the details overview. Now we want to see the enlarged version of this overview in the details sidepane.

Press in the "Details Window" in the right side. To gain a more informative row based overview, we will now see the heat map column overview. To change the type from histogram to heatmap, press in the icon for "configure this overview".

Then select "Heatmap" in the dropdown menu labeled "Type".

We want to see if there is any global pattern in the ratings, and also we want similar rating patterns to be gradually grouped together. Clustering the distribution rows will be a better option for this observation. Therefore, we select "Clusters" in the "sort by" dropdown menu.

As we are interested to compare two different overviews, we should look for global pattern. From the several distance metrics provided by the "Compare by" drop down list, we select "Euclidean", as it compares globally.

As Euclidean distance metric uses a global comparison method to compute the distance of the distributions, we need to draw the overview so that the color intensity of the heatmap is mapped globally. So finally select the option "Global" in the "Max Intensity" menu.

Now if we want to see another column overview this sidepane details overview will be replaced by the new one, so to use it for further analysis, we make the overview independent from the current workspace. We can do this by clicking the "Detach this overview" icon. Now we have a separate window with Heatmap oveview of Outgoing RATINGS from all 'educator' users clustered using Euclidean distance metric.

Now select the student filtered tab and do the same procedure. You should end with two overviews detached from the workspace, which you can compare side-by-side.

We can see that, among the students, there is a small cluster( marked with red dotted oval) that is highly critical (has frequent ratings of 1 out of 5 or 2 out of 5). No similar cluster can be seen in the distribution of ratings from educators.
