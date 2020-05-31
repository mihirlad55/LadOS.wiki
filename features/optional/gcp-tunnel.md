## The Feature
This feature sets up remote port forwarding using SSH with a Google Cloud
Platform Compute instance which enables SSH over the Internet through the
GCP instance no matter what network the computer is connected to.

It installs a service that SSH's into the instance at boot and automatically
starts port forwarding your SSH port so devices can use the instance's IP
address to SSH to your computer over the Internet.


## Setting up the Instance
To setup an instance, the `free-port` script and `setup-remote.sh` script
should be copied to the instance and the `setup-remote.sh` script should be
executed as root.

The `remote-setup.sh` script creates a new user and authorizes your computer's
public SSH key to be used with that user.
It also copies the free-port file to /usr/local/bin and creates a custom
sudoers file to allow only that user to execute that script without a sudo
password.
Additionally, it sets the main sshd port on the instance.

The `free-port` script kills any active connections on the remote port, so the
tunnel can be established.


## Configuration
The `conf/gcp-tunnel/gcp-tunnel.env.sample` file can be copied to
`conf/gcp-tunnel/gcp-tunnel.env` and the `HOSTNAME`, `REMOTE_USERNAME`,
`LOCAL_PORT`, `REMOTE_PORT`, and `PRIVATE_KEY_PATH` values can be set.

For example,
```
HOSTNAME=23.25.21.23
REMOTE_USERNAME=portforward
LOCAL_PORT=852
REMOTE_PORT=8002
PRIVATE_KEY_PATH=/root/.ssh/id_rsa
```

The `HOSTNAME` is the IP address of the instance.

The `REMOTE_USERNAME` is the username created by the setup-remote.sh script
and the username that your computer is authorized to SSH into.

The `LOCAL_PORT` is the port that SSHD is listening on your computer.

The `REMOTE_PORT` is the port that will be forwarded to your computer's
`LOCAL_PORT` and will be the port used to SSH into your computer from the
instance.

The `PRIVATE_KEY_PATH` is the path to the private SSH key whose corresponding
public key is authorized to SSH into the instance as `REMOTE_USERNAME`.

[gcp-tunnel.env.sample](https://github.com/mihirlad55/LadOS/blob/master/conf/gcp-tunnel/gcp-tunnel.env.sample)

If either of these values are not specified, you will be prompted for the values
during the feature install.
