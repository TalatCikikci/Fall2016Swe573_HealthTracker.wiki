Following is a list of questions directed at the customer, regarding the ambiguities in the requirements.  

**1-** Which information **must** be entered during sign up?  
```
User Name
Name (First and Last)
Date of birth
Gender
Height
Weight

(Date of birth obviously used to calculate age)
```

**2-** Which information will be used for login? (e-mail & password?)
```
username / password
```
**3-** What are the user's options if they have forgotten their password? Will they be able to recover their account?
```
yes. that is standard for just about any service. Would be terrible not to be able to recover.
```
**4-** "Nutrition" example written for the "Notes" section is a bit ambiguous. What does this nutrition belong to?
```
Nutrition refers to macronutrients and micronutrients.

Carbohydrate, Protein, and Fat, Fiber,

Micronutrients are minerals and vitamins and such.

In the first version (your present project) the nutritional information of interest is as follows:

Based on the information provided by the user about what they ate and the quantity, nutritional information must be computed.

Whenever possible nutritional value will  given in
weigh (g, mg, μg, IU, as specified), and
% of Daily recommended values for a 2000 calorie diet (See https://www.dsld.nlm.nih.gov/dsld/dailyvalue.jsp for daily recommended values of nutrients. This project does not have persons < 4 years of age in its scope.)

Information for the following will be computed:

Calories (value)
Calories from fat (1 g fat = 9 calories)
Total Fat (g)
Saturated fat (g)
Trans fat (g) [ no recommended levels, so no % will be given for this item ]
Cholesterol (mg)
Sodium (mg)
Total Carbohydrate (g)
Fiber (g)
Sugars (g)
Protein (g)
Vitamins and Minerals, The nutritional information should be provided as
quantity ( indicate units, which may be mg, microgram, IU)
% of Daily recommended values ( the Daily Value recommendation from NIH (link provided earlier).
```

**5-** Should there be a certain structure for "Notes" in the profile information? Should it be a single text box with plain text? If it is structured, then "etc..." is a bit ambiguous. What are the exact fields required?
```
This is a free form text area. The user can put whatever they want. It is a bit like a notebook.
```
**6-** Will the information in the "Notes" in the profile information be used by the system in any way?
```
No.
```
**7-** What will be the date format throughout the system?
```
The date refers to a normal day of a user, depending on where they live. Midnight to midnight -- a 24 hour calendar. Even though normal life may not always adhere to 24 hours, it is to big picture trend that is more meaningful to track.
```
**8-** Which unit system should be used throughout the system? (metric or imperial?)
```
metric
```
**9-** What are the user's options if an incorrect consumption or exercise is submitted to the system? Will the user be able to edit the consumption history?
```
User an edit.
```
**10-** Will the users be able to delete/inactivate their account?
```
Yes.
```
**11-** Will the users be able to enter consumption or exercise info in batches (especially for cases where the user wishes to enter ingredients of a meal) or will they only be entered one by one?
```
If you mean by a batch, several things at once, such as a whole day's or week's meal from an spreadsheet or something, no.

What we discussed in our earlier meeting was that it must be possible to be able to create a combination of ingredients into a user specific item. For example, suppose I eat domatesli roka salad with a lemon and olive oil as a frequent consumption, I will want to be able to lump them into a meal. As we are creatures of habit we often repeat meals. When the user is new, we know nothing about them. As they use the system, we get to know them and can support them.

Not sure what you mean by batch. Hope this has been helpful. If not, please clarify.
 ```
**12-** Will the users be able to create recipes for meals so they do not have to enter the same ingredient information one by one each time they have consumed the same dish that contains a lot of ingredients?
 ```
I think this is covered in my answer to 11.
 ```

**13-** What is the time period to be considered "a day"? Should the users be able to customize this according to their lifestyle or should it be permanently set to a default value of 00:00 - 24:00?
 ```
I am okay with either. I initially thought of 00:00 - 24:00. An alternative user specific time would be nice I presume.
 ```
**14-** What should be the resolution of time entered for exercises? Should it be minutes, hours or seconds?
 ```
Minutes. Actually more like 1 hour and 10 minutes.

Will not be needing seconds.
 ```
**15-** What is meant by "quantity" of a food? Not everything is quantifiable in terms of number of items; should the system use grams, kilograms, or milligrams instead?
 ```
I mean all options of quantification. So, yes, as you indicate. Nutritional values provide these options in databases, such as the USDA DB.
 ```
**16-** Will the users be able save a set of exercises to be used again later on, considering they may be following a strict workout routine?
```
Sure.
```
**17-** If exercises can be saved, will they be available to other users? I would not recommend this since workout routines may vary a lot from one person to the other.
 ```
No
```
**18-** If recipes can be saved, will they be available to other users? I would not recommend this since recipes may vary a lot from one person to the other.
 ```
They can be.
```
**19-** "It will show information about the food in terms of its weight and percentage of recommended intake". In this sentence what is meant by "showing percentage of recommended intake"? Should the system say something like "You have over-consumed x by %25"? Could you give an exemplary use case that explains this functionality and what is meant by this sentence?
 ```
I want the user to be able to know which items they are under, which they are over.

So it should be easy to see what I am doing as: Under, OK, Over quickly. We don't have to give percent, since the degree over over-ness and its significance is a much more complicated issues.

As such it is a good idea to give information to the user so a comparison to the "normal" person and their needs can be assessed. A link to resources with some links will be fine.
```
**20-** "User experience must be motivating". Should the system contain aspects of gamification? Do you have any functionality regarding this motivating experience, or are the developers free to use their imagination?
 ```
Use your imagination and we will discuss it. In general some ability to track and give feedback is good, without being harsh :)
```
**21-** Should we show users BMI, or should we calculate and understand users situation with using users BMI.
 ```
User should be able to see their BMI.
```
**22-** Could we create a point scoring system inside the application to improve regular data entries of the users? Pointing system would enhance users motivation for using the system regularly. For example, if a user doesn't use the system for a day, the system would cut off 35 points from his/her account. Moreover, if a user enters data much in a day, the system will give him/her bonus points. Furthermore, users would see their profiles with their points only.
 ```
This is a good point to discuss in a face to face meeting with some possible designs.
``` 
