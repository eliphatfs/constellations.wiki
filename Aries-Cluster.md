# Aries Cluster

Aries is composed of 8 compute nodes each with 8xH100 GPU cards and 1 coordination node without GPU.

## Access

Aries can be accessed via [ariesdockerd client](https://github.com/eliphatfs/ariesdockerd).

Install the package with `pip install git+https://github.com/eliphatfs/ariesdockerd.git`.
You may need to uninstall and reinstall the package for new features.

Then run `aries`. Input server address: `wss://aries-gateway.skis.ltd/ws` and your token.
If everything goes correctly, You will see `logged in as <username>`.

The token is a 2-month temporary token before we set up secure authentication systems.

## The `aries` Shell

The `aries` shell supports the following commands: `nodes`, `ps`, `logs`, `stop`, `kill`, `jstop`, `delete`, `jdelete`, `portfwd`, `reconnect`, `run` and `source`. Use a single `q` to exit.

`nodes` retrieves the list of compute nodes as well as the available GPU lists.
`nodes -j` also shows names of running jobs on the nodes.

`ps` retrieves the list of all jobs on the cluster, including done ones.
You can follow a filter as `ps <filt>` to filter the results in case there are too many of them.
The filter supports matching in the ID, name and user columns.

`logs <container>` retrieves the logs of a job. `<container>` can either be a prefix of ID that can uniquely determine the container,
or the name of the container. You can find the ID in `ps`. Use `-o <file>` to write the output to a file. Only the last 8MB worth of logs are returned.
You can use `-f` to follow the logs instead of printing one-time.
(Known issue: the command does not handle console control characters correctly, so printing to screen may cause the display to be truncated.)

`stop <container>` stops a running container.

`kill <container>` force-removes a running container.
In cases where `stop` cannot remove the container successfully, you can use this command to issue a best-effort force-removal of the container.
GPUs will be marked free after this operation.
Unlike `stop` and regular exits, the logs and metadata will not be kept after the operation.

`jstop <job>` stops a running job with multiple managed containers submitted via `run -j`.

`delete <container>` removes a *finalized* container from the records, including its logs and metadata.
After the container has exitted, the cluster daemon will reclaim resources from the job.
Before the container status turns *finalized*, the GPUs it occupies cannot be re-used and you cannot remove it from the records.

`jdelete <job>` is similar to `jstop` but for `delete`.

`portfwd` starts forwarding a port to your local computer. See the section below for details.

`reconnect` resets the shell and try to reconnect to the server if the connection is lost.

`run` is used to submit a job. It is a little more complicated so we are discussing it in a dedicate section later.

`source <aries file>` allows you to run aries shell commands in a file like a script. Lines starting with `#` will be recognized as comments and discarded.

## Submitting Workload

You can use `run -h` to see syntax of the command.
Run the `aries` shell, and use `run <name> [-n include_node_list] [-x exclude_node_list] [-j n_jobs] [-g n_gpus] [-t timeout_secs] <docker-image> [-e ENV1=VALUE1 ENV2=VALUE2 ...] -- <command>`.

Example:

```
run testgpu2 -g 2 nvidia/cuda:12.1.1-base-ubuntu22.04 -- ls /dev
```

If `n_jobs` is unset, your job is named `<name>`. Otherwise they will be named `<name>-0`, `<name>-1`, etc.

`n_gpus` is default to 1.

The `run` command will not return before the containers get started (or fail to start).
In corner cases a `run` may be partially successful, e.g. when a node fails to pull the image due to network issues but others are successful.
In these cases, an error will be returned but you can find some of containers running from `ps`.

**As per current policy, you shall not run idle workloads in batch mode (`-j`).**
**Non-batch workloads with GPU requests need to have a timeout `<= 21600` (6 hours), and can allocate at most 2 GPUs.**

`node_list` is in the format of comma separated nodes. Examples of valid `node_list`: `aries-03`, `aries-04,aries-05`.

### Recommended Base Images

+ Basic Runtime Only: `nvidia/cuda:12.1.1-base-ubuntu22.04`
+ PyTorch, No Need for Compiling Extensions with `nvcc`: `pytorch/pytorch:2.2.0-cuda12.1-cudnn8-runtime`
+ PyTorch, Need to Compile Extensions with `nvcc`: `pytorch/pytorch:2.2.0-cuda12.1-cudnn8-devel`

### InfiniBand/RoCE Support

The cluster is set up with RoCE which has much higher bandwidth for inter-node communication for training.
In fact, inter-node communication is far below enough for regular DDP if you do not use RoCE.

To enable the support, you have to install the following packages inside your container (only tested on Ubuntu):

```
export DEBIAN_FRONTEND=noninteractive
apt-get -q install -y -f build-essential pkg-config vlan automake autoconf dkms git libibverbs* librdma* libibmad.* libibumad* libtool ibutils ibverbs-utils rdmacm-utils infiniband-diags perftest librdmacm-dev libibverbs-dev numactl libnuma-dev libnl-3-200 libnl-route-3-200 libnl-route-3-dev libnl-utils ibutils
```

Finally, set `export NCCL_NET="IB"` before you launch your training script. Using other communication backends such as MPI and Gloo with RoCE is not supported.

### Multi-node IP Discovery

The script `/ariesdv0/discovery.py` utilizes UDP multi-cast groups for master node discovery in a multi-node training setting.

In `aries` shell, run:

```
run -j 2 -g 8 test-discovery python:3.10 -- python /ariesdv0/discovery.py 2
```

By default, it generates `bash` statements that can be invoked as `eval "$(python /ariesdv0/discovery.py <n_nodes>)"`.
You can find the source code in this repository for more details and options.

### Example: Minimal PyTorch Multi-node DDP Example with RoCE

The source code is available at https://github.com/eliphatfs/minimal-ddp-example.

```
run minimalc -j 3 -g 8 eliphatfs/zero123plus:0.20.2-ib -- bash -c 'eval "$(python /ariesdv0/discovery.py 3)" && git clone https://github.com/eliphatfs/minimal-ddp-example.git && cd minimal-ddp-example && export NCCL_NET="IB" && export NCCL_DEBUG="INFO" && python -m torch.distributed.launch --nnodes 3 --nproc-per-node 8 --master-port 7963 --master-addr ${MASTER_ADDR} --node-rank ${NODE_RANK} minimal_ddp.py'
```

### Container Status

Possible status: `running`, `exited`, `finalized`. In edge cases, you may also see `created` and `removing`.
You can only delete `finalized` containers.

For containers to force remove with `kill`, you may also see `removed` or `dead` if the removal is incomplete due to processes stuck in kernel.
The GPU and most resources would still be released for containers in these status.

## Port Forwarding (Experimental)

Please read the security section carefully before doing port forwarding.

You can run `portfwd <container> <remoteport:localport>` to forward the port inside the container to your computer.
If `remoteport` and `localport` is the same you can also use a single `port` for easier use.

The forwarding service runs at a good speed, but please do not use it to download large (100MB) files.
We only have 1 gateway server deployed and it can easily be filled up with these requests.

Port forwarding can used in junction with other services like `ttyd` and `jupyter` for interactive development.

The service is still in experimental stage.
If you see problems like abnormally long latency for some specific service, failing to connect to ports or other issues, please report them to me.

### Example: Interactive Web Shell

You can either use the `ttyd` docker image or install `ttyd` in an image.

Using `ttyd` image:
```
run -g 1 ttyd-example tsl0922/ttyd -- ttyd -i lo -p 0 -W bash
logs ttyd-example
portfwd ttyd-example 33345
# example port; -p 0 uses a random port, view the logs to see the port
```

Installing `ttyd` in a custom image (Ubuntu-based):
```
run -g 1 ttyd-example pytorch/pytorch:2.2.0-cuda12.1-cudnn8-runtime -- bash -c 'apt update && apt install -y ttyd && ttyd -i lo -p 33345 -W bash'
portfwd ttyd-example 33345
# change the port number or ports can conflict; you can also use -p 0 and view the logs
```

You can now visit the shell in your browser at `127.0.0.1:<port>`.

## Important: Security

Unfortunately, the cluster vendor is on a weak network infrastructure backbone.
In comparison, GCP services use the Google network backbone. Clients connect to the closest endpoint in the network, and afterwards traffic goes through Google machines only.
However, for this cluster, most of the traffic goes through the public Internet.
This means your network traffic is vulnerable to MITM attacks and scan bots.

For the sake of RoCE performance, however, the network layer of the host is directly exposed in the containers without any virtualization.
This means that if you listen on `0.0.0.0`, everyone (including bots constantly scanning public ports for common services everywhere!) will be able to visit your service if it does not have authorization. A common example is `python -m http.server` which defaults to listen on `0.0.0.0`. This will make bots grasp our code and data. **DONT DO THAT!**

Another implication is that you may meet port conflicts if multiple users are trying to host services on the same popular port.

In conclusion, either host authorized services or listen on `127.0.0.1` instead of `0.0.0.0`. Use port forwarding to visit the in-container services.

## Persistent Storage

All storage in container jobs are ephemeral (wiped at exit of program) except for `/ariesdv0`. The storage sums up to `260TB`, but note that it is shared with ephemeral storage on each node, so keep ephemeral storage usage low.

Please do not store your code or libraries with many small files inside the persistent storage. This will break metadata performance.

The storage is more like a scratch-pad memory and not designed to be reliable. It lies on the GPU nodes that have quite heavy compute workloads. Back-up important data like checkpoints to other places.

### Managing Data

You have three options:

1. Pull and push from inside the cluster. A concrete example is to upload to Nautilus S3 and download with `rclone` or `aria2c`, or the other way around if you need to download.

2. For transferring data to Aries, you may use the data transfer service. The client binary is available in the MatterMost channel. Note that **the binary contains the certificate to use the service, so keep it secret and do not expose it to the public Internet**. Authorized storage like Nautilus storage and non-public-read S3 is acceptable. `./data-transfer-aries put xxx/yyy/zzz` will lead to the file being uploaded and put at `/ariesdv0/xxx/yyy/zzz`. If you want to change directory name when uploading, use symlinks locally. Before running the `put` command, you need to run `./data-transfer-aries update-registry`. The registry meta is stored in a file in the working directory, so do not execute data transfer binary to other locations (GCP previously) to avoid interference.

3. For transferring data from Aries, you may use the aries-dav server. Via HBLink: https://hblink-aries-dav.nrp-nautilus.io/ariesdv0/ or Direct connect: https://aries-dav.skis.ltd/ariesdv0/ and input the WEKA S3 key and secret as username and password. The [[HBLink|HBLink]] endpoint is in general faster, but is experimental now.

### Other Issues

To serve each file with only 1 network operation, there is a database in the current shared storage that stores metadata of each file as a separate entry.
Renaming a directory requires updating all entries under the directory recursively, so it can take some time if you are renaming a directory with a lot of files inside.