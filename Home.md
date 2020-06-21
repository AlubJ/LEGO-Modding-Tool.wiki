### Welcome to the LEGO-Modding-Tool wiki!

This is just a quick start guide, the program isn't too difficult to get around so the documentation isn't going to be too long.

Before we start, this program will only work with LEGO Star Wars The Complete Saga, or maybe LEGO Star Wars The Original Trilogy, but The Complete Saga is more common so that's what this guide is based on.

***

### Mesh Importing
The program needs both scripts that come with the program in the same directory as the executable. The scripts can run independently from the program, but we'll get to that.

The first window to open is the "Mesh Import" window, this is where you can import meshes from .ply models into the .ghg models. This is based on the "older" way of mesh importing but there is no need for hex editing.

To do this start to finish you'll need [ExtractPCGHG](https://www.rockraidersunited.com/files/misc/extract-pc-ghg-tool-v10683534889-r245/). Just drag and drop the .ghg file on top of the executable in a folder somewhere and it will extract all of the models and textures from the .ghg file. You have to go through each model and find out which model number you want to replace. For example, Luke Skywalker (Jedi)'s hair model is model number 29.
![](https://i.imgur.com/0vzkOyT.gif)

Next, you import the model you want to replace into Blender (or any modeling software you may have) and flip the model on the x-axis by (for Blender) typing on the keyboard why the model is selecting "s x - 1", that will flip the model. You can then replace the model with your new one, by matching the rotation, scale, and position, and delete the original model. Then you want to edit the UV's of the model to be correct with the texture. And export the model to a .ply format with -z forward and y up.
![](https://i.imgur.com/LUg464m.gif)

Make sure that everything you need is in the same folder together, the .ply and the .ghg need to be in the same folder.

Open the modding tool and click "PLY Extract" and select the .ply file that you exported. After that click "Open GHG" and open the .ghg file that you want to replace the model with, and input the model number. Click "GO!" and the new .ghg will be outputted to the same folder you inputted it in. To find any errors, consult the output log.

NOTE: Make sure that none of the file names have spaces in. The .ply and .ghg should not have spaces in the file name, otherwise, it will break.
![](https://i.imgur.com/gd0Scow.gif)

To view the outputted .ghg file, use [Noesis](https://drive.google.com/file/d/1rIz4DjlPq-HdLFz91fPcx9w-wKk92y_Y/view).
![](https://i.imgur.com/IHBfuDY.gif)