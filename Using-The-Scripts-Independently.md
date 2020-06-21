### How To Use The Scripts Without Using The Program

If you don't want to use the program, you can use the scripts by themselves, this does mean running them in the Command Prompt.

To use the ply_extract.py just drag and drop the .ply on top of the script and it will export the .ply into the folder you ran it.

To use the ghg_repack.py you need to run the Command Prompt or the Window Shell. Just open these windows into the folder you're running the script out of and type either:

To mesh import: `python ghg_repack.py parts_swap <ghg.GHG> <Model Number> <Model Prefix>`
To texture swap `python ghg_repack.py dds_swap <ghg.GHG> <dds.DDS> <Texture Number>` (BROKEN)

And that's it. Using the scripts are a bit more cumbersome than the modding program, but if you don't trust the program, you can run the python scripts instead.