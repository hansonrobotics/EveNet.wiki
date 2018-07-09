**Introduction**  
Unlike audio samples frames samples are not scalar, rather frames are vectors of shapekeys. Frame samples are similar to RGB Pixels in PixelRNN networks. RGB pixel is a vector of Red, Green and Blue values. 

**Shape key sampling**   



In [PixelRNN](https://arxiv.org/pdf/1601.06759.pdf), generation of each pixel is conditioned on all previous pixels. This conditioning is extended to channels of the pixels. Red channel is conditioned on all previous pixels, Green channel is conditioned on all previous pixels and Red channels and Blue channels are conditioned on all previous pixels,Red Channels and Green channel.

If we use indexes for color channels(assign 1 to R index, 2 to G index and 3 to B index), the joint probability p(x) now can be written as  

![f1]  , Where N is total number of pixel in image.

This type of joint probability can be applied to shape key sampling. Now the above joint probability can be rewritten for shape key sampling as  

![f2]  , Where N is total number of frames, S is number of shape keys.  

p(x) = i=1Sj=1Np(xi,j| x<i,xi,<j) where S is number of samples, N is number of shape keys in single frame, xi is ithframe and xi,jis jth shape key of ith frame.


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=p(x)=\prod_{i=1}^{N}\prod_{j=1}^{3}(x_{i,j}|x_{<i},x_{i,<j})
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=p(x)=\prod_{i=1}^{N}\prod_{j=1}^{S}(x_{i,j}|x_{<i},x_{i,<j})