# Canny Edge Detection

## Aim
To perform edge detection on a given image using the Canny Edge Detection algorithm in OpenCV.

## Software Required
- Python 3.x  
- OpenCV (`cv2` module)  
- NumPy  
- Matplotlib  

## Algorithm (5 Steps)
1. **Read and Convert Image:** Load the image and convert it to grayscale for processing.  
2. **Noise Reduction:** Apply Gaussian Blur to smooth the image and reduce noise.  
3. **Compute Gradients:** Detect intensity gradients using Sobel filters internally.  
4. **Non-Max Suppression:** Thin the detected edges to preserve sharp boundaries.  
5. **Thresholding and Hysteresis:** Apply double threshold to identify and connect strong edges.

## Python Code
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = cv2.imread('bird.jpeg') 
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
plt.figure(figsize=(10,10))
plt.subplot(121);plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB));plt.title("Input Image")
plt.subplot(122);plt.imshow(gray_image,cmap='gray');plt.title("Gray Image")
plt.show()
blur = cv2.GaussianBlur(gray_image, (5,5), 0)
plt.imshow(blur, cmap='gray'); plt.title("Blurred Image"); plt.show()
low = 50
high = 150
edges = cv2.Canny(blur, low, high)
plt.figure(figsize=(10,5))
plt.subplot(1,2,1);plt.imshow(edges, cmap='gray'); plt.title("Canny Edges"); plt.axis('off');
plt.subplot(1,2,2);plt.imshow(gray_image, cmap='gray'); plt.title("Original image");plt.axis('off'); 
plt.show()
```

## Output:
![alt text](image.png)

## Result
The Canny Edge Detection algorithm successfully detects and highlights the edges of objects in the input image, providing a clear edge map of the scene.