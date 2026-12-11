# Using rushing vs passing success and 4th down trends to predict Bears vs Packers game

We examined whether passing or rushing success was more closely associated with winning NFL games, whether going for it on 4th down was better than punting, and how 4th down strategies changed over time. We then used historical team performance to predict the Bears vs Packers game coming on Christmas Day.

![Passing vs Rushing](figures/report-figure-one.png)

The figure above shows that passing success was more important than rushing success in overall game win percentage. This held even when considering only first half plays, since teams play differently later in the game depending on whether they are currently winning or losing. If passing success rate increased by 10 percentage points, then the predicted win percentage would increase by 27.9%, as opposed to a 3.3% increase for rushing success rate. The horizontal lines indicate the uncertainty of each estimate, with lines that cross zero showing inability to confidently distinguish the relationship from no relationship. Therefore, passing success was both more indicative of winning and also a much more confident predictor. 

![Fourth Down Trends](figures/report-figure-two.png)

NFL teams became increasingly aggressive on fourth down, nearly doubling how often they went for it from 12% in 2000 to 23.3% in 2025. Teams also became more successful at converting their fourth down attempts over the years, increasing the conversion rate from 47.8% to 55.7%. Our analysis of the 2021-2025 NFL seasons found that going for it was associated with 0.24 more expected points per play than punting. This held even after accounting for field position and yards remaining for the first down. 

![Bears vs Packers Prediction](figures/report-figure-three.png)

Finally, we applied our findings to help us predict the outcome of the Bears vs Packers game to be held on Christmas Day 2026. Using historical NFL results and each team's offensive and defensive success rates, our model estimated a 70.8% chance of a Bears win. Chicago outperformed Green Bay in all four measures of passing and rushing success on both offense and defense. Although the stats favor the Bears, this does not account for other outside factors such as player injuries or weather conditions, so we will have to wait and see!
