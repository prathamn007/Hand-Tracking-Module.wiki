## Hand Tracking Module

A personal project in Python 3.10.0 which was created to understand and implement hand tracking in real time using Google's [Mediapipe](https://google.github.io/mediapipe/) libraries and openCV. Then a module is created out of the code, which will be reused in future projects. Thank you for the [tutorial](https://www.youtube.com/playlist?list=PLZGv5UqBChc1E_VBo1q9rFP75OYin25kP) for making me understand the intricacies of the project. You can learn more about mediapipe-hands [here](https://google.github.io/mediapipe/solutions/hands.html).

<img src = "https://google.github.io/mediapipe/images/mobile/hand_landmarks.png" width = "900"/>
<br><br>
<img src = "https://google.github.io/mediapipe/images/mobile/hand_crops.png" width = "900"/>

## Creating the module

```python
cap = cv2.VideoCapture(0)
```
* Create a variable which captures the feed from the webcam.
```python
mpHands = mp.solutions.hands
hands = mpHands.Hands()
```
* Hands object has the following parameters with their default values: static_image_mode=False, max_num_hands=2, model_complexity=1, min_detection_confidence=0.5, min_tracking_confidence=0.5. 
* `static_image_mode` - If set to false, the solution treats the input images as a video stream. It will try to detect hands in the first input images, and upon a successful detection further localizes the hand landmarks. In subsequent images, once all max_num_hands hands are detected and the corresponding hand landmarks are localized, it simply tracks those landmarks without invoking another detection until it loses track of any of the hands. This reduces latency and is ideal for processing video frames. If set to true, hand detection runs on every input image, ideal for processing a batch of static, possibly unrelated, images. Default to false.
* `max_num_hands` - Maximum number of hands to detect. Default to 2.
* `model_complexity` - Complexity of the hand landmark model: 0 or 1. Landmark accuracy as well as inference latency generally go up with the model complexity. Default to 1.  
* `min_detection_confidence` - Minimum confidence value ([0.0, 1.0]) from the hand detection model for the detection to be considered successful. Default to 0.5.
* `min_tracking_confidence` - Minimum confidence value ([0.0, 1.0]) from the landmark-tracking model for the hand landmarks to be considered tracked successfully, or otherwise hand detection will be invoked automatically on the next input image. Setting it to a higher value can increase robustness of the solution, at the expense of a higher latency. Ignored if static_image_mode is true, where hand detection simply runs on every image. Default to 0.5.           
```python
mpDraw = mp.solutions.drawing_utils
```
* Use the drawing utilities provided by mediapipe. 
```python
success, img = cap.read()
```
* `cap.read()` returns a tuple `(return value, image)`. With the first item you check whether the reading was successful, and if it was then you proceed to use the returned `image`.
```python
if(results.multi_hand_landmarks):
        for handLms in results.multi_hand_landmarks:
            for id, lm in enumerate(handLms.landmark):
                h, w, c = img.shape
                cx, cy = int(lm.x*w), int (lm.y*h)
                print(id, cx, cy)
                cv2.circle(img, (cx, cy), 10, (255,0,255), cv2.FILLED)
            mpDraw.draw_landmarks(img, handLms, mpHands.HAND_CONNECTIONS)
```
* `multi_hand_landmarks` - Collection of detected/tracked hands, where each hand is represented as a list of 21 hand landmarks and each landmark is composed of x, y and z. x and y are normalized to [0.0, 1.0] by the image width and height respectively. z represents the landmark depth with the depth at the wrist being the origin, and the smaller the value the closer the landmark is to the camera. The magnitude of z uses roughly the same scale as x. 
* Obtain the width and height of webcam image using `img.shape`, use that to obtain x and y pixel positions of the landmarks and print them.
* `mpDraw.draw_landmarks()` draws the landmark dots. `mpHands.HAND_CONNECTIONS` draws the lines between the landmarks.
```python
cTime = time.time()
    fps = 1/(cTime-pTime)
    pTime = cTime
    cv2.putText(img, str(int(fps)), (10,70), cv2.FONT_HERSHEY_SIMPLEX, 3,
    (255, 0, 255), 3)  
```
* Self-explanatory code to calculate and print the fps on the webcam image. The parameters of cv2.putText() are shown below:
* `image`: It is the image on which text is to be drawn.
* `text`: Text string to be drawn.
* `org`: It is the coordinates of the bottom-left corner of the text string in the image. The coordinates are represented as tuples of two values i.e. (X coordinate value, Y coordinate value).
* `font`: It denotes the font type. Some of font types are FONT_HERSHEY_SIMPLEX, FONT_HERSHEY_PLAIN, , etc.
* `fontScale`: Font scale factor that is multiplied by the font-specific base size.
* `color`: It is the color of text string to be drawn. For BGR, we pass a tuple. eg: (255, 0, 0) for blue color.
* `thickness`: It is the thickness of the line in px.
* `lineType`: This is an optional parameter.It gives the type of the line to be used.
* `bottomLeftOrigin`: This is an optional parameter. When it is true, the image data origin is at the bottom-left corner. Otherwise, it is at the top-left corner.
* Return Value: It returns an image. 
```python
cv2.imshow("Image", img)
```
* Display the image. Parameters for imshow(): 
    * `window_name`: A string representing the name of the window in which image to be displayed. 
    * `image`: It is the image that is to be displayed.
    * Return Value: It doesn’t returns anything.            
               
               
