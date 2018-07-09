**Introduction**  
Unlike audio samples frames samples are not scalar, rather frames are vectors of shapekeys. Frame samples are similar to RGB Pixels in PixelRNN networks. RGB pixel is a vector of Red, Green and Blue values. 

**Shape key sampling**   



In [PixelRNN](https://arxiv.org/pdf/1601.06759.pdf), generation of each pixel is conditioned on all previous pixels. This conditioning is extended to channels of the pixels. Red channel is conditioned on all previous pixels, Green channel is conditioned on all previous pixels and Red channels and Blue channels are conditioned on all previous pixels,Red Channels and Green channel.

If we use indexes for color channels(assign 1 to R index, 2 to G index and 3 to B index), the joint probability p(x) now can be written as  

![f1]  , Where N is total number of pixel in image.

This type of joint probability can be applied to shape key sampling. Now the above joint probability can be rewritten for shape key sampling as  

![f2]  , Where N is number of samples, S is number of shape keys in single frame, ![f3] is ![f4] frame and ![f5] is ![f6] shape key of ![f3] frame.

In [Wavenet](https://arxiv.org/pdf/1609.03499.pdf) the authors stated generating  with softmax distribution tends to work better than some of previous modeling, such as mixture density network or mixture of conditional Gaussian scale mixtures. To deal with softmax distribution this approach models each shape key values of each frame to softmax probability distribution of 11 classes. The probability values are calculated method explained [here](https://docs.google.com/document/u/1/d/1z29ABXsvclBBJi7Q8svldnc5gvj2NizKad0i3mHDuds/edit#heading=h.feewanqvxxyv).

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=p(x)=\prod_{i=1}^{N}\prod_{j=1}^{3}(x_{i,j}|x_{<i},x_{i,<j})
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=p(x)=\prod_{i=1}^{N}\prod_{j=1}^{S}(x_{i,j}|x_{<i},x_{i,<j})
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=x_{i}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=i^{th}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=x_{i,j}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=j^{th}