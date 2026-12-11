# Findings and recommendation

The saved results from the original notebook show 673 Other_Faults observations, 402 Bumps and 391 K_Scatch. Bumps and K_Scatch are the two most frequent specifically named categories.

K_Scatch has a larger total observed pixel area than Bumps (2,980,458 vs. 95,863 pixels in the original saved results). Bumps also appears more often on thicker plates in the comparison chart. This does not establish that thickness causes Bumps.

## Recommendation
- **K_Scatch:** Review defect images, severity, location and relevant process conditions.
- **Bumps:** Check equipment and handling records, and compare cases by product and thickness.

These are provisional priorities. Other_Faults is the largest category overall and needs to be broken down before the final decision.

## Limitations and next steps
Pixel area is not scrap cost or material loss. The dataset also lacks total production, so a defect rate cannot be calculated. Collect production volume, plate IDs, machine and lot information, severity and actual rework or scrap cost. Review fault counts and area weekly, then use defects per unit and quality cost once the missing data is available.

The numerical findings above come from the original saved notebook output; rerun the analysis to verify them. The statistical tests in the revised notebook are exploratory and have not been verified against the original dataset in this environment.
