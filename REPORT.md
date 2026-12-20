 **Team:** Winston Mei, Wen Xuan Wang

# Project Report: Food Safety & FDA Recall Analysis

## Question and Data

The question this project attempts to answer is which firms have poor food safety by analyzing and comparing total food recall incidents and their severity. The data is sourced from a dataset on Kaggle that uses the openFDA's enforcement API.

In order to prepare the data to answer the question, we first had to drop columns that were unimportant for answering our question. Since the dataset included small amounts of information on countries outside the US, we also had to filter and drop those rows. We also had to clean inconsistently spelled and capitalized firm names such that they followed a relatively uniform style. Firm names were aggregated in a parent-child relationship so recalls of subfirms are attributed to the relevant owning firm. This was done since many subfirms have relatively low counts.

Important details we had to address were the fact that the dataset had columns `class_rank` and `is_class_i`, `is_class_ii`. Class rank 3 intuitively would correspond to class I severity, but the dataset has it in reverse. We had to address this issue when visualizing our data, as having the assignments wrong would mislead the audience by unintentionally swapping the highest severity incidents with the lowest ones.

Top 15 firms were selected for the Altair visualization as a static chart doesn’t properly support a larger amount and we found that 15 was an appropriate number to include. A starting year of 2012 was selected for the D3 visualization as there was no significant data prior to that year to justify including it in the visualization.

## The Insight

Firms with worse food safety are a mix of one-off spikes in incidents (Garden-Fresh Foods, spike in 2013), continuous incidents over the years (Whole Foods Markets), or a combination of both (Newly Weds Foods). Firms with the worst food safety also tend to have a very large majority of class two and class one severity incidents with a 99% proportion of severity two if they don’t have class one incidents, and all top firms except one have over 50% of the proportion belonging to class one incidents.

![Altair Heatmap of Food Recalls](images/altair_heatmap.png)

![Altair Stacked Bar Chart of Recall Severity](images/altair_stacked_bar.png)

## Static vs. Animated

The insight is easier to see because you can track the growth of the bars as time passes alongside the proportions. Additionally, you can notice spikes in incidents. In contrast with Altair, while you can see the times of recalls and spikes in chart one, you can’t tell the proportions unless you use the second chart. Thus, the animation is easier to see as it provides a way to combine the information from both charts and also provides extra utility in being able to see growths and spikes live versus just looking at two charts.

However, there are still advantages to the static visualization, as it is easier to look directly at when an incident happens on the heatmap since the bar chart race can be somewhat jumpy. You could pause it, but it is still more difficult to see compared to the static chart.

![D3 Bar Chart Race](images/d3_bar_chart_race.png)

## Design Decisions

### Altair (Static Visualizations)

For Altair, we chose to include two visualizations: one to show occurrences of recalls over the years and one to show the proportion of class severities of total recall incidents.

The purpose of our first visualization is to capture which firms tend to have more frequent incidents and which firms have spikes, as they illustrate different stories (a firm merely having one major incident causing their total to be higher vs. a firm constantly having poor food safety practices).

The second visualization aimed to capture the severity of said recalls, as having fewer recall incidents, for example, does not necessarily imply better food safety.

We encoded the data for the heatmap with the x-axis as months, y-axis as firm names (in descending order by total incidents), and color based on the number of recalls with a gradient from yellow to red.

For the stacked bar chart, the x-axis is firm names, the y-axis is total recalls, and colors are based on severity with yellow, orange, and red.

For both, size was chosen to fit everything in the chart for easy viewing. Cosmetic choice: the original chart had extra white lines in the bars that were recolored to hide them. We chose a yellow-to-red color scheme for the proportions to emphasize that what is being tracked is severity and to act as a visual signal to describe the kind of data we are analyzing.

### D3 (Animated Visualization)

For D3, we chose firm name as the key so we can track them as the bars are moving. We chose the animation’s speed by taking milliseconds per year divided by 10 and the easing as linear since it is the best to show the timespan. We added interactions for scrolling to specific years, a spotlight to allow viewers to follow a specific firm, and a duration slider to let viewers adjust the speed.

## Limitations

### Data Limitations

Larger firms are likelier to have more recalls due to their scale of operation compared to smaller firms. Sometimes a larger recall amount does not necessarily indicate poorer food safety in these cases. Viewers should also keep in mind that this project does not answer the question of impact. We do not analyze the amount of product recalled per incident, and so it is possible that a firm with a lesser number of recalls had a larger impact on people than one with a larger number of recalls depending on how much product was contaminated.

It is important to remember that subfirms are aggregated under their owner firms. It is possible that in some cases, numbers are misattributed to an owner firm when they are not responsible for the management of the subfirm. Since this is on a case-by-case basis, it is difficult to ascertain. Generally speaking, however, the aggregation of the subfirms serves to keep the counts relevant since the subfirms tend to have lower incident counts, so the overall counts should remain very accurate. Additionally, based on the data, many if not all of the top firms we are concerned with have very few or no subfirms affecting their total count.

### Altair Visualization Limitations

Colors for lower numbers of recalls may be difficult to tell apart from each other—for example, a yellow tick on the chart may indicate 1 incident or up to about 40 incidents. Therefore, not every yellow tick should be viewed the same way, though a tooltip is provided for the count. While we have two charts in order to capture as much relevant information as possible, it is not possible to compare both charts to each other directly as the heatmap tracks time and the stacked bar chart does not.

### D3 Visualization Limitations

In order to make a smoother animation, transitions between data points use "fake" interpolated frames for dates not represented in the actual dataset. It may be difficult to track fast-moving bars, and transitions are relatively quick even though the entire animation may be slow. This is in part due to the nature of the data having large spikes and not much continuous movement. With more time, we’d improve the overall look, transitions, and timing of the animation to make it look a lot better.

## References

* **Dataset:** [FDA Food Recalls (Kaggle)](https://www.kaggle.com/datasets/edudev-commons-org/fda-food-recalls/data?select=food_recalls.csv)
* **Prior work we built on:** [Observable Lecture 21](https://observablehq.com/@data-viz70/lecture-21)
* **Lecture Slides:** [Data Visualization FA26 Lectures](https://sacredfuel.github.io/data-visualization-fa26/lectures/)
* **Altair Documentation:** [Altair User Guide – Data](https://altair-viz.github.io/user_guide/data.html#user-guide-data)
* **D3 Documentation:** [What is D3?](https://d3js.org/what-is-d3)