# 🍫 Snack-O-Pia : AI Checkout System

Snac-o-pia : AI checkout system

---

# Introduction

### Evolution of Retail Automation
Traditional retail checkout systems relied on barcode scanning and manual billing. With computer vision and deep learning advancements, automated object detection has revolutionized the shopping experience.

### Object Detection
AI-powered systems such as YOLOv8 allow for immediate product identification, removing the requirement for barcode scanning and decreasing checkout time in retail stores.

### Need for Efficient Billing Systems
Long queues, manual errors, and slow processing highlight the need for a fast, reliable, and fully automated billing solution, ensuring a seamless shopping experience.

---

# Problem Statement

The traditional retail billing process relies on manual barcode scanning, leading to inefficiencies such as long checkout lines, human errors, and dependency on intact barcodes. These limitations result in delays and inconvenience for both customers and cashiers.

To address these challenges, Snack-O-Pia introduces an AI-powered smart billing system using YOLOv8 for object detection. By identifying products through a live camera feed and retrieving price details from a database, the system automates the billing process, eliminating the need for barcode scanning and enhancing efficiency in retail transactions.

---

# Workflow

The system follows this data stream process:

```text
Users upload a recorded video via the Web Interface
        ↓
YOLOv8 analyzes frames to detect objects
        ↓
Detected objects are connected to database entries
        ↓
The bill is consistently updated and displayed on the user interface
```

---

# Implementation

## Data Collection & Preprocessing

Captured images of 8 snack items using a webcam:

- Each team member captured images of two different snack items from various angles.
- Diverse lighting conditions and backgrounds were ensured to improve model generalization.
- A total of 2307 images were collected to enhance the dataset's robustness.

### Used Roboflow for dataset augmentation & annotation

- Annotation: Manually labeled each snack item using Roboflow’s bounding box tool.
- Augmentation: Applied rotation, brightness adjustments, and flipping to increase dataset diversity.
- Exported dataset in YOLOv8-compatible format for training.

### Splitting the dataset

- Training Set: 70%
- Validation Set: 20%
- Testing Set: 10%

Ensured a balanced distribution of each snack item in all sets.

---

## Model Training with YOLOv8 on Google Colab

- Utilized Google Colab for training the YOLOv8 model using cloud-based GPU resources.
- Performed training for 300 epochs to achieve better accuracy.
- Optimized performance by adjusting:
  - Epochs
  - Batch Size
  - Learning Rate
- Generated a confusion matrix to analyze detection accuracy.

---

## Web Interface & User Interaction

### Flask-Based Web Application

Flask was chosen as the backend framework to handle communication between the YOLOv8 model and the front-end.

### Features

- Detection results are processed after video upload.
- The Flask app hosts a local web server where users can view detected products and their prices.
- Product names and prices are retrieved from the MySQL database.
- Front-end designed using HTML, CSS, and Bootstrap for responsiveness.

---

## Database & Billing System

Used MySQL for product storage and billing calculations.

### Database Stores

- Product Names
- Product IDs
- Product Prices

### Billing Functionalities

- Automatic bill calculation
- Dynamic total cost updates
- Multiple item quantity handling

---

## Final Integration & Testing

Integrated object detection, web interface, and database systems for smooth real-time interaction.

### Testing Included

- Database reliability testing
- Transaction validation
- OpenCV integration testing
- UI functionality checks
- Real-time synchronization testing

---

# Result

## ✅ Successful Integration

- YOLOv8 successfully detected snack items in real time.
- Flask-based web interface efficiently displayed detected products and prices.

## ✅ Accuracy and Efficiency

- Model trained on 2307 images achieved high detection accuracy.
- Confusion matrix showed minimal misclassification.

## ✅ Smooth User Experience

- Reduced checkout time significantly.
- Dynamic billing updated automatically as items were detected.

## ⚠️ Challenges Identified

- Poor lighting conditions affected accuracy.
- Overlapping objects sometimes caused misclassification.

---

# Conclusion

The Snack-O-Pia project successfully demonstrates the potential of AI-driven automation in retail billing.

By leveraging:

- YOLOv8 for object detection
- Roboflow for dataset preparation
- Flask for deployment
- OpenCV for image processing
- MySQL for billing and storage

the system effectively eliminates the need for barcode scanning and streamlines the checkout process.

The project addresses major retail challenges such as:

- Long checkout queues
- Manual billing errors
- Slow transaction processing

Although challenges like lighting variation and overlapping object detection remain, future optimizations can further improve the system.

---

# Future Scope

- Enhanced object recognition with larger datasets
- Transfer learning for improved detection accuracy
- Integration with payment gateways (UPI, cards, wallets)
- Multi-camera setup for wider detection coverage
- Edge AI deployment using Raspberry Pi or Jetson Nano
- Smart inventory management integration

---

# 👨‍💻 Authors

Developed as an AI-powered retail automation project using Computer Vision and Deep Learning technologies.
