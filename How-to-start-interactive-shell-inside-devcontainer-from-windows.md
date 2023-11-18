Some of the complexity here is due to the fact that we want to start the bash inside the devcontainer with a set of start up commands. In this case, we want to activate a python virtual environment and cd into that folder. If all you want is to start a bash inside devcontainer, this much simpler command will suffice

```bash
C:\\Windows\\system32\\wsl.exe -e bash -li -c "cd ~/repos/myrepo/ && devcontainer exec --workspace-folder . '/bin/bash'"
```


# Full Command
```bash
C:\\Windows\\system32\\wsl.exe -e bash -li -c "cd ~/repos/myrepo/ && devcontainer exec --workspace-folder . '/bin/bash' '-c' '/bin/bash --init-file <(echo \"source ~/.bashrc;source /workspaces/myrepo/venv/bin/activate;cd /workspaces/myrepo\")'"
```

# How it works
## Layer 1 : In windows injecting into wsl
```bash
C:\\Windows\\system32\\wsl.exe -e bash -li -c "command to run inside wsl"
```
In wsl, use -e to to start a bash program, use -li to ensure .bashrc is loaded use -c to run the rest of the string in quotes as a command


## Layer 2: In wsl injecting into dev container

```bash
cd ~/repos/myrepo/ && devcontainer exec --workspace-folder . '/bin/bash' '-c' 'command to run inside devcontainer'
```
Now inside wsl, cd to the repo AND use devcontainer exec , use --workspace-folder to indicate location of workspace
  Then provide multiple strings, first string is the command, subsequent strings are the arguments
   - /bin/bash => this is the command
   - -c => this is the first argument, flag to run the last string as a command on bash
   -  last argument is the command to run inside devcontainer

## Layer 3: In devcontainer, inject into bash to provide --init-file
We are now executing a command inside devcontainer, we use one more layer of bash so that we can provide an --init-file, this cannot be done directly because the init file is provided using pipes and **devcontainer exec** command only supports arguments not pipes, so it has to be wrapped in a bash

```bash
/bin/bash --init-file <(echo "source ~/.bashrc;source /workspaces/myrepo/venv/bin/activate;cd /workspaces/myrepo")
```

This command initializes a bash with the following commands
- `source ~/.bashrc`
- `source /workspaces/myrepo/venv/bin/activate`
- `cd /workspaces/myrepo`