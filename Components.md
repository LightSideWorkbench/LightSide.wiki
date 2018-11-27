Components describe individual data structures within LightSide. It may be useful to start with [[Workflows]] before you get here.

* [[DocumentList]]: Representation of an input set of data for training or prediction.

* [[FeatureTable]]: Representation of the features extracted from a document list.

* [[TrainingResult]]: Representation of the model that was built with a feature table and an algorithm for classification, as well as the validation metrics that you got when training that model.

* [[Plugin]]: The individual components that make up the LightSide architecture's functionality (without them, it's an empty pipeline with nothing to do; see [[Workflows]].

* [[Recipe]]: The digital representation of a series of steps that went from an input training set to a trained model. Useful for reproducing steps that will be done repeatedly, especially for prediction.

* [[Chef]]: A class that uses recipes to perform some task using the machinery of LightSide.

[[File Formats]] are covered elsewhere.