First make sure you have all the latest version models in **_fsgan/weights_** directory. Fill out [this form](https://docs.google.com/forms/d/e/1FAIpQLScyyNWoFvyaxxfyaPLnCIAxXgdxLEMwR9Sayjh3JpWseuYlOA/viewform?usp=sf_link), place **_download_fsgan_models.py_** in the root directory of the fsgan repository, and run:
```Bash
python download_fsgan_models.py
```

### For best quality
```Bash
cd fsgan/inference
python swap.py ../docs/examples/shinzo_abe.mp4 -t ../docs/examples/conan_obrien.mp4 -o . --finetune --finetune_save --seg_remove_mouth
```
**_finetune:_** enable an initial finetuning stage of the reenactment generator  
**_finetune_save:_** save the finetuning weights to the cache directory  
**_seg_remove_mouth:_** remove the inner part of the mouth from the segmentation mask

### For best performance
```
python swap.py ../docs/examples/shinzo_abe.mp4 -t ../docs/examples/conan obrien.mp4 -o . --seg_remove_mouth
```