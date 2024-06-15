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