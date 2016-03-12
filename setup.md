### Inside host system
* Install lxc and docker
* I am creating a virtual lab inside a lxc-container, so that its easily
reporducible. I will just spin up that container on some other machine. Several
instance of docker will run inside this container each with a different Ip.
* `sudo lxc-create -t ubuntu -n load_balancer_lab -- -r trusty --mirror https://mirrors.kernel.org/ubuntu/`

### Inside the container
* (If you are not working as root)Create a group named docker and add yourself
to that group. Log-out Log-in for group to take effect.  You can do without
group too but you will need to type sudo everytime.
* `docker pull shubhamshuklaerssss/load_balancer`
* `docker run shubhamshuklaerssss/load_balancer`
