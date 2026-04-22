# Costa Rican Pronoun Formality Classification

This study makes an attempt to train two BERT
models: mBert and BETO, as well as TF-IDF
to categorize interpretations and situational use
of Spanish sentences according to formality
levels. The dialect in question is Costa Rican
Spanish due to its use of usted in any formality
level, as well as having the 2nd person pronoun
vos which is not present in all Spanish dialects.

The annotations files needed to replicate the study are all available in this repo. If you wish to conduct any analysis using pronoun labels, the pronoun csv is also available. This will line up with the sentences in the annotation csvs.

The code for fine-tuning is all in the jupyter notebook and it separated into sections. There are 7 sections in the notebook.
1. imports
2. dataframe creations
3. setting up datasets
4. analysis
5. TF-IDF
6. mbert
7. beto

First one is all the imports, including the csvs. The path must be changed to the appropriate for the data import to work. 
The following two sections are for setting up the data into the appropriate format for the models. You can simply run these without any changes.
Analysis is an optional section if you want to look at the inter-annotator agreement and reliability scores. It's not necessary for running the models.
The last three sections are for each of the models looked at in the study. That code as well is ready to be run, but some adjustments can be done in things like the amount of epochs.
