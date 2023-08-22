# Install Ubuntu WSL2 22.04.2 LTS

## On powershell:

1. Enable WSL for linux
`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

2.  Enable virtual machine feature
`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`

3. Download the kernel update
`https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi`

4. Set WSL2 22.04 as default
`wsl --set-default-version 2`

5. Get Ubuntu 22.04.2 LTS [here](https://apps.microsoft.com/store/detail/ubuntu-22042-lts/9PN20MSR04DW)

6. Install libraries

`apt-get install build-essential`
`apt-get install gfortran`
`apt-get install fort77`
`apt-get install libreadline-dev`
`apt-get install xorg-dev`
`apt-get install liblzma-dev libblas-dev`
`apt-get install gcc-multilib`
`apt-get install libbz2-dev`
`apt-get install libpcre2-dev`
`apt-get install libcurl4-openssl-dev`
`apt-get install librsvg2-dev`
`apt install default-jdk`
`apt install libssl-dev`
`apt install libudunits2-dev`
`apt install libharfbuzz-dev`
`apt install libfribidi-dev`
`apt install libtiff-dev`
`apt-get install gdal-bin`
`apt-get install libgdal-dev`
`apt install nodejs`
`apt install npm`

# Install R 4.1.2 on WSL2 

1. Download source: [here](https://cloud.r-project.org/src/base/R-4/R-4.1.2.tar.gz)

2. `cd Downloads`

2. Untar `tar -xvzf R-4.1.2.tar.gz`

3. find R `cd R-4.1.2`

4. As root `sudo su`

5. Validate configuration `./configure`

6. on WSL2 `make` `make install`

7. Omicsplayground, `source("dev/requirements.R")` and `devtools::install_github("bigomics/bigdash")`

