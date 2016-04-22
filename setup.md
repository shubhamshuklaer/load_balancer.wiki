### docker build proxy error
* `docker build --build-arg=https_proxy=https://user:pass@172.17.0.1:8888 -t shubhamshuklaerssss/load_balancer src_dir` .
* the `pip install twisted` didn't worked with `http_proxy`, it needed `https_prxy`.
* Note that `172.17.0.1` is the ip assigned to host on the docker interface (`172.17.0.1/24`)
* You will need to run you proxy on `0.0.0.0` interface, docker won't be able to use if it runs on `127.0.0.1` interface.
* Stop all running docker containers `docker stop $(docker ps -q)`. `docker ps
-q` will show only the container ids, `docker ps` shows lot more info.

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
* `sudo lxc-start -n load_balancer_lab`
* `sudo lxc-attach -n load_balancer_lab --clear-env`. --clear-env is important
otherwise the environment variables of host will pass down to container.
* `sudo lxc-stop -n load_balancer_lab`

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
`dmsetup remove docker-8:1-3691158-pool`. [Can't set task
name](https://github.com/docker/docker/issues/4639). If dmsetup remove fails
saying device or resource busy try removing all other devices from `dmsetus ls`
first before removing the mentioned device. You can also use `dmsetup remove_all`.
* Docker copy image from one machine to another.[Copy
image](http://stackoverflow.com/questions/23935141/how-to-copy-docker-images-from-one-host-to-another-without-via-repository)
* First docker container will have ip `172.17.0.1` and then the subsequent ones will be 2,3,4....
* Here `172.17.0.(i)` will be the ip of first of the 3 docker comands given below
    * The -u in python command turns off python output buffering. Without that
    I was only getting the output when I ended the docker process.[-u
    option](http://stackoverflow.com/questions/23524976/capturing-output-of-python-script-run-inside-a-docker-container)
    * You can get the ip adders of next container by adding 1 to  ip address
    output by `docker run shubhamshuklaerssss/load_balancer ip addr`
    * please note the format for entring neighbors it should be within single
    quote and each ip must be in double quotes
    * We can run commands directly from host machine using sudo lxc-attach -n container_name -- command
    * `docker run -P shubhamshuklaerssss/load_balancer python -u load_balancer/host.py --neighbors '["172.17.0.(i+1)"]'`
    * `docker run -P shubhamshuklaerssss/load_balancer python -u load_balancer/host.py --neighbors '["172.17.0.(i)"]'`
    * `docker run -P shubhamshuklaerssss/load_balancer python -u load_balancer/client.py --ip 172.17.0.(i)`
