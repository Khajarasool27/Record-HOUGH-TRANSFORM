# Experiment 7: Hough Transform
## Name: B.Khaja Rasool
## Reg No: 212224230040
## Aim
To implement the Hough Transform technique using Python and OpenCV to detect straight lines in an image.

## Objectives
- To read and display an input image.
- To convert a color image into a grayscale image.
- To detect edges using the Canny Edge Detector.
- To apply the Probabilistic Hough Line Transform.
- To identify straight lines in an image.


## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Read the input image using `cv2.imread()`.
4. Convert the input image into grayscale using `cv2.cvtColor()`.
5. Display the original input image.
6. Display the grayscale image.
7. Apply Canny Edge Detection using threshold values 50 and 150.
8. Display the detected edges.
9. Apply the Probabilistic Hough Line Transform using `cv2.HoughLinesP()`.
10. Store the detected line coordinates in the variable `lines`.
11. Stop the program.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('Qn_7_.jpg')

gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

edges = cv2.Canny(gray_image, 50, 150)

plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')

lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
```
## OUTPUT
<img width="638" height="478" alt="image" src="https://github.com/user-attachments/assets/ee67a008-1a7c-4803-b0be-da24e9b8281f" />
<img width="637" height="477" alt="image" src="https://github.com/user-attachments/assets/1cdae6e9-58d2-4818-9f45-498c61caf724" />
<img width="635" height="476" alt="image" src="https://github.com/user-attachments/assets/8ab1975d-1d6b-4f88-9a75-10f6bc215081" />
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/843925f5-e939-43a2-89a9-d20e24e06f31" />

## Result
The Hough Transform technique was implemented using OpenCV. The input image was converted into grayscale, and edges were detected using the Canny Edge Detector. The Probabilistic Hough Line Transform was then applied to identify and store straight-line coordinates in the image.

