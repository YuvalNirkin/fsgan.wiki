First make sure you have all the latest version models in **_fsgan/weights_** directory. Fill out [this form](https://docs.google.com/forms/d/e/1FAIpQLScyyNWoFvyaxxfyaPLnCIAxXgdxLEMwR9Sayjh3JpWseuYlOA/viewform?usp=sf_link), place **_download_fsgan_models.py_** in the root directory of the fsgan repository, and run:
```Bash
python download_fsgan_models.py
```

### Simple usage
The swap inference script can be called using the following template:
```Bash
python swap.py SOURCE -t TARGET -o OUTPUT [FLAGS]
```

For **_best quality_** follow this example:
```Bash
# From FSGAN's root directory
python fsgan/inference/swap.py docs/examples/shinzo_abe.mp4 -t docs/examples/conan_obrien.mp4 -o . --finetune --finetune_save --seg_remove_mouth
```
![Example](media/swap_v0.gif)  
**_finetune:_** enable an initial finetuning stage of the reenactment generator  
**_finetune_save:_** save the finetuning weights to the cache directory  
**_seg_remove_mouth:_** remove the inner part of the mouth from the segmentation mask

For **_best performance_** follow this example:
```
# From FSGAN's root directory
python fsgan/inference/swap.py docs/examples/shinzo_abe.mp4 -t docs/examples/conan obrien.mp4 -o . --seg_remove_mouth
```

### Additional output options
Output cropped video:
```Bash
# From FSGAN's root directory
python swap.py docs/examples/shinzo_abe.mp4 -t docs/examples/conan_obrien.mp4 -o . --output_crop -f -fs -srm
```
![Example](media/swap_cropped.gif)  

Output cropped video with together with the queried source frames from the appearance map and the target frame:
```Bash
# From FSGAN's root directory
python fsgan/inference/swap.py docs/examples/shinzo_abe.mp4 -t docs/examples/conan_obrien.mp4 -o . --verbose 1 -f -fs -srm
```
![Example](media/swap_v1.gif)  
First three columns are the queried source frames, the 4th column is the result, and the last column is the target frame.

Output all available information including intermediate stages (useful for debugging):
```Bash
# From FSGAN's root directory
python fsgan/inference/swap.py docs/examples/shinzo_abe.mp4 -t docs/examples/conan_obrien.mp4 -o . --verbose 2 -f -fs -srm
```
![Example](media/swap_v2.gif)
Left: the appearance map. The green dots represent the source views (after filtering close views),
the blue lines represent the the Delaunay triangulation, the yellow dots represent the current queried views,
and the red X represent the current target pose. Right: The first column is the same as the above output. The
second column includes: reenactment result after barycentric coordinates interpolation, completion result,
the completed face transferred onto the target image, soft mask used for combining the blending result with the
target frame, and finally the target segmentation. 