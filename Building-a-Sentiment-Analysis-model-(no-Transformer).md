Sentiment Analysis (no attention)

-	Make sure the dataset has labelled information.
-	Perform a data analysis of each text input size and the balance among the different classes. In this case we assume we have a binary class problem (labels are good or bad).
-	If class imbalance occurs, apply techniques like SMOTE or Under-Sampling. Appling augmentation or any method that needs data generation will add complicacy.
-	Decide on the tokenization that will be used. BPE is a good choice. Some of the tokenizers are provided in Huggingface, fastai or spaCy libraries.
-	Select a threshold for unknown tags. Any word or tags that has a frequency lower than the threshold  value.
-	Setup a ML model. You can customize the model the way you want it. It can be as follow:
o	Embedding layer* -> LSTM/GRU layer* -> Linear layer -> Softmax model
-	It's time to train with the 70% training data, and then the rest will be used for testing.
-       As this is a binary classifier, accuracy & F1 Score are 2 good options to test the model performance.


* Optional model design blocks