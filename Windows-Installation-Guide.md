## Dependencies
Install all of the following:
- [Latest NVIDIA driver](https://www.nvidia.com/Download/index.aspx)
- [CUDA Toolkit](https://developer.nvidia.com/cuda-10.1-download-archive-base?target_os=Windows&target_arch=x86_64)
- Python distribution like [Anaconda](https://www.anaconda.com/distribution/)
- [Git client](https://github.com/git-for-windows/git/releases/download/v2.26.2.windows.1/Git-2.26.2-64-bit.exe)

### FFmpeg
- Download and extract the [FFmpeg binaries](https://ffmpeg.zeranoe.com/builds/win64/static/ffmpeg-20200422-2e38c63-win64-static.zip)
- Download and extract the [OpenH264 library](http://ciscobinary.openh264.org/openh264-1.8.0-win64.dll.bz2)
to the "bin" directory under the FFmpeg root directory.
- Add the FFmpeg "bin" directory to Windows path:

![Example](media/windows_path.jpg)

## Python packages
```Bash
conda install pytorch torchvision cudatoolkit=10.1 -c pytorch -y
conda install -c conda-forge yacs -y
pip install opencv-python ffmpeg-python
```

v1 only:
```Bash
conda install -c 1adrianb face_alignment
```

Training only:
```Bash
pip install tensorflow tensorboardX
```

## FSGAN
Suggested directory structure
```Bash
mkdir -p C:\data
mkdir -p C:\data\dev\projects
mkdir -p C:\data\datasets
mkdir -p C:\data\output
```

Clone repositories
```shell script
cd C:\data\dev\projects   # Or any other path
git clone https://github.com/YuvalNirkin/face_detection_dsfd
git clone https://github.com/YuvalNirkin/fsgan
```

Add the projects directory to Python path:

![Example](media/pythonpath.jpg)