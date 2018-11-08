# Scripts dictionary
## Cleaning_dataset.R 
This script uploads the files in their original file organization (folders) and creates a data frame object in R for every subject in each folder. The path could be selected changing the parameter **PATH** at the beginning. This script uses the python script `pre_post.py` to do some cleaning. It is important to have both scripts in the same folder.

## pre_post.py
A simple script used in combination with `Cleaning_dataset.R`. It takes two values (Pre Objective Lickert & Post Objective Lickert). This could be incorporated into the `Cleaning_dataset.R ` script in the future, but it was easier for me doing in python.

## Semanting_primming.Rmd
A markdown file with some chunks to facilitate the interpretation of the code. This script is the skeleton of `Cleaning_dataset.R`. It should be highlighted that it only works for one subject.

## Objective_visibility_test
It calculates for every subject the D' prime value of the *Objective Visibility Test*. It has a similar structure as `Cleaning_dataset.R`. It adds this values in as columns into the data frame of every subject. Finally, it saves a Rda object with the name Full*(ID of the subject)*.Rda

## merging_datasets
It rbind all the subjects in the different folders into a unique data frame called `dfpriming`. Lastly, it saves the data frame in a .Rda object.