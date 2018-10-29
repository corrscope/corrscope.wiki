* OS: linux kubuntu
* lscpu: Intel(R) Co1. re(TM) i5-6200U CPU @ 2.30GHz
* CPU max MHz:         2800.0000
* file: sd3-winter

##  Make stereo waves mmaped, only flatten when indexing
> https://github.com/nyanpasu64/ovgenpy/pull/21

precalculate division:
- ???

before:
- 388fps trigger
- 216fps render
- 133MB

after:
- 219fps trigger
- 183fps render
- 55-59MB

np.sum / stereo_chan:
- 258fps trigger

[...,0] + [...,1] ,/ 2
- 305fps trigger

cython
- ???

##  Edge Postprocessing
> https://github.com/nyanpasu64/ovgenpy/issues/54

CPU MHz:             2700.170

- master=3e2577c3908fca07767bf3938e00f46de9def388
    - FPS = 361.39417374896743
- after (no post)
	- FPS = 294.2563487779912
- after (post)
    - FPS = 292.295143392119
- oof