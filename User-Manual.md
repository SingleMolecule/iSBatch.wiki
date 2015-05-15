## iSBatch User Manual

### iSBatch Installation

The installation process is the same either using ImageJ or Fiji. Along the text, both will be referred as ImageJ.

1 - Download the last version of [iSBatch](https://github.com/SingleMolecule/iSBatch/releases/download/v0.1-beta/ISBatch_.jar).

2 - Save it in your ImageJ Plugins folder (e.g. ...ImageJ/plugins/jar/).

3a - Start ImageJ and you should see a new menu (Plugins>Single Molecule Biophysics>iSBatch)

3b - If ImageJ is open, select on ImageJ panel Help>Refresh Menus

### Data Structure

iSBatch expects a specific folder structure to work. A Field of view - FoV (represented by the icon ![Field of View](https://github.com/SingleMolecule/iSBatch/blob/master/src/build/classes/icons/FieldOfView.png?raw=true) ) is a folder with images from a certain region in the microscope. All images taken from that area are from the same Field of View, irrespective to color or time in space.

A collection of Fields of View is called "Sample" ( ![Sample](https://github.com/SingleMolecule/iSBatch/blob/master/src/build/classes/icons/Sample.png?raw=true) ). You may thing of Samples like a collection of images acquired under the same conditions, e.g. laser intensity, exposure time;

A collection of Samples defines an Experiment (![Experiment](https://github.com/SingleMolecule/iSBatch/blob/master/src/build/classes/icons/Experiment.png?raw=true)). 

## Loading data



