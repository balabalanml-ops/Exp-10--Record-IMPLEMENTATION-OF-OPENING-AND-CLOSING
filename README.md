## Record-IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Aim:

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

## The program performs the following operations:

* Morphological Opening
* Morphological Closing
* Software Used
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

## Algorithm:

## Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

## Step 2:

Create or load an input image containing foreground objects.

## Step 3:

Display the original image.

## Step 4:

Create a structuring element (kernel) of suitable size.

## Step 5: Opening Operation:

* Apply the Opening operation using the structuring element.
* Opening consists of Erosion followed by Dilation.
* Remove small foreground noises while preserving the shape of larger objects.
* Display the opened image.

## Step 6: Closing Operation:

* Apply the Closing operation using the structuring element.
* Closing consists of Dilation followed by Erosion.
* Fill small holes and gaps within foreground objects.
* Display the closed image.

## Step 7:

Compare the original, opened, and closed images.


## Program:

## Developed by: sribalakumaran R

## Register Number: 212225220104

### Original Image:

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'SRIBALAKUMARAN', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```

```
kernel = np.ones((3, 3), np.uint8)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB)) 
plt.title("Input Image with Text")
plt.axis('off')
```

### Opening Operation:

```
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB)) 
plt.title("Opening Operation")
plt.axis('off')
```

### Closing Operation:

```
closing = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
plt.imshow(cv2.cvtColor(closing, cv2.COLOR_BGR2RGB))
plt.title("Closing")
plt.axis("off")
```

## OUTPUT:

## Original Image:

* The input image is displayed.
* The image serves as the source for morphological processing.

## Input Text With Image:

<img width="725" height="606" alt="image" src="https://github.com/user-attachments/assets/5905777b-4106-4dc2-9e5a-b7725ce36fef" />


## Opening Operation:

* Original image is displayed.
* Opened image is displayed.
* Small foreground noise is removed.
* Thin protrusions and isolated pixels are eliminated.
* Object boundaries become smoother.

## Output:

<img width="597" height="571" alt="image" src="https://github.com/user-attachments/assets/906abf47-e8c7-41e1-b33b-5697819bed7f" />


## Closing Operation:

* Original image is displayed.
* Closed image is displayed.
* Small holes and gaps inside objects are filled.
* Broken regions are connected.
* Object boundaries become more continuous.

## Output:
<img width="595" height="572" alt="image" src="https://github.com/user-attachments/assets/18986deb-b8a6-4321-8560-a138854dfa82" />



## Applications:

## Opening:

* Noise removal in binary images.
* Separation of connected objects.
* Preprocessing for object detection.

## Closing:

* Filling small holes in objects.
* Connecting nearby components.
* Enhancing segmented regions.

## Advantages:

## Opening:

* Removes unwanted foreground noise.
* Preserves major object structures.
* Improves segmentation quality.

## Closing:

* Restores object continuity.
* Eliminates small background gaps.
* Improves object representation.

## Result:

Thus, the morphological operations Opening and Closing are successfully implemented using OpenCV.
