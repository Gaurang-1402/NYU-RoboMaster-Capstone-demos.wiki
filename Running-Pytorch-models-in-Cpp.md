https://medium.com/mlearning-ai/detecting-objects-with-yolov5-opencv-python-and-c-c7cf13d1483c

You may be wondering what is the file yolov5s.onnx and where can you find it.

yolov5s.onnx is the model file in a format recognized by OpenCV. The original file, yolov5s.pt, can be found in the [YOLOv5 github repository](https://github.com/ultralytics/yolov5/releases).

In order to OpenCV read the model file, it is necessary to convert it to the ONNX format. That is why we are using yolov5s.onnx here.

## Convert to torchscript

```
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
python3 export.py --weights ./path/to/best.pt --img-size 640 --dynamic --optimize --simplify
```

## Convert to .onnx

```
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
python3 export.py --weights ./best.pt --img-size 640 --batch-size 1 --device cpu --dynamic --optimize --simplify --include onnx --opset 11


```




Converting YOLOv5 models to different formats can be easily done [following the instructions here](https://github.com/ultralytics/yolov5/issues/251).

For you convenience, you can just [donwload my `yolov5s.onnx`here](https://github.com/doleron/yolov5-opencv-cpp-python/raw/main/config_files/yolov5s.onnx).

https://medium.com/mlearning-ai/detecting-objects-with-yolov5-opencv-python-and-c-c7cf13d1483c#:~:text=You%20may%20be,yolov5s.onnx%20here.

```c++

#include <opencv2/opencv.hpp>

int main(int, char **)
{
    auto net = cv::dnn::readNet("yolov5s.onnx");
    
    return 0;
}

```