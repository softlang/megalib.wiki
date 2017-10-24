# Steps towards visual models

## Prerequisites
* Install Java 8 correctly.
* Clone this repository.

## CMDs
* This will give you visual models for every essential block in your megamodel. This means in the sample call below that not only the blocks in "CodeGeneration.megal" are processed, but others that exist in imported modules as well. The .dot files are written to "../visualizer/output/".

         cd models
         java -jar "../visualizer/visualizer.jar" -f "antlr/CodeGeneration.megal" -t dot