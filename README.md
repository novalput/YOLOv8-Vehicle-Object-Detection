<H1 align="center">
Vehicle Object Detection and Automatic Tracking System Using YOLOv8 and DeepSORT </H1>

## Steps to run Code

- Clone the repository
```
git clone https://github.com/novalput/YOLOv8-Vehicle-Object-Detection.git
```

- Goto the cloned folder.
```
cd YOLOv8-DeepSORT-Object-Tracking
```

- Initiate Virtual Environtment python 3.10.x.
```
python -m venv venv
```

## Activation

Activate the virtual environment based on your operating system:

=== "Windows (CMD)"

    ```cmd
    venv\Scripts\activate
    ```

=== "Linux / macOS (Bash)"

    ```bash
    source venv/bin/activate
    ```

- Install the dependecies
```
pip install -r "requirements.txt"'
```

- Setting the Directory.
```
cd ultralytics/yolo/v8/detect

```
- Downloading the DeepSORT Files From The Google Drive 
```
https://drive.google.com/drive/folders/1kna8eWGrSfzaR6DtNJ8_GchGgPMv3VC8?usp=sharing
```
- After downloading the DeepSORT Zip file from the drive, unzip it go into the subfolders and place the deep_sort_pytorch folder into the yolo/v8/detect folder

- Downloading a Sample Video from the Google Drive
```
https://drive.google.com/file/d/1rjBn8Fl1E_9d0EMVtL24S9aNQOJAveR5/view
```

- Run the code with mentioned command below.

- yolov8 object detection + Tracking + Vehicle Counting
```
python predict.py model=yolov8l.pt source="test3.mp4" show=True
```

### RESULTS

#### Vehicles Detection, Tracking and Counting 
![](./figure/figure1.png)

#### Vehicles Detection, Tracking and Counting
![](./figure/figure3.png)

### Watch the Complete Step by Step Explanation

- Video Tutorial Link  [`YouTube Link`](https://www.youtube.com/watch?v=9jRRZ-WL698)


[![Watch the Complete Tutorial for the Step by Step Explanation](https://img.youtube.com/vi/9jRRZ-WL698/0.jpg)]([https://www.youtube.com/watch?v=StTqXEQ2l-Y](https://www.youtube.com/watch?v=9jRRZ-WL698))

