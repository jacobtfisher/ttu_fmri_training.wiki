To connect to a Jupyter Notebook running on the cluster, you'll need to complete the following steps: 

1. Make sure you are connected to the TTU VPN (for instructions, see [here](https://www.askit.ttu.edu/portal/app/portlets/results/viewsolution.jsp?guest=0&solutionid=140702103827226&hypermediatext=null))
2. `ssh` into the cluster by opening your terminal and entering the command `ssh {eRaider username}@quanah.hpcc.ttu.edu`. You'll need to enter your password.
3. You should now be on the instance. You'll see something like this if you logged in correctly:
![Quanah Login](https://i.imgur.com/YVVEU5G.png)

4. Open a Jupyter lab instance using the command `jupyter lab --port=8888`. The port that you use isn't too important as long as you remember which port that you opened the notebook on. You'll notice that the terminal prints out a few pieces of information. One of them should look something like:

```

To access the notebook, open this file in a browser:
        file:///home/jacobfis/.local/share/jupyter/runtime/nbserver-77737-open.html
    Or copy and paste one of these URLs:
        http://127.0.0.1:8888/?token=b895e11fbc89739ba6f9682a515d84d754af687cc8639ef6
     or http://127.0.0.1:8888/?token=b895e11fbc89739ba6f9682a515d84d754af687cc8639ef6

```

You don't need to do anything with this just yet, but you'll need those URLs in a second. 

5. Go back to your personal computer and open another terminal window. In this window type 

```
ssh -NL 8888:127.0.0.1:8888 {eRaider username}@quanah.hpcc.ttu.edu
```

6. You'll be asked to enter your password. If nothing happens after you've entered your password, the tunnel has been constructed successfully. 
7. On your local machine, open a browser and copy one of the URLs from the above readout (the ones starting with `http://127.0.0.1:8888`).
8. This should open up the notebook! You can now run Jupyter on the cluster as if you are running it on your local machine.

# Connecting to a Jupyter Notebook running on a cluster worker node
Jupyter notebooks are only allowed to run small jobs of short durations on the login node (the node you access when you login to `{eRaider}@quanah.hpcc.ttu.edu`). When we start running longer jobs, we'll need to run them using `qlogin` to get to the cluster queue. 

## Steps to connect to Jupyter on a queue worker node:

1. Once you are inside the TTU VPN, open a qlogin session. On Quanah, the command is

```
qlogin -q omni -pe sm 1 -P quanah
```

This command lets you login to a worker node on the `queue` (`-q`) called `omni`. The `-pe` option specifies the parallel environment you wish to have for your `qlogin` session. For now, we will use the `sm` (shared memory) option, and select `1` core on the `quanah` cluster. 
 
For multicore jobs, you can adjust the number of cores up to 36 on the `omni` queue.

2. Find out the internal host name of the node that you are working on by typing `hostname` in the terminal. Be sure to copy out whatever is printed, as we'll need it in a second. 

3. Start your Jupyter notebook using the following command:

```
jupyter lab --no-browser --ip=0.0.0.0 --port=8888
```

4. Now open another terminal on your local machine and type in the following command:

```
ssh -NL 8888:{cluster hostname}:8888 quanah.hpcc.ttu.edu -l {your eRaider}
```

5. You'll be asked to enter your password. If nothing happens after you've entered your password, the tunnel has been constructed successfully. 
6. On your local machine, open a browser and copy one of the URLs from the above readout (the ones starting with `http://127.0.0.1:8888`).
7. This should open up the notebook! You can now run Jupyter on the cluster as if you are running it on your local machine.

