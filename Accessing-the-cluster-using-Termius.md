[Termius](https://termius.com/) is a cross platform SSH client that allows you to set up SSH profiles and quickly access remote servers. Using Termius makes accessing the cluster much easier once it's set up. You don't need to be logged into the VPN, and you can connect with one click. 

## Download and install Termius 
Follow the steps listed [here](https://docs.termius.com/installation).

## Set up a new identity 
1. Go to the "Preferences" menu and then click "Keychain" in the sidebar. 
2. Click "new identity" near the top of the screen. 
3. Enter a useful label for the identity and put in your eRaider username and password.  '

## Set up the TTU SSH Gateway
1. Click "New Host" on the Termius home screen. Enter `TTU SSH Gateway` as the label, and `ssh.ttu.edu` as the address. 
2. Scroll down and put in your identity you entered earlier in the "Identity" section. You shouldn't need to change any other settings.
3. Make sure that you can connect to the server by going back to the homescreen and clicking it. 

## Set up the Quanah host
1. Click "New Host" on the Termius home screen. Enter `Quanah` as the label, and `quanah.hpcc.ttu.edu` as the address. 
2. Put in your identity like you did for the SSH gateway
3. In the "Host Chaining" section, add the SSH gateway you created in the previous step. 
4. Make sure that you can connect to the server by going back to the homescreen and clicking it. 

## Set up port forwarding
1. Click "Port Forwarding" in the sidebar, and click "new" near the top of the window.
2. In the "Local" tab add a label (something like "Quanah Jupyter")
3. Add "Quanah" in the "Host From" section
4. Enter `8888` in the "Port From" section, `localhost` in the "Host To" section, and `8888` in the 'Port To` section.
5. Enter `127.0.0.1` as the Bind Address

You'll also need to set up port forwarding for the worker node
1. Click "new" near the top of the window. 
2. In the "Local" tab add a label (something like "Quanah Worker Jupyter")
3. Enter `8888` in the "Port From" section.
4. You'll need to edit the "Host To" section depending on what pops up when you type in the `qlogin` command on Quanah
![Quanah login](https://i.imgur.com/nr3MGvu.png)
In this example, we would put `compute-4-14`
5. Enter `8888` in the "Port to" section and `127.0.0.1` in the "Bind Address" section

This should be all that you need to connect and run Jupyter through Termius