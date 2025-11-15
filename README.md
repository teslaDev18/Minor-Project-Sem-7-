## Main Dependencies
+ Ubuntu 20.04
+ CUDA Version: 11.3
+ PyTorch 1.11
+ python 3.8.6
+ **note** The optimal hyperparameter ($\gamma$) for ARL may vary with the dependencies. If your equipment and software are different, you may need to adjust the hyperparameters accordingly.
+ **note** PyTorch 2.0 and the late version may lead to significant performance decline. The reason is unclear.


## Usage
### Data Preparation
Download Dataset：
[CREMA-D](https://pan.baidu.com/s/11ISqU53QK7MY3E8P2qXEyw?pwd=4isj), [Kinetics-Sounds](https://pan.baidu.com/s/1E9E7h1s5NfPYFXLa1INUJQ?pwd=rcts)，[AVE](https://pan.baidu.com/s/1xRlJHzhI1Upc01UJGGccsQ?pwd=62wh).
Here we provide the processed dataset directly. 

The original dataset can be seen in the following links,
[CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D),
[Kinetics-Sounds](https://github.com/cvdfoundation/kinetics-dataset).
[VGGSound](https://www.robots.ox.ac.uk/~vgg/data/vggsound/),

 And you need to process the dataset following the instruction below.

### Pre-processing

For CREMA-D and VGGSound dataset, we provide code to pre-process videos into RGB frames and audio wav files in the directory ```dataset/data/```.

#### CREMA-D 

As the original CREMA-D dataset has provided the original audio and video files, we simply extract the video frames by running the code:

```python dataset/data/CREMAD/video_preprecessing.py```

Note that, the relevant path/dir should be changed according your own env.  

## Data path

you should move the download dataset into the folder *train_test_data*, or make a soft link in this floder.



