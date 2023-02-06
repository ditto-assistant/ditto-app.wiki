# Offline NLP Documentation
- This document contains instructions for modifying training data and re-training offline NLP models.
- There are two models that are mainly used:
	1. Intent Classification Model:
		1. First point of entry from prompt -> model.
		2. Classifies a user's prompt into three categories:
			1. Category, sub-category, action
		3. Some modules in Category (like light) will send the prompt to the named entity model below.
	2. Named Entity Recognition Model (NER):
		1. Extracts relevant words from a prompt such as timer counts, Spotify artist name and song, light name and color, and more.

# Updating Intent Classification Model 
1. Open `dataset_ditto_base.csv` located in `modules/offline_nlp/data/dataset_ditto_base.csv/`.
2. Add your new data at the bottom and save changes:
```
category,sub-cat,action,"prompt"
```
For example:
```
conv,none,exit,"please stop talking"
```
3. Create dataset:
```bash
cd modules/offline_nlp/data/
python create_data.py
```
4. Open `modules/offline_nlp/handle.py` and change `self.train` to True:
```python
class NLP:

    def __init__(self, path):
        print('[Fitting Neurons...]')
        self.train = False # Change to True
```
5. Navigate back to assistant's main directory and run handle.py:
```bash
cd ../../../
python -i modules/offline_nlp/handle.py
```
5. After complete, you can test with the following function to verify your new training data worked:
```bash
>>> nlp.prompt("This is a test prompt")
```

# Updating NER Model
1. ...