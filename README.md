# Implementation-of-filter
## Aim:
To implement filters for smoothing and sharpening the images in the spatial domain.

## Software Required:
Anaconda - Python 3.7

## Algorithm:
### Step1
</br>
</br> 

### Step2
</br>
</br> 

### Step3
</br>
</br> 

### Step4
</br>
</br> 

### Step5
</br>
</br> 

## Program:
### Developed By   :ANGELIN GRACY.R
### Register Number:212225240009
</br>

### 1. Smoothing Filters

i) Using Averaging Filter
```Python
import cv2
import matplotlib.pyplot as plt
import numpy as np
image1=cv2.imread("beach.jpg")
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
kernel=np.ones((11,11),np.float32)/169
image3=cv2.filter2D(image2,-1,kernel)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Average Filter Image")
plt.axis("off")
plt.show()
```

<img width="717" height="278" alt="download" src="https://github.com/user-attachments/assets/a74ac152-e02e-4994-902f-a77b458a1bf4" />

ii) Using Weighted Averaging Filter
```Python
kernel1=np.array([[1,2,1],[2,4,2],[1,2,1]])/16
image3=cv2.filter2D(image2,-1,kernel1)
plt.imshow(image3)
plt.title("Weighted Average Filter Image")
plt.axis("off")
plt.show()
```

<img width="513" height="410" alt="download" src="https://github.com/user-attachments/assets/3097d8d1-80b7-4a3c-b3f2-e8df96f2091e" />

iii) Using Gaussian Filter
```Python
gaussian_blur=cv2.GaussianBlur(image2,(33,33),0,0)
plt.imshow(gaussian_blur)
plt.title("Gaussian Blur")
plt.axis("off")
plt.show()
```

<img width="513" height="410" alt="download" src="https://github.com/user-attachments/assets/02adba05-bce2-4587-a246-fd3bb8889ae3" />

iv)Using Median Filter
```Python


median = cv2.medianBlur(image2, 13)

plt.imshow(cv2.cvtColor(median, cv2.COLOR_BGR2RGB))
plt.title("Median Blur")
plt.axis("off")
plt.show()
```

<img width="513" height="410" alt="download" src="https://github.com/user-attachments/assets/842c2daf-1ddd-4274-a334-0def6fc90bf4" />


### 2. Sharpening Filters
i) Using Laplacian Linear Kernal
```Python

kernel2=np.array([[-1,-1,-1],[2,-2,1],[2,1,-1]])
image3=cv2.filter2D(image2,-1,kernel2)
plt.imshow(image3)
plt.title("Laplacian Kernel")
plt.axis("off")
plt.show()



```

<img width="513" height="410" alt="download" src="https://github.com/user-attachments/assets/2e7407df-500a-4e1c-9f0a-1a4199e4266e" />

ii) Using Laplacian Operator
```Python

laplacian=cv2.Laplacian(image2,cv2.CV_64F)
plt.imshow(laplacian)
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()



```

<img width="513" height="410" alt="download" src="https://github.com/user-attachments/assets/1af3704e-4822-491b-b95b-df478c2df157" />






## Result:
Thus the filters are designed for smoothing and sharpening the images in the spatial domain.
