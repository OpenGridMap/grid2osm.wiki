# Setup the Development Environment
## Cloning the Repository Branches
Each branch should be cloned separately and the folder has to be renamed afterwards:

    cd workspace
    git clone -b GisApp https://github.com/OpenGridMap/grid2osm.git
    mv grid2osm GisApp
    git clone -b GisWeb https://github.com/OpenGridMap/grid2osm.git
    mv grid2osm GisWeb
    git clone -b GisApp https://github.com/OpenGridMap/grid2osm.git
    mv grid2osm GisWeb

## Setup IDEs
### GisWeb

System requirements:
* Eclipse
* Java
* Play Framework 1.2.7