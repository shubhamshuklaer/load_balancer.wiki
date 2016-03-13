### Inside host system
* Install lxc
* I am creating a virtual lab inside a lxc-container, so that its easily
reporducible. I will just spin up that container on some other machine. Several
instance of docker will run inside this container each with a different Ip.
* [Run docker inside lxc](http://ashish1099.github.io/blog/2015/05/23/docker-inside-lxc/). We can even add what is to be added in /etc/lxc/default.conf to /var/lib/lxc/container_name/config. The first location will make it default. We can add specifically to a container.
* `sudo lxc-create -t ubuntu -n load_balancer_lab -- -r trusty --mirror https://mirrors.kernel.org/ubuntu/`
* [LXC Nat config](http://blog.gonzih.me/blog/2013/04/16/fast-lxc-configuration-on-laptop-with-netctl-nat/)
* [nat vs host only vs bridged](http://superuser.com/questions/227505/what-is-the-difference-between-nat-bridged-host-only-networking)
* Following the first link works but here is another one,
    [Both bridged and nat example](https://bj0z.wordpress.com/2011/08/19/howto-build-a-base-lxc-container-in-ubuntu-11-04/)
* `sudo lxc-start --n load_balancer_lab`
* `sudo lxc-attach -n load_balancer_lab --clear-env`. --clear-env is important
otherwise the environment variables of host will pass down to container.

### Inside the container
* Install docker
* (If you are not working as root)Create a group named docker and add yourself
to that group. Log-out Log-in for group to take effect.  You can do without
group too but you will need to type sudo everytime.
* You need to do proxy settings for docker.
* Ubuntu trusty uses upstart for services so for starting/enabling docker you
need to use sudo service docker start/enable/status/restart etc. Instead of
systemctl in case of new systemd.
* [Proxy setting in upstart](https://michaelshadle.com/2013/10/10/docker-http-proxy-settings-in-upstart)
* The upper link is not working instead edit /etc/default/docker
* [Alternative to upper link](https://github.com/docker/docker/issues/9889)
* [Proxy setting in systemd](http://stackoverflow.com/questions/23111631/cannot-download-docker-images-behind-a-proxy)
* `docker pull shubhamshuklaerssss/load_balancer`
* `docker run shubhamshuklaerssss/load_balancer`
* [Docker static ip](http://stackoverflow.com/questions/25529386/how-can-i-set-a-static-ip-address-in-a-docker-container)
* Error: Can't set task name /dev/mapper/docker-8:1-3691158-pool. Solution:
dmsetup remove docker-8:1-3691158-pool. [Can't set task
name](https://github.com/docker/docker/issues/4639)
* Docker copy image from one machine to another.[Copy
image](http://stackoverflow.com/questions/23935141/how-to-copy-docker-images-from-one-host-to-another-without-via-repository)
