https://medium.com/mlearning-ai/detecting-objects-with-yolov5-opencv-python-and-c-c7cf13d1483c

You may be wondering what is the file yolov5s.onnx and where can you find it.

yolov5s.onnx is the model file in a format recognized by OpenCV. The original file, yolov5s.pt, can be found in the [YOLOv5 github repository](https://github.com/ultralytics/yolov5/releases).

In order to OpenCV read the model file, it is necessary to convert it to the ONNX format. That is why we are using yolov5s.onnx here.

## Convert to torchscript

```
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
python export.py --weights ./path/to/best.pt --include torchscript
python3 export.py --weights ./path/to/best.pt --img-size 640 --dynamic --simplify
```

## Convert to .onnx

```
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
python3 export.py --weights ./best.pt --img-size 640 --batch-size 1 --device cpu --dynamic --simplify --include onnx --opset 11


```

If you face

```
Traceback of TorchScript, original code (most recent call last):
    graph(%input, %weight, %bias, %stride:int[], %padding:int[], %dilation:int[], %groups:int):
        %output_min_max : None = prim::Constant()
        %packed_weight_bias = prepacked::conv2d_clamp_prepack(
                              ~~~~~~~~~ <--- HERE
            %weight, %bias, %stride, %padding, %dilation, %groups,
            %output_min_max, %output_min_max)
RuntimeError: Could not run 'prepacked::conv2d_clamp_prepack' with arguments from the 'CUDA' backend. This could be because the operator doesn't exist for this backend, or was omitted during the selective/custom build process (if using custom build). If you are a Facebook employee using PyTorch on mobile, please visit https://fburl.com/ptmfixes for possible resolutions. 'prepacked::conv2d_clamp_prepack' is only available for these backends: [CPU, BackendSelect, Named, InplaceOrView, AutogradOther, AutogradCPU, AutogradCUDA, AutogradXLA, UNKNOWN_TENSOR_TYPE_ID, AutogradMLC, Tracer, Autocast, Batched, VmapMode].

```

Read this: https://github.com/ultralytics/yolov5/issues/2973

Remove --optimize during export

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