# Aircraft Damage Classification and Image Captioning (VGG16 + BLIP)

## Project Overview

This project demonstrates a deep learning pipeline for detecting structural damage in aircraft images and generating natural language descriptions of the damage.

The system combines:

* **Computer Vision** using a VGG16 transfer learning model
* **Multimodal AI** using a BLIP model for image captioning

The goal is to classify aircraft damage (such as cracks) and automatically generate descriptive captions explaining the observed damage.

---

## Technologies Used

* Python
* TensorFlow / Keras
* Transfer Learning (VGG16)
* BLIP Image Captioning Model
* NumPy
* Matplotlib

---

## Model Training Performance

The model was trained using transfer learning and evaluated using training and validation accuracy curves.

![Accuracy Curve](accuracy_curve.png)

---

## Example Model Prediction

The trained model correctly identifies structural damage in aircraft images.

![Prediction Example](prediction_visualization.png)

---

## Image Captioning Output

The BLIP model generates natural language descriptions of the detected damage.

Example output:

> "This is a detailed photo showing the damage to the fuselage of the aircraft."

![Caption Output](caption_summary_output.png)

---

## Project Structure

```
aircraft_damage_classification_blip.ipynb
accuracy_curve.png
prediction_visualization.png
caption_summary_output.png
README.md
```

---

## Author

Todd Coulombe

Completed as part of the **IBM Deep Learning and Neural Networks with Keras** course.
