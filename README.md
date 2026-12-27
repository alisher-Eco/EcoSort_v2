EcoSort AI ♻️

An AI-powered waste recognition and automated sorting project.

EcoSort AI is an engineering project focused on developing an intelligent waste recognition and sorting system using computer vision, machine learning, Python, and robotics.

The goal is to build a system that can identify different types of waste and eventually sort them automatically using a physical mechanism.

Project Goals

* Develop an AI model for waste classification.
* Build and organize a custom image dataset.
* Train and evaluate a YOLO object detection model.
* Connect the AI system to physical hardware.
* Develop an automated waste sorting prototype.
* Explore the possibility of creating a mobile waste-collecting robot in the future.

Dataset Classes

The project currently uses five waste categories:

Class ID	Class Name
0	plastic
1	glass
2	metal
3	paper
4	other

Dataset Preparation

The dataset is collected manually using photographs of different waste objects.

The data preparation pipeline is designed to organize images and prepare the dataset for model training.

Workflow

1. Collect images and place them in custom_dataset/raw_inbox/.
2. Run the dataset preparation script.
3. Rename images sequentially using the eco_ naming convention.
4. Generate or update custom_dataset/data.yaml.
5. Split the dataset into training and validation sets:
    * Training: approximately 80%
    * Validation: approximately 20%

Run the preparation script

python prepare_dataset.py

Project Structure

EcoSort_v2/
│
├── README.md
├── .gitignore
├── prepare_dataset.py
│
└── custom_dataset/
    └── data.yaml

Additional dataset folders are generated locally and are not included in the Git repository.

Technologies

* Python
* YOLO
* Computer Vision
* Machine Learning
* OpenCV
* Git and GitHub

Some technologies are planned for future development and integration.

Development Roadmap

Phase 1 — Dataset Preparation

* [x]	Create the GitHub repository.
* [x]	Define five dataset classes.
* [x]	Plan the dataset preparation pipeline.
* [ ]	Collect and organize images.
* [ ]	Prepare training and validation datasets.
* [ ]	Review and annotate images.

Phase 2 — AI Model

* [ ]	Train a YOLO model.
* [ ]	Test object detection on new images.
* [ ]	Evaluate model performance.
* [ ]	Improve the dataset and model accuracy.

Phase 3 — Hardware Integration

* [ ]	Connect a camera.
* [ ]	Integrate a microcontroller.
* [ ]	Build motorized sorting compartments.
* [ ]	Connect AI predictions to the sorting mechanism.

Phase 4 — Advanced Robotics

* [ ]	Develop a more autonomous sorting system.
* [ ]	Explore object collection mechanisms.
* [ ]	Investigate mobile robot navigation.

GitHub Files Policy

To keep this repository lightweight, only source code and essential configuration files are uploaded.

Included:

* README.md
* .gitignore
* Python scripts
* Dataset configuration files

Excluded:

* Raw images and annotated datasets
* images/ and labels/
* raw_inbox/
* Virtual environments (.venv/, venv/)
* Python cache (__pycache__/)
* Training outputs (runs/)
* Model weights (*.pt, *.onnx)

Current Status

Status: Early Development — Dataset Preparation

The repository structure and initial dataset workflow are being established. The next major milestone is collecting and annotating images for all five waste categories.

Project Vision

The long-term vision of EcoSort AI is to develop an intelligent robotic system that can recognize, collect, and sort waste with minimal human intervention.

The project combines artificial intelligence, computer vision, electronics, and mechanical engineering to explore practical solutions for waste management.

⸻

Created as an independent engineering and AI project.

EcoSort AI — Turning waste recognition into intelligent action.

