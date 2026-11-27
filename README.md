# OPENING--AND-CLOSING
## EX:10 - Record-IMPLEMENTATION OF OPENING AND CLOSING
## NAME: RAHUL KRISHNA S
## REG.NO: 212223040162
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'RAHUL KRISHNA S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

<img width="389" height="410" alt="b4695115-7e9f-4f4e-954c-86934f271dd2" src="https://github.com/user-attachments/assets/58050667-9f69-4417-8c33-06fab8b3697d" />


# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

<img width="389" height="410" alt="54937eb7-615a-4cd4-9c3a-77732f9dcd82" src="https://github.com/user-attachments/assets/aa97b424-889a-49d1-b548-824a210ef803" />

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')

<img width="389" height="410" alt="bab84297-9a16-446e-aa65-1b74c7b42c6f" src="https://github.com/user-attachments/assets/1677ffd0-da45-42b0-8a55-9bc234b6e476" />
