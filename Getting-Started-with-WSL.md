# Apt packages to install

To utilize CUDA, you will need to have the cuda-toolkit dev tools.

```shell
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-3
```

For MPPI, these are required packages.

```shell
sudo apt install cmake
sudo apt install libeigen3-dev
sudo apt install libopencv-dev python3-opencv
sudo apt install libboost-dev
sudo apt install python3-pip
pip install numpy matplotlib Pillow
```

To get access to the Git Credential Manager on Windows. (This will only work if you have Github Desktop installed on windows)

```shell
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/libexec/git-core/git-credential-wincred.exe"
```