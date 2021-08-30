## 1. Preperations
Before starting you need to chose the resources the program should work with. The project contains already some examples, so if you want to try it first you can skip this step and revisit it later.
### Picking a target picture
There are no limitations when picking a target picture, but there are some suggestions about which pictures usually result in a better recognizable image:
* Faces (human or animal) or parts of them(e.g an eye) are in most cases better recognizable than other pictures
* Pictures with fewer components are better in most cases so try to chose a cat before a gray background over a crowd of people or a patch of grass.
* The program mostly cares about differences in brightness. Therefore a person with green clothes could merge with a red background. Most of these cases should be solved with the integrated histogram matching, but try to chose picture where the individual components differ in brightness.

### Getting the (wood-)textures
TL;DR:
* Scann the material and get the DPI of it.
* Mark unwanted parts of the image black.

Why is the wood in the heading in parenthesis, you ask? While this project was focused on using wood, other materials like pictures, colored paper or newspaper can also result in an interesting collages. But whatever material you choose, you need to turn it into a digital image. For this, scanning it with a scanner should be your first choice. It gives you an evenly exposed image and can calculate the exact size of your wood by using the DPI and image size. For pieces that are to big for a regular scanner, cutting it into smaller pieces is probably the best choice. 
Whatever method you choose, get the DPI of the picture, because it will be needed later.

If your texture contains parts that you don't want in your end result, take an image editing tool of your choice and paint these parts black(Hex color 0x000000). Every thing in this color will be excluded from the search process.

## 2. Setup configuration
## 3. Compile and run
### Requirements
(Skip this step if you use the already compiled binary and head to **Running the program**)

Compiling the project requires:
* GCC / G++
* CMAKE
* Boost
* OpenCV

For installing it on Ubuntu you can use the following command in the terminal:

    sudo apt update && sudo apt install \
    build-essential \
    cmake \
    libboost-dev \
    libopencv-dev \

### Compiling (on Ubuntu)
(Skip this step if you use the already compiled binary and head to **Running the program**)

To compile it with CMAKE, run these commands in the root directory of the project:

    mkdir build
    cd build
    cmake ..
    make

### Running the program
After compiling it (or you use the compiled binary in the bin directory of the project) you can run the program with:

    ./PictureToWood <config path> <pattern path>
or

    ./PictureToWood_x64 <config path> <pattern path>
The config path is required for the program to run, the pattern path can also be defined in the config file. 
## 4. Print and production tips
### Adjust DPI
OpenCV will save the cut masks always as a 96 DPI image, even if you set the DPI in the config file to a different value. The mask will be generated with the DPI you specified but you need to change the DPI value manually. 

Example(with Paint.net):
The cut mask resolution was set to 300 DPI in the config file.
* Open  the image with Paint.net
* Go to "Image->Resize" or press CTRL+R
* Go to "Resolution" and set the unit to "pixel/inch"
* Replace the number in the resolution field with 300
* save the picture (not all file formats will support dpi)
### Printing it in real size
Your assembly map may be bigger than the maximum page size you can print. In this case you can use Paint to print your image over multiple pages:
* Open the image in Paint
* Go to "File->Print->Page Setup"
* Under **Scaling**, select the Point **To 100%**
* Click OK
* Print the image from Paint, and make sure to select “All Pages”
### Applying the mask
If you have a hard time to align your cut mask on your wood, think about drilling little holes in 3 corners of the wood and paint them black in your scanned image. The black masks will also be printed on your cut mask, so you can align the printed marks with holes you drilled.

If you want to apply the mask to the backside of your wood, set one of the flipping option in the config file on true. If you flip it make sure you flip your wood in the right way, flipping left-to-right(vertical) is different from flipping up-to-down(horizontal). If used holes for aligning you can use the to make sure your mask is in the right orientation after flipping.

### Cutting
While cutting make sure you are cutting away only the black border of each piece. Everything white on the inside of the border is part of your piece so try to cut nothimg from it. The line pointing from a corner to the inside of your is a orientation marker for assembling the pieces so leave this line out while cutting. 

### Assembly
For assembling the parts you can print out the assembly map, like described in **Printing it in real size**. The you can just put your pieces on the corresponding field of your map. Make sure the lines pointing to the inside of your piece match the line on the map to achieve the right rotation of your piece. 