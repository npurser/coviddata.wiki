# Background
There was a an article published in the John Hopkins University Newsletter by Genevieve Brand about COVID-19 deaths. The PDF of the article can be found [here](https://drive.google.com/file/d/1Md5h1_farrLKoBDZzJ56YGbDFVXZRqXT/view) 

[This link](https://leadstories.com/hoax-alert/2020/11/fact-check-covid19-deaths-not-overblown-johns-hopkins-student-paper-not-censored.html) also has references to various other pieces of information including the editor letter from when they took the article offline 

The fact checking article didn't really look at the author's data itself to see if it supported the claims. The author also has a [Youtube video](https://youtu.be/3TKJN61aflI) where she goes over much of the same data as the article and includes links to the CDC data she used for her analysis. I have pulled down the same data and want to talk through her article to see what is true and what is deceiving.

# Personal Background
I have no personal background in medicine or epidemiology or anything of the sort. I'm a programmer who has always been interested in data. I have been interested in the All Cause mortality numbers (the Total Number of Deaths) throughout COVID19 because it seems like the measure least likely to be affected by inaccuracies in how causes of death are attributed and I believe will ultimately be how the severity of the disease will be judged years down the road.

#Analysis

## Deaths by Age Group
The first section of the article has a graph that shows the proportion of deaths for various ages groups. It is based on the data from the 2nd table on [this CDC page](https://www.cdc.gov/nchs/nvss/vsrr/covid_weekly/index.htm). They only provided data for this year and I wasn't able to find similar data for previous years to compare against.

The article says

_Surprisingly, the deaths of older people stayed the same before and after COVID-19. Since COVID-19 mainly affects the_
_elderly, experts expected an increase in the percentage of deaths in older age groups. However, this increase is not seen_
_from the CDC data. In fact, the percentages of deaths among all age groups remain relatively the same._

_"The reason we have a higher number of reported COVID-19 deaths among older individuals than younger individuals is_
_simply because every day in the U.S. older individuals die in higher numbers than younger individuals," Briand said._

Both of these seem accurate from the data to me. The majority of deaths in the US are for those 65 and older and it doesn't appear that the proportion has changed much throughout 2020. 

The article goes on to say
_Briand also noted that 50,000 to 70,000 deaths are seen both before and after COVID-19, indicating that this number of
deaths was normal long before COVID-19 emerged. Therefore, according to Briand, not only has COVID-19 had no effect on
the percentage of deaths of older people, but it has also not increased the total number of deaths.
These data analyses suggest that in contrast to most people's assumptions, the number of deaths by COVID-19 is not
alarming. In fact, it has relatively no effect on deaths in the United States._

The conclusions here aren't supported by the data. The numbers of deaths by different age groups doesn't have anything to do with the total number of deaths. She says it has not increased the total number of deaths, but you can't tell that from this data. In fact, her 2nd dataset that we will review later specifically shows that is not accurate at all. Based on the data they are referencing, the statement "In fact, it has relatively no effect on deaths in the United States" seems very deceiving. It should have been something like "It has relatively no effect on the proportion of deaths by different age groups in the United States".

One other interesting thing I found is that the CDC actually [publishes a dashboard](https://public.tableau.com/views/COVID_excess_mort_withcauses_11252020/WeeklyNumberByAge?:embed=y&:jsdebug=y&:toolbar=n&:tabs=n&:display_count=n&:origin=viz_share_link) comparing the number of deaths by age to the same data from 2015-2019. It shows notable increases in death for every age group other than the under 25 age group.


## Causes of Death
The next topic is the causes of death, the source data for this is 
[https://data.cdc.gov/NCHS/Weekly-Counts-of-Deaths-by-State-and-Select-Causes/3yf8-kanr](https://data.cdc.gov/NCHS/Weekly-Counts-of-Deaths-by-State-and-Select-Causes/3yf8-kanr)
[https://data.cdc.gov/NCHS/Weekly-Counts-of-Deaths-by-State-and-Select-Causes/muzy-jte6](https://data.cdc.gov/NCHS/Weekly-Counts-of-Deaths-by-State-and-Select-Causes/muzy-jte6)

The article goes on to say 

_Analysis of deaths per cause in 2018 revealed that the pattern of seasonal increase in the total number of deaths is a result_
_of the rise in deaths by all causes, with the top three being heart disease, respiratory diseases, influenza and pneumonia._
_"This is true every year. Every year in the U.S. when we observe the seasonal ups and downs, we have an increase of deaths_
_due to all causes," Briand pointed out._
_When Briand looked at the 2020 data during that seasonal period, COVID-19-related deaths exceeded deaths from heart_
_diseases. This was highly unusual since heart disease has always prevailed as the leading cause of deaths. However, when_
_taking a closer look at the death numbers, she noted something strange. As Briand compared the number of deaths per_
_cause during that period in 2020 to 2018, she noticed that instead of the expected drastic increase across all causes, there_
_was a significant decrease in deaths due to heart disease. Even more surprising, as seen in the graph below, this sudden_
_decline in deaths is observed for all other causes._

I tried to reproduce her first graph, but wasn't able to. From her X-axis labels I think she combined 3 weeks of data into one. I believe what she is showing though is that the number of deaths from other causes decreased through April and May compared. I can reproduce this, deaths from various causes did decrease from their peaks in March and early April. She says that she saw a sudden decline in deaths observed for all non-COVID causes, what she neglects to mention is that many of those causes had a dramatic increase in March and even in April/May many of them were well above the number of expected deaths from the previous 5 years.

It is much easier to compare different years if you display them overlayed on the chart instead of having one big long line chart that you have to scan back and forth. Here are line charts for each of the top 7 causes of death, along with COVID, for January to early October 2020. The blue lines are the deaths in 2020. The grey lines are the number of weekly deaths from previous years. 

Some things to note
* Deaths for most of these causes has a large spike in March and then a decline through April/May. Even then, for many of them the levels in April/May are still well above any of the previous 5 years.
* The exceptions are cancer (appears unaffected by COVID) and Chronic Lower Respiratory (lower than usual, a good chance some of these are being diagnosed as COVID).

The author then goes on to show differences in deaths from various causes for 3 weeks in April. I spot checked several of these and believe they are accurate. It also matches what I showed in the trend lines above where many causes of death are decreasing from their March peak. 
