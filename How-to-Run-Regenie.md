# Installation
The 2 simplest ways to install regenie for use on your server are either through docker/podman (preferred), or conda. 

## Using Docker/Podman
1. Go to <https://github.com/rgcgithub/regenie/pkgs/container/regenie%2Fregenie> and copy the command to pull the most recent version, swap "podman" directly for docker if using podman
2. Sign into the server you want to use
3. Run the copied command - it's now installed

## Using Conda
1. Sign into the server you want to use
2. Ensure that you are able to use conda/mamba (if you don't have it installed, run `wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh` and `bash name_of_downloaded_file.sh` and follow instructions)
3. Close and reconnect your terminal
4. Run `mamba install -c bioconda regenie`

# Preparing your Data