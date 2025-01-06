
![screenshot174](https://github.com/user-attachments/assets/3f956cae-24de-4440-ab54-d3755cb3bfb0)

## This workflow is only for areas in the US, and creates 1x1 degree lat - long tiles at 10m/px
If you have not completed [Developer Set‐up](https://github.com/RSS-Reborn/MTEv2/wiki/Developer-Set%E2%80%90up), do that first

At this point you should have all packages installed, and a directory created with the script inside that you want to work in.

---
### Downloading Heightmap Data:
![image](https://github.com/user-attachments/assets/11e94686-b2cd-4902-b801-013dbcef54ea)

To gather heightmap data we're going to use https://apps.nationalmap.gov/downloader/.

You may have to create an account to download the tiles.

Select the area of interest, select `Elevation Products (3DEP)` and search products, find the tile you want to download and hit `Download Link (TIF)`

Place this tif file inside of the same folder as the script.

![image](https://github.com/user-attachments/assets/31e4c935-fd1d-4b84-b647-cf418b75e655)

Inside of the `_workflow.py`, replace the bottom command with `workflows.NGP_3DEP("HEIGHTMAP", "MY_MODPATH")`

where HEIGHTMAP is the heightmap name, and MY_MODPATH is the path to your textures folder.

For my example this is:
`workflows.NGP_3DEP("USGS_13_n27w100_20240925.tif", "Sol-Addons/PluginData/03_Earth/Tiles")`


### Downloading Colormap Data:

![image](https://github.com/user-attachments/assets/5412c3aa-ab6e-451c-8da1-3b3853c241d9)

To gather colormap data we're going to be using SASPlanet.

To start, I highly advise pressing 
![image](https://github.com/user-attachments/assets/2fc8e3bf-641f-4a37-adff-2225369bd8b8)
on the top bar and pressing z15. A grid should appear, this will disappear as we start to download our imagery.

I also suggest you press View > Lat/Long Grid > 1°


On the top bar press the 
![image](https://github.com/user-attachments/assets/3fbcb48f-8b8b-4880-b3d6-a83b13c25bd3) down arrow and select by coordinate, then press the button

![image](https://github.com/user-attachments/assets/9c94b28b-0562-497c-b45b-e2a1288ee041)

For this example I'm using `USGS_13_n27w100_20240925`. The coordinates listed in the 3DEP images are the upper left corner, meaning the first Lat should just be the same, and the first Long should be the same.

The second lat will be the lat -1, so N26 in this case, and the second long will be the long -1, or 99 in this case. Press apply.

![image](https://github.com/user-attachments/assets/33d539ae-95d1-4e7b-831a-d1718326496c)

Zooming in should yield something similar to this.

In the selection manager, go to the download section, on the left press 15. I personally check `Close download window once finish` but this is personal preference. Press start.


After the window disappears, hit the green selection button again, and press apply.

Go to the stitch section, select GeoTIFF as the output format, input the path to your work directory into the save to box, the colormap name **must** be the coords followed by _color.tif

For `USGS_13_n27w100_20240925` -> n27w100_color.tif``

Select which mapping service you'd like to use, I traditionally use Google - Satellite, select Zoom: 15, Press Start.

![image](https://github.com/user-attachments/assets/937de241-cf57-4ed1-ad55-dd3dbd863eb3)


Your working directory should now look like this 
![image](https://github.com/user-attachments/assets/56563cc6-66e7-4d80-a0b2-0a66e20f8d87)

Open a terminal and use `python _workflow.py` and the script should start.

You should be left with:

![image](https://github.com/user-attachments/assets/7d7e344a-e38e-4f00-b26a-24f06a58f9fd)

---
### Moving to KSP

The text file the script generates is not recognized by KSP itself, but can simply be put in a module manager patch.

The raw output from the script:
```
BoundedDecal
{
	heightMap = Sol-Addons/PluginData/03_Earth/Tiles/n27w100_Height.dds
	colorMap  = Sol-Addons/PluginData/03_Earth/Tiles/n27w100_Color.dds
	offset = 42.361211566338596
	deformity = 1478.4522392614633
	maxLong = -99
	minLong = -100
	maxLat = 27
	minLat = 26
	order = 21
}
```

To turn this into a module manager patch we can wrap our `BoundedDecal` in:
```
@Kopernicus:AFTER[RealSolarSystem]
{
    @Body[Earth]
    {
        @PQS
        {
            @Mods
            {
                // PQS Mods go here
            }
        }
    }
}
```

Giving us the final form
```
@Kopernicus:AFTER[RealSolarSystem]
{
    @Body[Earth]
    {
        @PQS
        {
            @Mods
            {
                BoundedDecal
                {
	                heightMap = Sol-Addons/PluginData/03_Earth/Tiles/n27w100_Height.dds
	                colorMap  = Sol-Addons/PluginData/03_Earth/Tiles/n27w100_Color.dds
	                offset = 42.361211566338596
	                deformity = 1478.4522392614633
	                maxLong = -99
	                minLong = -100
	                maxLat = 27
	                minLat = 26
	                order = 21
                }
            }
        }
    }
}
```

After placing our .DDS textures at the specified locations, the game should load our tiles properly.