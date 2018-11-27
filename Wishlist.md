# Big Ideas:
* **Exploratory Analysis** - I want to be able to see label distributions, descriptive statistics, and so on for a dataset without ever deciding on a class value.
* **Fast feature tables** - there's no reason that I should have to recreate a new feature table from scratch, re-extracting every feature, etc. if all I want is to change the annotation label or add a new extractor. How do we make our control classes intelligently avoid doing work that they've already done?
* **More Clever Generative Models** - we have no real capacity currently to do anything with graphical models at all. That's an issue for many machine learning researchers.
* **Per-Instance Error Analysis** - I want to be able to see, for a given instance, a list of exactly which features make up that instance and how they affected the decision that was made by the classifier.
* **Make Recipes Friendly / Faster** - I shouldn't need to do anywhere near the current amount of work to get a recipe off the ground.
* **Fix Validation Settings and Classifier Storage**
* **Identify and Exploit Parallelizable Operations**
* **Unit Tests For Everything**

# Little Things:
* Better weightings for n-grams. Counts and binary values are not enough.