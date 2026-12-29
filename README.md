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



Before the application of machine learning, the determined target area must be selected. To get the regional target area, the proposed method is used alongside the available feature of Roboflow. However, the proposed method is flowed on the count that the method does not involve profesionals. 
Roboflow (https://roboflow.com/)

For an example: this is the result of image segmentation of the proposed dataset. 
<img width="1585" height="674" alt="image" src="https://github.com/user-attachments/assets/803acd3a-a247-4d84-b0da-6a17075e5fef" />





