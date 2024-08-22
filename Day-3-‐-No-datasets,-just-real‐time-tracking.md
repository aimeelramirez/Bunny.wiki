![1](https://github.com/user-attachments/assets/f82a603a-0187-42f8-8239-099ab938a941)
![2](https://github.com/user-attachments/assets/2172459c-9d7c-42e3-b352-28c50510c57a)
![3](https://github.com/user-attachments/assets/03a72e0e-9db6-45fb-93ba-4463d237a661)




Switched to white yarn for tracking, and lighting might also be influencing the results.

```python 
import cv2
import mediapipe as mp
import numpy as np

# Initialize MediaPipe Hands
mp_hands = mp.solutions.hands
hands = mp_hands.Hands(min_detection_confidence=0.7, min_tracking_confidence=0.7)
mp_drawing = mp.solutions.drawing_utils

def detect_loops_and_needles(needle_region):
    # Convert to HSV for better color detection
    hsv = cv2.cvtColor(needle_region, cv2.COLOR_BGR2HSV)

    # Define color ranges for pink string
    pink_lower = np.array([140, 50, 50])
    pink_upper = np.array([170, 255, 255])

    # Create mask for pink string
    pink_mask = cv2.inRange(hsv, pink_lower, pink_upper)

    # Refine mask by morphological operations
    kernel = np.ones((3, 3), np.uint8)
    pink_mask = cv2.morphologyEx(pink_mask, cv2.MORPH_CLOSE, kernel)
    pink_mask = cv2.morphologyEx(pink_mask, cv2.MORPH_OPEN, kernel)

    # Find contours for loops (pink string)
    pink_contours, _ = cv2.findContours(pink_mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    loop_count = 0
    loop_positions = []

    for contour in pink_contours:
        if cv2.contourArea(contour) > 50:  # Threshold to filter out small contours
            loop_count += 1
            x, y, w, h = cv2.boundingRect(contour)
            loop_positions.append((x + w//2, y + h//2))

    return loop_count, loop_positions

cap = cv2.VideoCapture(0)

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break

    # Convert the BGR image to RGB
    rgb_frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)

    # Process the image and find hands
    result = hands.process(rgb_frame)

    # Draw hand landmarks
    if result.multi_hand_landmarks:
        hand_bboxes = []
        for hand_landmarks in result.multi_hand_landmarks:
            mp_drawing.draw_landmarks(frame, hand_landmarks, mp_hands.HAND_CONNECTIONS)

            # Get the bounding box of the hand
            h, w, c = frame.shape
            x_min = int(min([lm.x for lm in hand_landmarks.landmark]) * w)
            y_min = int(min([lm.y for lm in hand_landmarks.landmark]) * h)
            x_max = int(max([lm.x for lm in hand_landmarks.landmark]) * w)
            y_max = int(max([lm.y for lm in hand_landmarks.landmark]) * h)

            hand_bboxes.append((x_min, y_min, x_max, y_max))

        if len(hand_bboxes) >= 2:
            # Calculate the region between the two hands
            x1, y1, x2, y2 = hand_bboxes[0]
            x3, y3, x4, y4 = hand_bboxes[1]

            middle_x_min = min(x2, x4)
            middle_x_max = max(x1, x3)
            middle_y_min = min(y1, y3)
            middle_y_max = max(y2, y4)

            middle_region = frame[middle_y_min:middle_y_max, middle_x_min:middle_x_max]
            if middle_region.size > 0:
                # Detect loops in the middle region
                loops, positions = detect_loops_and_needles(middle_region)

                # Draw static loop counts
                for i, pos in enumerate(positions):
                    cv2.putText(frame, str(i + 1), (pos[0] + middle_x_min, pos[1] + middle_y_min), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 3, cv2.LINE_AA)

                # Display total loop count in the corner
                total_loops_text = f'Total Loops: {loops}'
                cv2.putText(frame, total_loops_text, (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 3, cv2.LINE_AA)

    cv2.imshow('Hand, Needle, and Loop Detection', frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```