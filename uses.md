# Benifits over central server distributing work to all
* No single point failure
* Cost effective
* Network delay - If the central server is on internet and nodes are on high
speed LAN, then the delay of central server giving data to nodes, taking back
partial results and then again distributing that partial results for further
processing is much higher than that if the nodes handle things between
themselves(High speed LAN)
* Not useful in case of cluster. Its useful where you wanna utilize existing
resourses like laptops and lab computers to do the task.
* Not useful for data intensive applications. Instead good for computationally
intensive applications like matrix multiplication, image processing.
* Even if the cost of server is not a big deal, you might not wanna buy a
server if you only rarely need to utilize the distributed power. Then most of
the time the central server will be ideal.
* Good for a small group of people who wanna leverage the collective power of
their laptop/computers.
* The work starts instantly. You don't have to wait for the central server to
first distribute the tasks and then the computation will start.
* No hassle of getting permission for utilizing the common resource, just 5
friends wanna do some matrix multiplication then instead of waiting for 10 hrs
they can pool in their resourses to get the work done.
* If the load is not dense for example thousands of users making request at the
same time, but instead computationally intensive then the central server will
be wasting time just waiting for work, instead in our case each node will be
contributing in the work.
* No one node has to keep track of all nodes. If number of nodes are large then
we will need a more powerful central server to keep track of all nodes.
* Can essentially be used as botnet. For eg cracking passwords/hashes,running
several different algorithms on the same data.
* Scalability of a centralized system is not good. In distributed system we can
just add extra nodes. But in centralized system we will have to change the
architecture if the current capacity of central controller is exceeded. We
might have to add hirarchies etc. We have to change the setup configureations
etc.
