# Installation

## Python version
We recommend using the latest version of Python 3.10+
## Dependencies
Use the command below to install all required dependencies:
`$ pip install -r requirements.txt`

* [OpenCV](https://opencv.org/) - Library implementing computer vision tools. Used for image preprocessing to clean image before being sent to the model
* [EasyOCR](https://github.com/JaidedAI/EasyOCR) - Pretrained model for recognition and detection of text in images. This provides us with 
* [Numpy](https://numpy.org/) - Library for building and working with mathematical models. Allows for representation of input image as a matrix. 
* [Gradio](https://www.gradio.app/) - Platform allowing for easy deployment of machine learning models. Creates a browser interface allowing users to interact with a UI. 
* [Transformers](https://huggingface.co/docs/transformers/index) - Provides the pre-trained model and weights we use for recognition of handwritten text. This package also installs PyTorch.
* [Ultralytics](https://github.com/ultralytics/ultralytics) - We use YOLOv8, an object detection model, that we train on pictures containing the sign-in form.
* [Pillow](https://pillow.readthedocs.io/en/stable/) - Library for image manipulation.
* [Editdistance](https://pypi.org/project/editdistance/) - Implementation of the edit distance algorithm used for checking recognised names against our database.

# Install
The installation of this application may vary based on the OS you have. On Windows OS, WSL is highly recommended to be used for the following commands, whereas MacOS and Linux will be able to run the commands natively.

We will first copy the project files into a local folder by using the following command:

`$ git clone https://github.com/rajdhal/trOCR.git`


After the files are copied, we will then navigate to the project directory:

`$ cd trOCR`

Now, once we are in the project directory, we have the option of using a virtual environment for the project. What this allows is for easy installation and uninstallation of the projects dependencies, and is recommended to be used. To create and activate the virtual environment folder, the following commands will be used, and will create a folder named .venv in the project’s root folder that will store all dependencies installed later.

`$ python3 -m venv .venv`
`$ source venv/bin/activate`

Once the environment folder is created and activated we can install our dependencies

`$ pip install -r requirements.txt`

As this project utilizes PyTorch as one of the dependencies, its workload is highly sped up through the use of a Nvidia GPU. To allow PyTorch to use the GPU, install the [correct version](https://pytorch.org/multipy/main/setup.html) of [CUDA](https://developer.nvidia.com/cuda-toolkit). 

# Tutorial
To open the Gradio server use the command
`$ python3 main.py`

This will start a local server on port 7860. Click the link generated to open the UI in a browser. 


Submitting an image of the form or using the provided sample image will send the image to the name recognition pipeline. If an Nvidia GPU is available with CUDA installed, then the app should finish in around 10 seconds, outputting an annotated image, the table of first and last names, and download link for the CSV file. If no GPU is connected, then expect the app to take a bit longer to run. 

# Module Documentation
## main
The main module contains the function that starts the application. Defines the interface of the Gradio app.

## draw
The draw module is designed to process images with detected forms, draw bounding boxes around first and last names, and perform text recognition on these names using trOCR libraries. The script aims to recognize names from the 4990 attendance form, considering potential names from the following columns on the form: “FIRST NAME" and "LAST NAME"

Function: draw.**draw_BBOX(img)**
Returns the final processed image with the recognized text overlaid onto the image, as well as a CSV file containing first and last name pairs.

Function: draw.**sort_and_correct**(bboxes, allowed_x_range, allowed_y_range)
Returns a sorted set of bounding boxes, where any erroneous text bounding boxes are removed. It does this by sorting based on the x and y coordinates of the bounding box, and comparing it to the allowed x and y range values that are passed into the function

Function: draw.**check_overlap**(bboxes)
This function takes a sorted set of bounding boxes as input and returns a corrected set such that any overlapping bounding boxes are combined.

## namecheck2
The namecheck2 module is used for checking a string recognized by the model against a database of known, common names.

Function: namecheck2.**check**(name: str, surname = None)
Returns a name after checking the input string against a database of known names. If the input string is within a threshold edit distance to some amount of common names, the name with the lowest edit distance to the input is returned. Otherwise, returns the original string. Surname toggles whether the database checks for first names or last names.

## predict_crop
The predict_crop module utilizes YOLOv8 to take in an image as input, and using our custom trained model, it will output a cropped image containing only the attendance form.

Function: predict_crop.**IdentifyForm**(image)
Returns a cropped PIL image by selecting the bounding box returned by our model with the highest confidence, and cropping to that bounding box.

## trocr
This module is what performs the text recognition of the input image. This essentially just sets up and calls the pre-trained [TrOCR](https://huggingface.co/docs/transformers/model_doc/trocr) model.

## draw2 (WIP)
The draw2 module is a reimplementation of the [draw](https://docs.google.com/document/d/1OCOG1EpoxO1YqKlw7cXqBH51Cx86GfpYehNHzGNyxLU/edit#heading=h.gqrd3ryjjxa8) module that uses OpenCV to identify and draw bounding boxes instead of EasyOCR. This module identifies the grid of the table instead of locating the headings. Currently not actively used as the accuracy of the name recognition is lower than using the original draw module, however once working, it could help make the app extendable to other forms.

Function: draw2.**draw_BBOX**(img)
This function takes an image as input, performs text recognition on the image, and returns the processed image along with the output CSV file

OpenCV is used to create a thresholded image. Then, all contiguous whitespaces are found. The function estimates the average area of the whitespaces, and uses this to determine which whitespace corresponds with a cell in the table. The cells are then sorted by their location on the page, creating an ordered matrix of bounding boxes. Each cell is passed into the [trocr](https://docs.google.com/document/d/1OCOG1EpoxO1YqKlw7cXqBH51Cx86GfpYehNHzGNyxLU/edit#heading=h.fxxlg28bylsx) module, and the recognized string is saved to the returned list.

## name_crop (WIP)
The name_crop module provides a helper function for the [draw2](https://docs.google.com/document/d/1OCOG1EpoxO1YqKlw7cXqBH51Cx86GfpYehNHzGNyxLU/edit#heading=h.5kw97nbpxdaw) implementation. 

Function: name_crop.**name_crop**(img)
This function takes a cropped image of a cell of the table as input, then returns a new crop that modifies the boundaries to make it friendlier for image recognition. 

TODO: More work needed to find optimal crop for input into OCR. 

# Datasets
## Names
The names.db file contains a sqlite3 database which holds the top 100 most common first and last names from Canada, USA, India, China, Iran, Turkey, and some other common countries. The data is taken from the [name census project](https://census.name/). The top 100 names per country are provided for free, and the list of names was cleaned of duplicates separately. The create_name_database module will create a new sqlite3 database from the provided CSV files.

## Weights
The YOLOv8 models that we implemented in our project are contained in the weights folder. These models underwent training on a dataset of 100 images for a total of 100 epochs. Following the completion of training, two distinct models were created and included in the weights folder.
 * best.pt contains the model where the loss function was most minimized, and thus is most accurate. 
 * last.pt contains the final model that was trained at the end of the 100th epoch, and may be overconfident.