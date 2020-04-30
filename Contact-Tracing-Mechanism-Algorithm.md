Once location data has been captured and saved.Like as shown in **text_database** this could be analyzed to find contact tracing.
You just have to declare the covid19 patients name(As your contact list consist of names this could be just simple phone/mob numbers it will work on that too).

The algorithm will ask the following parameters

**Patients ID**

The name of person or phone-number of the person that you declaring it as infected with covid19

**Enter Time Difference for Backward Check**

The period of time in a patients travel history you want to consider at a given moment with other people,if you don't understand what it is just declare it with a 1
Here the unit is minutes,The Maximum you can enter is 59 min.
Here it is 1 min

**Enter Distance Range For BACKWARD Check**

The radius of circle of the distance within which people have come in/interacted with him/her.if you don't understand what it is just declare it with a 1
Here uni is meters i.e 1 meter 

**Enter Time Difference for Forward Check**

same as previous but this time algorithm checking forward.if you don't understand what it is just declare it with a 1

**Enter Distance Range For Forward Check**

same as previous but this time algorithm checking forward.if you don't understand what it is just declare it with a 1

This algorithm will give you the results of 1st iteration check that is if you consider the covid19 spread as a chain so 1st iteration means the list of 1st IDs/Persons who have come in contact with the patient i.e 1st interaction.
if you enter the one of the IDs of from the list generated you get the later part of the chain(2nd iteration check)