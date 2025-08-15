**Acknowledgment:** 

In this Project, I used Chatgpt and Kaggle to do the project. These tools were mostly used to write code and learning how to design thhe model and writing the codes.As a beginner, doing this project, without using those resources was almost impossible.
This project is based on the classification of the dataset  CIFAR-100,With this Dataset, we first start with Exploratory Data Analysis:

**EDA:**

	•	Inspecting dataset shape and class distribution
	•	Viewing sample images with labels
	•	Checking image dimensions, channels, and normalization
	•	Understanding label mapping (fine vs coarse labels)
	
**Data Structure:**

Train size: 50000, Test size: 10000
Number of classes: 100
Image size: 32 by 32 pixel
classes: ['apple', 'aquarium_fish', 'baby', 'bear', 'beaver', 'bed', 'bee', 'beetle', 'bicycle', 'bottle', 'bowl', 'boy', 'bridge', 'bus', 'butterfly', 'camel', 'can', 'castle', 'caterpillar', 'cattle', 'chair', 'chimpanzee', 'clock', 'cloud', 'cockroach', 'couch', 'crab', 'crocodile', 'cup', 'dinosaur', 'dolphin', 'elephant', 'flatfish', 'forest', 'fox', 'girl', ‘hamster', 'house', 'kangaroo', 'keyboard', 'lamp', 'lawn_mower', 'leopard', 'lion', 'lizard', 'lobster', 'man', 'maple_tree', 'motorcycle', 'mountain', 'mouse', 'mushroom', 'oak_tree', 'orange', 'orchid', 'otter', 'palm_tree', 'pear', 'pickup_truck', 'pine_tree', 'plain', 'plate', 'poppy', 'porcupine', 'possum', 'rabbit', 'raccoon', 'ray', 'road', 'rocket', ‘rose', 'sea', 'seal', 'shark', 'shrew', 'skunk', 'skyscraper', 'snail', 'snake', 'spider', 'squirrel', 'streetcar', 'sunflower', 'sweet_pepper', 'table', 'tank', 'telephone', 'television', 'tiger', 'tractor', 'train', 'trout', 'tulip', 'turtle', 'wardrobe', 'whale', 'willow_tree', 'wolf', 'woman', 'worm']
Image shape: torch.Size([3, 32, 32]), Label index: 19, Label name: cattle

**MODEL:**

CNN with:
•3 convolutional blocks (Conv → ReLU → BatchNorm → Conv → ReLU → Pool)
•Adaptive AvgPool → Fully Connected Layer
•Output layer: 100 neurons (softmax via CrossEntropyLoss).
•Total parameters: (~few million).
•Optimizer: Adam
•Loss: CrossEntropyLoss.


**MODEL TRAINING:**
 
This is an image classification project.Here are the steps: 

	•	We use nn.CrossEntropyLoss() for multi-class classification with integer class Labels.
	•	out.argmax(1)-> picks the predicted class.   
	•	It reports accuracy, a classification metric.
	•	The model’s final layer must output logits with shape [batch, num_classes].
Conclusion:
The model is making strong early progress, but we see slower accuracy gains.



