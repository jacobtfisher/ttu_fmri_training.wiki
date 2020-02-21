To connect to a Jupyter Notebook running on the cluster, you'll need to complete the following steps: 

1. Make sure you are connected to the TTU VPN (for instructions, see [here](https://www.askit.ttu.edu/portal/app/portlets/results/viewsolution.jsp?guest=0&solutionid=140702103827226&hypermediatext=null))
2. `ssh` into the cluster by opening your terminal and entering the command `ssh {eRaider username}@quanah.hpcc.ttu.edu`. You'll need to enter your password.
3. You should now be on the instance. You'll see something like this if you logged in correctly:
![Quanah Login](https://i.imgur.com/YVVEU5G.png)

4. Open a Jupyter lab instance using the command `jupyter lab --port:8888`. The port that you use isn't too important as long as you remember which port that you opened the notebook on. You'll notice that the terminal prints out a few pieces of information. One of them should look something like:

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