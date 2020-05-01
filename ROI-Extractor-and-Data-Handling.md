There is an ROI extractor which extracts the highlighted rectangle area, this is done by executing

`picture_extract.py`

Now imagine there are more than 2 persons in the picture. So the Coordinates will get larger also assume that all the people in the camera zone don't have smartphones, Now we need to organize the unidentified coordinates data of these people from the pictures. Here we use unsupervised Machine Learning to group that data as shown

`Kmeans.ipynb`

This part is currently under development, A combination of this Data handling script and a picture ROI extractor will help to organize and collect data of unidentified people. And this data will also be utilized in the Search and predict Contact tracing Algorithm in this way we will be able to organize and predict contact tracing over a population that doesn't carry smartphones. This part of the project is currently under development and will be released in the upcoming week! All the data extracted by this means will be uploaded to the same database

`sql_database.csv`

The ROI Captured is saved currently as `img1.jpg`