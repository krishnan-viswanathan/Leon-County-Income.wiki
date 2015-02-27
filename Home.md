# Leon-County-Income
This page was created to test the proposition that Tallahassee is the most [economically segregated](http://www.citylab.com/work/2015/02/americas-most-economically-segregated-cities/385709/) city in America. As part of this exercise the Census 2000 (Median Household Income in 1999) census tract data and ACS 2009 -- 2013 (Median Household Income in 2013) was taken and compared to see changes between 2000 and 2013. 

# Data

The data used for this exercise is the 2000 Census and ACS 2009 -- 2013 which are available in the Data Repository along with the shapefiles for 2000 and 2013. Note that in 2000 Leon County had 48 Tracts and in 2013 there are 68 Tracts.

In order to make meaningful comparisons, the 1999 Median Household Income was converted to 2013 Constant Dollars using a CPI adjustment factor of 1.3983 **(Source:[BLS](http://data.bls.gov/cgi-bin/cpicalc.pl?cost1=100.00&year1=1999&year2=2013))**. **_Figure 1_** shows the Index (indexed to census tract with lowest income > 0) of median income by Census Tract for 1999 and 2013. As the figure shows, there has been no changes in census tract median income between 2000 and 2013.

![Figure 1. Median Income Index (2000 and 2013)](https://github.com/krishnan-viswanathan/Leon-County-Income/blob/Data/Data/index.JPG)
**Figure 1. Median Income Index (2000 and 2013)**

**_Figure 2_** shows the distribution of Median Income based on the Index of the census tract with the lowest income. As the figure shows, a significant number of Census Tracts (three out of four) have median incomes at least 2.5 times the lowest median income. 

![Figure 2. Median Income Distribution](https://github.com/krishnan-viswanathan/Leon-County-Income/blob/Data/Data/IncDist.jpeg)
**Figure 2. Median Income Index Distribution (2000 and 2013)**