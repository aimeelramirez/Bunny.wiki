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

4. **Final Attempt:** Successfully reading the total but increment numerals were mapped wrong within the region.
   ![Model](https://github.com/user-attachments/assets/e2e1f1cb-d5c5-44e9-8917-25c30b4a9afe)

**Why Train a Model?**
Training a model to count loops between hands and needles is vital for consistency in knitting and crocheting, especially with circular needles where traditional counting methods might fail. 🧶

### Steps to Create the Model using TensorFlow Model Builder:
1. **Data Collection**: Compile relevant datasets from Kaggle.
2. **Data Preprocessing**: Clean and format the data for training.
3. **Model Training**: Utilize TensorFlow Model Builder to train the model.
4. **Evaluation**: Assess the model's performance and make necessary adjustments.
5. **Deployment**: Deploy the model for real-time loop counting.

I'm hosting the dataset on Kaggle so it can be easily cited in Python. I'll ensure the model looks much better than I did in these photos (Excuse my eczema, patchy skin, and no make-up; just being transparent)! 😅

To be continued next week after spending time with my little one. 🐣

**Additional Resources:**
- [Object Detection Counting with TensorFlow](https://github.com/ahmetozlu/tensorflow_object_counting_api?tab=readme-ov-file)
- [Masking Objects in Object Detection Counting](https://github.com/ahmetozlu/tensorflow_object_counting_api/tree/master/mask_rcnn_counting_api)
- [Model Maker Documentation](https://www.tensorflow.org/lite/models/modify/model_maker/object_detection)