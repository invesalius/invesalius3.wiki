Go to **File->Import DICOM...**:

![Open DICOM](figures/generating_stl_from_dicom/open_dicom.png)

Select the dicom folder:

![Select DICOM folder](figures/generating_stl_from_dicom/select_folder.png)

InVesalius will show all the patients and its series found inside the selected folder. Select the patient you want:

![Select patient](figures/generating_stl_from_dicom/select_pacient.png)

Then select the serie:

![Select serie](figures/generating_stl_from_dicom/select_serie.png)

Click on **Import** to import:

![Click import](figures/generating_stl_from_dicom/click_import.png)

Then InVesalius will show the imported DICOM image in 3 orientations: Axial, Coronal and Sagital.

![InVesalius GUI](figures/generating_stl_from_dicom/inv_gui.png)

To generate an surface mesh it is necessary to segment the image. The segmentation is done using a **coloured mask**. In the image above the mask is show as the green regions overlaid the DICOM image. By default InVesalius starts with a mask set to segment bones. In InVesalius there are a couple of segmentation tools. In this tutorial we will use [thresholding](https://en.wikipedia.org/wiki/Thresholding_(image_processing)). The image bellow the thresholding tools is highlighted:

![InVesalius thresholding](figures/generating_stl_from_dicom/threshold_tools.png)
