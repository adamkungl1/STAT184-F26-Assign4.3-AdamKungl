# STAT184-HW-Template
 STAT184 Github Day 1 HW Template
1. Introduction
   The purpose of this repository is to see the relationship between diamond weight and price using ggplot2 in R.
2. Implementation
   I used R to visualize the relationship between diamond weight and price. I used ggplot2 in R, and created a linear regression to display the relationship between the two variables.
3. Results
   The scatterplot shows a positive relationship between diamond weight and price. As the weight of the diamond increases, the price tends to as well.
   Code for plot:
   plot(diamonds$carat, diamonds$price,
       xlab = "Carat Weight",
       ylab = "Price in USD",
       col = "blue",
       pch = 10)
abline(model, col = "red", lwd = 2)
This assignment helped me understand how important creating visualizations are to identifying trends.
4. Contact
   ask5837@psu.edu
