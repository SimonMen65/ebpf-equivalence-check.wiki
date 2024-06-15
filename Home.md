# Checking equivalence of eBPF programs
In this wiki, we provide some information on how to run the set of tools needed to check the equivalence of two eBPF programs.
Note that the equivalence check program needs to run in Linux OS, MacOS and Windows are not supported yet.

# Wrapper script with Seb Docker image
## 1. Download the `pix-klee` docker image
To simplify the process we provide a Docker container already built with all the code necessary to run the PIX-KLEE tool.
You can get the Docker with the following command:

```console
sudo docker pull sebymiano/pix-klee:latest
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


