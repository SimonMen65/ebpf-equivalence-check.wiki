# Checking equivalence of eBPF programs
In this wiki, we provide some information on how to run the set of tools needed to check the equivalence of two eBPF programs.
Note that the equivalence check program needs to run in Linux OS, MacOS and Windows are not supported yet.

# Wrapper script with Seb Docker image
## 1. Download the `pix-klee` docker image
To simplify the process we provide a Docker container already built with all the code necessary to run the PIX-KLEE tool.
You can get the Docker with the following command:

```console
sudo docker pull sebymiano/pix-klee:latest
sudo docker run -it sebymiano/pix-klee:latest
```

## 2. Compile the `equivalence-check` script.
First clone the repo to a local dir

```console
git clone https://github.com/SimonMen65/ebpf-equivalence-check.git --recurse-submodules
cd ebpf-equivalence-check/bpf-equivalence-check
sudo ./install-deps.sh
```
if error occurred when running `sudo apt install linux-headers-xx` if using Linux on Windows (WSL) or Virtual Machine with Cloud Providers (AWS, Azure and others). 
Please run 

```console
uname -r
```
to get your kernel version (and release)

An example version release from WSL could be:
```
5.15.x-WSL2-Microsoft
```

simply install a generic package with 

```console
sudo apt install linux-headers-5.15.0-100-generic
```

Then compile the equivalence check program with
```console
cd bpf-equivalence-check/src
make
```

## 3. Set-up Python Environment and Run the wrapper script
```console
sudo apt install python3 python3-pip
sudo pip3 install jycm tqdm docker
```

```console
cd scripts
sudo python3 equivalence-checker.py -h
```

If it prints out as following:
```
usage: equivalence-checker.py [-h] [--docker-image DOCKER_IMAGE] [-b EQUIVALENCE_BIN] [-o OUTPUT_DIR] PROG_A_FOLDER PROG_B_FOLDER
...
...
```

Congratulations! You have the environment settled successfully!

You can now specify the folder of the first and second BPF program you want to check the equivalence for. 
**Note**: The folder should have a structure similar to the one of the other programs, otherwise the tool will not work.

For instance, you can check the equivalence of the `fw` program using the following command and save the results on the `test` folder:
```console
sudo python3 equivalence-checker.py ../ebpf-nfs/fw/ ../ebpf-nfs/fw/ -b ../bpf-equivalence-check/src/equivalence_check -o test
```

This will run the `docker` container, and the `equivalence_check` to get the difference between the generated test cases.



