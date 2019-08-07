# First steps
Follow the instructions [here](https://github.com/FIU-Neuro/Onboarding) to install necessary software and to set up git on the HPC.

# Accessing the HPC
You can access the HPC through your terminal with the following command:

```bash
ssh [username]@hpclogin02.fiu.edu
```

Remember to replace [username] with your FIU username! E.g., tsalo006, mtobia, alaird.

The terminal will now prompt you for your password. Use the same password you use for your email and MyFIU.

# Loading environments
Now that you’re on the HPC, you will edit your **.bashrc** file, which automatically runs every time you open a terminal on the HPC.

```bash
nano .bashrc
```

This opens the file _inside_ the terminal, so you can edit and save the file without opening a new window.

Add the following lines to the bottom of the file:

```
# Project-specific environments
source /home/data/cis/training-week-2019/environments

prompt1="\[\e[1;39m\]\u@\h:\W\$\[\e[0m\]”
PROMPT_COMMAND='PS1="\[\e[1;33m\]${project_name}\[\e[0;0m\]${prompt1} "'
```

These lines will allow you to load environments provided for the training with special commands.

Now save and exit the file:

```
Ctrl-X
y
Enter
```

To activate the training environment, you'll need to close out of your current terminal and `ssh` onto the HPC again. Then, simply type `training_env` in the terminal to activate the environment. To deactivate the environment, type `leave_env` in the terminal.

# Interactive jobs
We will be using a tool called [Jupyter notebook](https://jupyter-notebook.readthedocs.io) for most of the interactive sessions within the training. We will run these notebooks on the HPC in order to access the training environment and data stored there.

To do this, each person needs to start an "interactive job", which gives you access to a processing node (rather than a login or visualization node).

# Port forwarding
Now that you have `ssh`ed onto your allocated processing node, you will open a Jupyter notebook and use port forwarding to access it through your preferred web browser. (Note: the following instructions are adapted from [this very helpful resource](https://coderwall.com/p/ohk6cg/remote-access-to-ipython-notebooks-via-ssh)).

In the terminal that is accessing the HPC, open a Jupyter notebook _without_ opening the web browser:

`ipython notebook --no-browser --port=8889`

Now, in a separate terminal that isn't accessing the HPC, start an SSH tunnel:

`ssh -N -L localhost:8888:localhost:8889 remote_user@remote_host`

Remember to replace `remote_user@remote_host` with the name of the processing node. For example, if we were doing this with a login node, I would have `tsalo006@hpclogin02.fiu.edu`. 

You will need to leave this terminal open while using the Jupyter notebook.

Now, open your preferred browser and put the following in the address bar:

`localhost:8888`

The browser will now show the Jupyter notebook hub, within which you can open an existing notebook or create a new one.

