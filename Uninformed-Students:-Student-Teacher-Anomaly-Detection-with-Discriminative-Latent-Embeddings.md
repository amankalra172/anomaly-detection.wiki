Paper link: https://arxiv.org/abs/1911.02357



Idea: a powerful student-teacher framework for the challenging problem of unsupervised anomaly detection and pixel-precise anomaly segmentation in high- 
      resolution images. Student networks are trained to regress the output of a descriptive teacher network that was pretrained on a large dataset of 
      patches from natural images.


Goal:  Given a training dataset D = {I1,I2, . . . ,IN } of anomaly-free images, our goal is to create an ensemble of student networks Si that can later 
       detect anomalies in test images J. This means that they can assign a score to each pixel indicating how much it deviates from the training data 
       manifold. 


Process: The student models are trained against regression targets obtained from a descriptive teacher network T pretrained on a large dataset of natural 
         images. After the training, anomaly scores can be derived for each image pixel from the students’ regression error and predictive variance. 
         Student networks fail to correctly predict descriptors in anomalous regions since they have not observed them during thee training. this leads 
         to increase in regression error and predictive variance.

