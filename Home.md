# Scripts dictionary
## Cleaning_dataset.R 
This script upload the files in their original file organization (folders) and create a Dataframe object in R for every subject in each folder. The path could be selected changing the parameter **PATH** at the beginning. This script uses the python script `pre_post.py` to do some cleaning. It is important to have both scripts in the same folder.

## pre_post.py
A simple script used in combination with `Cleaning_dataset.R`. It takes two values (Pre Objective Lickert & Post Objective Lickert). This could be incorporated to the `Cleaning_dataset.R ` script in the future, but it was easier for me doing in python.

## Semanting_primming.Rmd
A markdown file with some chunks to facilitate the interpretation of the code. This script is the skeleton of `Cleaning_dataset.R`. It should be highlighted that it only works for one subject.
