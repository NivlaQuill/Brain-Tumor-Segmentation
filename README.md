<h1> Multiple method of tumor segmentaation and pipelines </h1>

Elaboration:
Regularly, the method of tumor segmentation applies deep learning method. Such as YOLO, CNN, and etc. 
However, the current method applies different methods, such as:
  - start --> 
      Applies the determined preprocessing -->
      Applied K-Means to the resulting image--> 
      Use Otsu for segmentation --> 
      End
  - Start --> 
      Applies the determined preprocessing  --> 
      Applies K-Means to the Resulting Image --> 
      Applies Yolo for Segmentation --> 
      End
  - Start -->
      Applies the determined preprocessing -->
      Use YOLO Segmentation -->
      END
    
For reference, there are several articles that we use:
- An Efficient Method for Brain Image Preprocessing with Anisotropic Diffusion Filter & Tumor Segmentation - ScienceDirect 
  (https://www.sciencedirect.com/science/article/pii/S0030402622007896)
- Contrast-limited adaptive histogram equalization: speed and effectiveness | IEEE Conference Publication | IEEE Xplore
  (https://ieeexplore.ieee.org/document/109340)
- MRI Brain Tumour Segmentation Using Hybrid Clustering and Classification by Back Propagation Algorithm - PMC
  (https://pmc.ncbi.nlm.nih.gov/articles/PMC6318394/)

Dataset Reference:
- Brain MRI Images for Brain Tumor Detection 
  (https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection)

For example, these are three images of health brain scan

<img width="225" height="225" alt="1 no" src="https://github.com/user-attachments/assets/2e520f06-e364-4e7d-84f0-5541cc2cbd94" />
<img width="225" height="225" alt="21 no" src="https://github.com/user-attachments/assets/0a6fb9e9-e4bd-4f9a-ae1f-06d47d758aa6" />
<img width="225" height="225" alt="18 no" src="https://github.com/user-attachments/assets/123f01a5-4f4a-45bb-8348-d3a35d75304e" />

On the other hand, the last three images are brain scan of patient with brain tumor

<img width="225" height="225" alt="Y36" src="https://github.com/user-attachments/assets/d38f2171-cc5c-4e3d-9f22-5677a2d3c06e" />
<img width="225" height="225" alt="Y45" src="https://github.com/user-attachments/assets/182b7511-b03a-4226-ac41-81188e3de49d" />
<img width="225" height="225" alt="Y37" src="https://github.com/user-attachments/assets/8b6ce446-4267-45f4-b367-7ed3aa21f8d5" />

<h2> Code Explanation -- Baseline </h2>
The current code snipped shows the main function to start the code. 
<img width="998" height="387" alt="image" src="https://github.com/user-attachments/assets/f5f6e7fb-e90d-4346-8bee-52542ff5395a" />
The function contains five parameters, such as:

*  InputFolder: the directory of the function
*  OutputFolder: the output directory for the segmented test file
*  iterVal: the amount of iteration required for the k-means
*  included_custom_preprocessing: (set by default to false) set true to use OSU and CLAHE.

First, in Segment Image, we split the image into grey image, and only the red layer shall be selected. Thereafter, the process image is fitted with the and then clustered. 
After that, otsu was applied to devide the result into two separate, either black or white. 
<img width="937" height="615" alt="image" src="https://github.com/user-attachments/assets/f3c8494b-9952-4dbb-8583-a8fb5dd1070a" />

The result of this algorithm can be seen in this: The first two are MRI scans of two brains with tumor, whilst the last one is a health brain. The split were imprecise, and other brain matter were also labled as tumors


<img width="300" height="380" alt="Y15_jpg rf dDdxdaRkqoYhQN6co1KD" src="https://github.com/user-attachments/assets/a3a8b00b-38d4-4ac8-96d0-1668ab126122" />
<img width="300" height="300" alt="Y14_jpg rf YzIPAul4eWutTMcxpVLF" src="https://github.com/user-attachments/assets/2620680a-47c8-4da9-8009-db0068eafad5" />
<img width="300" height="300" alt="20 no_jpg rf nUUnD2RnMIRC6p3FeoNM" src="https://github.com/user-attachments/assets/872c464d-204c-43a8-983b-711d5cbe7c17" />

The hyperparameters was increase (k means and iteration) to 10 and 100. 

<img width="272" height="331" alt="Y243_JPG rf kbQOQsBSXj3UPn6iUPIe_k_10_iter_100_cus-pros_False" src="https://github.com/user-attachments/assets/85f387f6-aac5-4a5e-9224-65cc56acf5dd" />
<img width="272" height="331" alt="Y243_JPG rf kbQOQsBSXj3UPn6iUPIe" src="https://github.com/user-attachments/assets/bc6b06d0-2b71-4926-b310-4da97648f145" />
</br>
<img width="200" height="253" alt="Y106_jpg rf UrIM0PBR9l1HYptQ3Fsu_k_10_iter_100_cus-pros_False" src="https://github.com/user-attachments/assets/f0f4267c-ebd5-4729-82fc-4ee7e9bb140e" />
<img width="200" height="253" alt="Y106_jpg rf UrIM0PBR9l1HYptQ3Fsu" src="https://github.com/user-attachments/assets/343a7dfb-2ed9-48de-8e47-9b0cf299020a" />
</br>
<img width="228" height="221" alt="36 no_jpg rf iUQVhB75kT2HQWI4rxFr_k_10_iter_100_cus-pros_False" src="https://github.com/user-attachments/assets/98961649-0718-4517-a9ed-6d4ba3a2723d" />
<img width="228" height="221" alt="36 no_jpg rf iUQVhB75kT2HQWI4rxFr" src="https://github.com/user-attachments/assets/7cab746a-135a-4cbc-b1c9-6aabf5d01bd9" />



Before the application of machine learning, the determined target area must be selected. To get the regional target area, the proposed method is used alongside the available feature of Roboflow. However, the proposed method is flowed on the count that the method does not involve profesionals. 
Roboflow (https://roboflow.com/)

For an example: this is the result of image segmentation of the proposed dataset. 
<img width="1585" height="674" alt="image" src="https://github.com/user-attachments/assets/803acd3a-a247-4d84-b0da-6a17075e5fef" />





