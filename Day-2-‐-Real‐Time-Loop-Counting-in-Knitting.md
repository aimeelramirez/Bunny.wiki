### Day 2 - Research and Model Building

Today, I dove into TensorFlow, MediaPipe, and OpenCV for various projects.

![Screenshot](https://github.com/user-attachments/assets/66cab54f-2017-4c60-9435-738d0454a28d)

As humans, we make mistakes. It's frustrating to repeatedly fix miscounts or dropped rows. My aim is to accurately count the loops on each hand in real-time, watching for any dropped or added stitches.

To enhance accuracy and performance, I'm refining the data and developing a new model. I'm referencing knitting and crocheting training datasets on Kaggle:
- [Crochet Samples V3](https://www.kaggle.com/datasets/bjoved00/crochet-samples-v3)
- [UCF101 Action Recognition - Knitting Directory](https://www.kaggle.com/datasets/matthewjansen/ucf101-action-recognition)

**Object Detection with TensorFlow:**

My detection of the space between hand controllers wasn't as accurate as I'd hoped. Detecting gaps between needle colors isn't enough. If masking isn't precise, the model will need to learn to catch outliers and anomalies.

I wanted to count the loops highlighted in pink and remove the region highlight to simplify the count amidst other objects.
![Screenshot](https://github.com/user-attachments/assets/255576b6-4b3a-4cc4-8a3e-ebb2d0e6910d)

Here's what I tried:

1. **First Attempt:** Tracing the number of loops on each needle for both hands.
   ![Needle Loops](https://github.com/user-attachments/assets/2b456b4f-a9b9-4a70-be8a-f340cd0ec09b)

2. **Second Attempt:** Removing the green highlight to better detect hand positions between stitches and count stitches. Found the region but missed the count.
   ![Screenshot](https://github.com/user-attachments/assets/9b13df46-664f-4206-9be2-b16c95dc2716)

3. **Third Attempt:** Focusing on counting loops on a single needle between the hands by removing the region highlight.
   ![Counting](https://github.com/user-attachments/assets/dc3ce281-33b8-46d1-8aa1-4ec9b3f58595)

4. **Final Attempt:** The final attempt to map the looms/loops per needle. That was inaccurate... as the counting was inconsistent, often missing or double-counting loops when observed.

 ![Model](https://github.com/user-attachments/assets/e2e1f1cb-d5c5-44e9-8917-25c30b4a9afe)
I need to account for outliers, abnormalities, anomalies, and any other statistical variations that should be included in the tracing process.

![Screenshot 2024-08-08 014646](https://github.com/user-attachments/assets/0e663ec1-ec25-486e-99df-9842e7704dbd)

Things i need to check:


1. **Missing Data**:
   - **Solution**: Implement a detection algorithm that identifies gaps and interpolates missing loops based on surrounding data.
   - **User Prompt**: "Please ensure both hands are fully visible. If loops are missing, try moving your hands closer to the camera."

2. **Noise**:
   - **Solution**: Use noise reduction techniques and filters to minimize random variations in detection.
   - **User Prompt**: "We detected some noise. Please hold your hands steady and ensure the background is clear of distractions."

3. **Trends**:
   - **Solution**: Analyze loop counts over multiple rows to identify and adjust for any trends.
   - **User Prompt**: "It looks like your loop count is more/less than what was initially done from the start. Please maintain a consistent knitting technique and hand position."

5. **Bias**:
   - **Solution**: Calibrate the detection system regularly to ensure it accurately counts loops without systematic errors.
   - **User Prompt**: "We detected a consistent bias. Please adjust your hand position and ensure the camera angle is optimal."

7. **Purl Alignment**:
   - **Solution**: Ensure the purl stitches are aligned correctly to improve loop detection.
   - **User Prompt**: "Please ensure your purl stitches are properly aligned to help the system accurately read the loops."

8. **Data Distribution**:
   - **Solution**: Analyze the distribution of loop counts to identify normal and abnormal patterns.
   - **User Prompt**: "We observed unusual loop counts. Please ensure both hands are clearly visible and centered in the frame."

### General User Prompts for Better Tracking:

- "Ensure both hands are always visible and within the camera's field of view."
- "Move your hands closer to the camera if the loops are not being detected accurately."
- "Move your hands further away from the camera if the loops appear too large and are being miscounted."
- "Maintain a steady hand position and consistent knitting technique to improve detection accuracy."
- "Make sure the background is clear and well-lit to reduce detection errors."


**Why Train a Model?**
Training a model to count loops between hands and needles is vital for consistency in knitting and crocheting, especially with circular needles where traditional counting methods might fail. 🧶

### Steps to Create the Model using TensorFlow Model Builder:
1. **Data Collection**: Compile relevant datasets from Kaggle.
2. **Data Preprocessing**: Clean and format the data for training.
3. **Model Training**: Utilize TensorFlow Model Builder to train the model.
4. **Evaluation**: Assess the model's performance and make necessary adjustments.
5. **Deployment**: Deploy the model for real-time loop counting.

Code ideas:

```python
import socket
import json

class Validator:
    def __init__(self):
        self.error_messages = {
            "missing_data": {
                "solution": "Implement a detection algorithm that identifies gaps and interpolates missing loops based on surrounding data.",
                "prompt": "Please ensure both hands are fully visible. If loops are missing, try moving your hands closer to the camera."
            },
            "noise": {
                "solution": "Use noise reduction techniques and filters to minimize random variations in detection.",
                "prompt": "We detected some noise. Please hold your hands steady and ensure the background is clear of distractions."
            },
            "trends": {
                "solution": "Analyze loop counts over multiple rows to identify and adjust for any trends.",
                "prompt": "It looks like your loop count is more/less than what was initially done from the start. Please maintain a consistent knitting technique and hand position."
            },
            "bias": {
                "solution": "Calibrate the detection system regularly to ensure it accurately counts loops without systematic errors.",
                "prompt": "We detected a consistent bias. Please adjust your hand position and ensure the camera angle is optimal."
            },
            "purl_alignment": {
                "solution": "Ensure the purl stitches are aligned correctly to improve loop detection.",
                "prompt": "Please ensure your purl stitches are properly aligned to help the system accurately read the loops."
            },
            "data_distribution": {
                "solution": "Analyze the distribution of loop counts to identify normal and abnormal patterns.",
                "prompt": "We observed unusual loop counts. Please ensure both hands are clearly visible and centered in the frame."
            }
        }

    def validate(self, data):
        errors = []
        if self.detect_missing_data(data):
            errors.append(self.error_messages["missing_data"])
        if self.detect_noise(data):
            errors.append(self.error_messages["noise"])
        if self.detect_trends(data):
            errors.append(self.error_messages["trends"])
        if self.detect_bias(data):
            errors.append(self.error_messages["bias"])
        if self.detect_purl_alignment(data):
            errors.append(self.error_messages["purl_alignment"])
        if self.detect_data_distribution(data):
            errors.append(self.error_messages["data_distribution"])
        return errors

    def detect_missing_data(self, data):
        # Implement detection logic
        return False

    def detect_noise(self, data):
        # Implement detection logic
        return False

    def detect_trends(self, data):
        # Implement detection logic
        return False

    def detect_bias(self, data):
        # Implement detection logic
        return False

    def detect_purl_alignment(self, data):
        # Implement detection logic
        return False

    def detect_data_distribution(self, data):
        # Implement detection logic
        return False

    def general_user_prompts(self):
        return [
            "Ensure both hands are always visible and within the camera's field of view.",
            "Move your hands closer to the camera if the loops are not being detected accurately.",
            "Move your hands further away from the camera if the loops appear too large and are being miscounted.",
            "Maintain a steady hand position and consistent knitting technique to improve detection accuracy.",
            "Make sure the background is clear and well-lit to reduce detection errors."
        ]

def main():
    validator = Validator()
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.bind(('localhost', 65432))
    server_socket.listen(1)
    print("Server is listening on port 65432...")

    while True:
        conn, addr = server_socket.accept()
        print(f"Connected by {addr}")
        data = conn.recv(1024)
        if not data:
            break
        data = json.loads(data.decode('utf-8'))
        print(f"Received data: {data}")
        
        # Validate the data
        errors = validator.validate(data)
        
        response = {
            "errors": errors,
            "general_prompts": validator.general_user_prompts()
        }

        conn.sendall(json.dumps(response).encode('utf-8'))
        conn.close()

if __name__ == "__main__":
    main()

```

I'm hosting the dataset on Kaggle so it can be easily cited in Python. I'll ensure the model looks much better than I did in these photos (Excuse my eczema, patchy skin, and no make-up; just being transparent)! 😅

<u> To be continued next week after spending time with my little one. 🐣</u> Nevermind...it was canceled. (Again).

**Additional Resources:**
- [Object Detection Counting with TensorFlow](https://github.com/ahmetozlu/tensorflow_object_counting_api?tab=readme-ov-file)
- [Masking Objects in Object Detection Counting](https://github.com/ahmetozlu/tensorflow_object_counting_api/tree/master/mask_rcnn_counting_api)
- [Model Maker Documentation](https://www.tensorflow.org/lite/models/modify/model_maker/object_detection)