1) URL to a Github repository (A) that contains all of your training code/codelabs you used and in its wiki's document have the following pages:


data = discuss showing examples of data used in training and contain links to google drive locations where full data is stored (make sure the google drive location has readme files in folder explaining data)

results = show the training graphs from tensorboard showing accuracy/loss curves as appropriate to your task

testing = show results for 10 unique test images/videos and show the input and the results of classification/detection/etc. (as per your task)

 # Data
https://drive.google.com/drive/folders/15SseO7t-9PGugpMY1TisGxZGIhjJkK50?usp=sharing

The data we used in training Google Gemini were various images of foods in various stages of decay. Along with the images we added labels to each image that listed names of the foods that the images contained, a description of what they were afflicted with (whether they were fine, rotting, held mold, etc.), and the level of edibility of each food item in said image. The results of the food identification by Gemini would then be sent to SAM for segmentation.

Sample Images:

![313](https://github.com/user-attachments/assets/19588f50-c05e-4017-9f9f-5de25a8ea4f1)

![304](https://github.com/user-attachments/assets/2ff2ef15-3ab4-41c1-9a3a-ac5f6bc40e0b)

# Results

![IMG-20251128-WA0000](https://github.com/user-attachments/assets/6a6123a8-f6b4-477d-b49b-cb1d481af9bc)

# Testing

<img width="845" height="702" alt="image" src="https://github.com/user-attachments/assets/dfd5f2c8-759a-4abb-8632-36adcc8394fe" />

![IMG-20251121-WA0000](https://github.com/user-attachments/assets/8ca5a7a6-03a7-4fa5-b978-46687947c26b)

![IMG-20251123-WA0001](https://github.com/user-attachments/assets/5a1af31e-7103-474e-a1d3-a2338b4fba38)
