# DIPTS__WS4
# DIGITAL_IMAGE_PROCESSING_TECHNIQUES_WS4


# EXPERIMENT: COIN DETECTION USING IMAGE PROCESSING AND SIMPLE BLOB DETECTOR

**Name:** CHEVURU KOUSHIK 
**Register Number:** 212225240028 
**Date:** 06-12-2026

## 1. Aim
To detect and count coins in an image using image processing techniques, morphological operations, and the Simple Blob Detector in OpenCV.

## 2. Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

## 3. Libraries Used
- `cv2` – Image processing and blob detection.
- `numpy` – Image array operations.
- `matplotlib.pyplot` – Displaying images and results.

## 4. Procedure

1. Import the required Python libraries.
2. Read the input coin image using `cv2.imread()`.
3. Display the original image using Matplotlib.
4. Convert the original image into grayscale using `cv2.cvtColor()`.
5. Split the image into Red, Green, and Blue channels using `cv2.split()`.
6. Apply Binary Inverse Thresholding using `cv2.threshold()`.
7. Create an elliptical structuring element using `cv2.getStructuringElement()`.
8. Apply dilation using `cv2.dilate()` to expand the foreground regions.
9. Configure Simple Blob Detector parameters.
10. Set blob filtering conditions based on color, area, circularity, convexity, and inertia.
11. Create the Simple Blob Detector using `cv2.SimpleBlobDetector_create()`.
12. Detect blobs using `detector.detect()`.
13. Count the detected coins using `len(keypoints)`.


## PYTHON PROGRAMMING:
## CODE:
~~~
import cv2
import matplotlib.pyplot as plt
import numpy as np
~~~
## CODE:
~~~
# Read image
# Store it in the variable image
image = cv2.imread(r"C:\Users\acer\Downloads\WhatsApp Image 2026-12-04 at 16.18.52.jpeg")
~~~
## CODE:
~~~
# Dont Change the Code 
imageCopy = image.copy()
plt.imshow(image[:,:,::-1]);
plt.title("Original Image")
plt.show()
# Expected output
~~~
## OUTPUT:
<img width="493" height="537" alt="image" src="https://github.com/user-attachments/assets/f38a66cc-6193-47b6-b9a8-268fbb816ea2" />

## CODE:
~~~
# Convert image to grayscale
# Store it in the variable imageGray
imageGray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
~~~
## CODE:
~~~
plt.figure(figsize=(12,12))
plt.subplot(121);plt.imshow(image[:,:,::-1]);plt.title("Original Image")
plt.subplot(122); plt.imshow(imageGray,cmap='gray');plt.title("Grayscale Image"); plt.show()
# Expected output
~~~
## OUTPUT:
<img width="1226" height="648" alt="image" src="https://github.com/user-attachments/assets/c0c3f3f1-4ae3-430a-86e7-8b0ef3599e33" />

## CODE:
~~~
# Split cell into channels
# Store them in variables imageB, imageG, imageR
imageRGB = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
# Split into RGB channels
imageR, imageG, imageB = cv2.split(imageRGB)
~~~
## CODE:
~~~
plt.figure(figsize=(20,12))
plt.subplot(141);plt.imshow(image[:,:,::-1]);plt.title("Original Image")
plt.subplot(142);plt.imshow(imageB,cmap='gray');plt.title("Blue Channel")
plt.subplot(143);plt.imshow(imageG,cmap='gray');plt.title("Green Channel")
plt.subplot(144);plt.imshow(imageR,cmap='gray');plt.title("Red Channel");
plt.show()
# Expected output
~~~
## OUTPUT:
<img width="1260" height="327" alt="image" src="https://github.com/user-attachments/assets/21109056-8ef9-4d9b-a44b-6d757570f88f" />

## CODE:
~~~
threshold_value = 50
# Binary inverse threshold
_, thresh = cv2.threshold(imageGray,threshold_value,255,cv2.THRESH_BINARY_INV)
~~~
## CODE:
~~~
# Display the thresholded image
plt.figure(figsize=(8, 7))
plt.imshow(thresh, cmap='gray')
plt.title("Threshold Binary Inverse")
plt.axis("on")
plt.show()
# Expected output
~~~
## OUTPUT:
<img width="477" height="512" alt="image" src="https://github.com/user-attachments/assets/47edb49e-577d-4a8a-8b6f-946cc896e0ef" />

## CODE:
~~~
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(5, 5))
~~~

## CODE:
~~~
threshold_value = 40
_, thresh1 = cv2.threshold(imageGray,threshold_value,255,cv2.THRESH_BINARY_INV)
dilated = cv2.dilate(thresh1,kernel,iterations=2)
~~~
## CODE:
~~~
plt.figure(figsize=(8, 7))
plt.imshow(dilated, cmap='gray')
plt.title("Dilated Image Iteration 2")
plt.axis("on")
plt.show()
~~~
## OUTPUT:
<img width="460" height="517" alt="image" src="https://github.com/user-attachments/assets/95ca97ef-a2b3-4ecf-ad96-9cd291a36932" />

## CODE:
~~~
plt.figure(figsize=(8, 7))
plt.imshow(dilated, cmap='gray')
plt.title("Eroded Image")
plt.axis("on")
plt.show()
~~~
## OUTPUT:
<img width="460" height="521" alt="image" src="https://github.com/user-attachments/assets/b3194bbd-be39-4bb2-b506-1335bfe6a79e" />

## CODE:
~~~
params = cv2.SimpleBlobDetector_Params()

params.filterByColor = True
params.blobColor = 0

params.minDistBetweenBlobs = 10

# Area
params.filterByArea = True
params.minArea = 500
params.maxArea = 50000

# Circularity
params.filterByCircularity = True
params.minCircularity = 0.5

# Convexity
params.filterByConvexity = True
params.minConvexity = 0.5

# Inertia
params.filterByInertia = True
params.minInertiaRatio = 0.5
~~~
## CODE:
~~~
# Create SimpleBlobDetector
detector = cv2.SimpleBlobDetector_create(params)
~~~
## CODE:
~~~
# Detect blobs
keypoints = detector.detect(dilated)
~~~
## CODE:
~~~
# Print number of coins detected
print("Number of coins detected:", len(keypoints))
~~~
## OUTPUT:
<img width="407" height="78" alt="image" src="https://github.com/user-attachments/assets/3b2feb49-0799-4f9c-be6f-d49d2c957ede" />


## 5. Image Processing Functions Used

| Function | Description |
|---|---|
| `cv2.imread()` | Reads the input image. |
| `cv2.cvtColor()` | Converts the image into grayscale or RGB. |
| `cv2.split()` | Separates image color channels. |
| `cv2.threshold()` | Converts grayscale into a binary image. |
| `cv2.getStructuringElement()` | Creates a morphological kernel. |
| `cv2.dilate()` | Expands foreground regions. |
| `cv2.SimpleBlobDetector_create()` | Creates a blob detector. |
| `detector.detect()` | Detects blobs in the image. |

## 6. Blob Detection Parameters

- **Color:** Detects dark-colored blobs.
- **Area:** Filters blobs based on minimum and maximum area.
- **Circularity:** Identifies circular-shaped objects.
- **Convexity:** Filters objects based on their convex shape.
- **Inertia:** Filters objects based on their shape and elongation.
- **Minimum Distance:** Maintains minimum distance between detected blobs.

## 7. Result

The coin detection experiment was performed successfully using OpenCV. The image was processed using grayscale conversion, thresholding, and morphological operations. The Simple Blob Detector identified the coin-like regions and calculated the number of detected blobs.

## 8. Conclusion

This experiment demonstrates how image processing and blob detection techniques can be used to identify and count coins in an image. Simple Blob Detection helps identify objects based on their color, area, circularity, convexity, and inertia.

**Submitted By:**  
CHEVURU KOUSHIK
**Register Number:** 212225240028
