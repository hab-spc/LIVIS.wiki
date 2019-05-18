# LIVIS Workflow
- will be using this as reference when making slides in addition to learning how to refactor this into a React framework

# Where does the app exist?
short answer: svcl server

long answer: application will communicate between three total locations: the lab computer, the camera, and the svcl server. However, the actual application that generates the accessible html to view predicted images and stats and deploy the classifier will live on the svcl server.

- lab computer will be used to communicate to run the camera and the application on the server

# What does the user workflow look like?

0. Communicate with camera to take images
1a. Upload images to svcl server
1b. Preprocess images and generate static html
2. Classify images
3. Visualise predictions (view class probability for each image)
4. Be able to perform annotations
5. Review detection information in a summarized report. 
6. Display model confidence information (accuracy of model after given the ground truths from lab images)

# What's happening in the frontend?

- mosaic of images 
- user interaction with each image, getting a zoom in of it and looking at its associated info
- user interaction with annotating each image. Ability to group images as one label easily (i.e. drag an drop, selection). Being able to write short notes of it.
- user interaction to view the predicted counts vs gtruth counts. 

# What's happening in the backend?

- images are being uploaded to the server after being taken.
- preprocessing and html generation
- classifier prediction, which is then saved to a json file.
- storing annotation information to database


# What should the database contain?

database used for two things: image information & count information

- image information: consists of prediction, probability, image_id, timestamp, and user-annotated ground truth, tags

- count information: class1 count, class 2 count, ..., class n count, timestamp, trial number
	- should be able to export to a csv or something so we can run data analysis on it

