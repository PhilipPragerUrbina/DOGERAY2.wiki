Dogeray 2.0 fittingly uses GLTF 2.0 for scene files. 

# Why GLTF?
GLTF was chosen mainly chosen for the amount of data it has. It not only carries model data(like obj) but it also contains PBR material data and textures too! GLTF is also a very popular and widespread file format and has some great libraries and places to download models(Sketchfab is great). Dogeray 2.0 uses [Tinygltf](https://github.com/syoyo/tinygltf) for file parsing. GLTF files also normally are triangulated on export. GLTF also has a node based layout, which can be useful for scene layout or possibly BVH.


# RTS
Dogeray no longer uses the old custom RTS file format in favor of GLTF so that it does not require users to convert all files through Blender. RTS support may be added in the future as a legacy option.
