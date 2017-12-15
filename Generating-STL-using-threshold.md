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

To generate an surface mesh it is necessary to segment the image. The segmentation is done using a **coloured mask**. In the image above the mask is show as the green regions overlaid the DICOM image. By default InVesalius starts with a mask set to segment bones. In InVesalius there are a couple of segmentation tools. In this tutorial we will use [thresholding](https://en.wikipedia.org/wiki/Thresholding_(image_processing)). In the image bellow the thresholding tools is highlighted:

![InVesalius thresholding](figures/generating_stl_from_dicom/threshold_tools.png)

InVesalius has some thresholding presets (suitable to medical tomography):

![presets](figures/generating_stl_from_dicom/threshold_presets.png)

After you select one of those thresholding presets the mask will change according to the thresholding values. The image bellow shows the mask set to **muscle tissue (adult)** preset:

![muscle preset](figures/generating_stl_from_dicom/muscle_thresholding.png)

You can also set a custom thresholding by **enter the thresholding values** or dragging the thresholding handles:

![custom threshold](figures/generating_stl_from_dicom/custom_threshold.png)

After the segmentation, click on the **create surface** to create a surface:

![Create surface](figures/generating_stl_from_dicom/create_surface.png)

InVesalius will create a surface. The surface will be show in the lower-right sub-window. The image bellow shows a surface created by setting the thresholding to **Bone**:

![Bone surface](figures/generating_stl_from_dicom/bone_surface.png)


Now it is possible to export the generated surface to a **STL** file. To do that go to **4. Export data** the click on **Export 3D surface...**:

![Export STL](figures/generating_stl_from_dicom/export_stl.png)

Then save to STL file:

![Save STL](figures/generating_stl_from_dicom/save_stl.png)
