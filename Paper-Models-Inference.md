First make sure you have all the latest version models in **_fsgan/weights_** directory. Fill out [this form](https://docs.google.com/forms/d/e/1FAIpQLScyyNWoFvyaxxfyaPLnCIAxXgdxLEMwR9Sayjh3JpWseuYlOA/viewform?usp=sf_link), place **_download_fsgan_models.py_** in the root directory of the fsgan repository, and run:
```Bash
python download_fsgan_models.py
```

Checkout the v1 branch:
```Bash
git checkout v1
```

### Video to Video Face Swapping
Single source and target:
```Bash
python face_swap_video2video.py ../docs/examples/shinzo_abe.mp4 -t ../docs/examples/conan_obrien.mp4 -o .
```

**Batch version**  
All possible pairs in a directory:
```Bash
python face_swap_video2video_batch.py <input directory> -o <output directory>
```
Source and target directories:
```Bash
python face_swap_video2video_batch.py <source directory> <target directory> -o <output directory>
```
Root directory and a pairs list file containing two relative paths to videos in each row:
```Bash
python face_swap_video2video_batch.py <root directory> <pairs list file> -o <output directory>
```

- Set **_--verbose_** to 1 to generate the ablation figure or set **_--verbose_** to 2 to output the complete debug information.
- Set **_--output_crop_** to output cropped frames around the head.
- Set **_--reverse_output_** to reverse the output name to be \<target>_\<source>.

### Image to Video Face Swapping
```Bash
python face_swap_image2video.py <source image> -t <target video> -o <output directory>
```

### Video to Images Face Swapping
```Bash
python face_swap_video2images.py <source video> -t <target images directory> -o <output directory>
```

### Images to Images Face Swapping
```Bash
python face_swap_images2images.py <source images directory> -t <target images directory> -o <output directory>
```

### Image to Video Reenactment (Pose and Expression)
Simple version (used to generate the qualitative face reenactment figures):
```Bash
python reenactment.py <source image> -t <target video> -o <output directory>
```

Recurrent version (used to generate the reenactment limitations figure):
```Bash
python reenactment_stepwise.py <source image> -t <target video> -o <output directory>
```

### Video to Video Reenactment (Expression Only)
Single source and target:
```Bash
python expression_reenactment_video2video.py <source video> -t <target video> -o <output directory>
```

**Batch version**  
All possible pairs in a directory:
```Bash
python expression_reenactment_video2video_batch.py <input directory> -o <output directory>
```
Source and target directories:
```Bash
python expression_reenactment_video2video_batch.py <source directory> <target directory> -o <output directory>
```
Root directory and a pairs list file containing two relative paths to videos in each row:
```Bash
python expression_reenactment_video2video_batch.py <root directory> <pairs list file> -o <output directory>
```