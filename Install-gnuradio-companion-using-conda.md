# Install gnuradio-companion using conda

For the detail installation process visit [this](https://wiki.gnuradio.org/index.php/CondaInstall). But, in this page will resume all the step to install **gnuradio-companion** using **conda** in Linux.

1. download **radioconda** using terminal by command : ```wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh```
2. make the script executable : ```chmod +x Miniforge3-Linux-x86_64.sh && ./Miniforge3-Linux-x86_64.sh```, after installation success activate **conda** with command ```conda activate```
3. install mamba in conda : ```conda install mamba```
4. install python in conda : ```conda install python```
5. create environment for gnuradio : ```conda create -n gnuradio``` 
6. activate environment gnuradio :  ```conda activate gnuradio```
7. ensure that the environment is set up to look for packages from [conda-forge](https://conda-forge.org/) : ```conda config --env --add channels conda-forge && conda config --env --set channel_priority strict```
8. install gnuradio ```conda install gnuradio```
9. to run gnuradio-companion just type in terminal ```gnuradio-companion```

while try run the .grc, if you got the error because **gr-osmosdr** not found, we must compile it manually. here's the step:
1. open terminal then run : ```conda activate gnuradio && conda install gnuradio-build-deps && conda activate $CONDA_DEFAULT_ENV```
2. clone github gr-osmosdr : ```git clone https://github.com/osmocom/gr-osmosdr.git```
3. compile gr-osmosdr : 
```$ cd gr-osmosdr
$ mkdir build
$ cd build
$ cmake -G Ninja -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX -DCMAKE_PREFIX_PATH=$CONDA_PREFIX -DLIB_SUFFIX="" ..
$ cmake --build .
$ cmake --build . --target install
```
4. reload the gnuradio module, or re-run gnuradio-companion : ```conda activate gnuradio && gnuradio-companion```