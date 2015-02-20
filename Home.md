Starting a new session:  
``` tmux new -s <name>```

Listing sessions:  
``` tmux list-sessions```

Attach to a running session:  
``` tmux attach -t <name>```

Default PREFIX for shortcuts:  
  CTRL+b

Create a new window:  
``` PREFIX c```

Switching windows:  
``` PREFIX <window #>```

Listing windows:  
``` PREFIX w```

Cycle through windows:  
``` PREFIX n```

Detach a tmux session and drop back to a shell:  
```
 tmux detach
 or
 PREFIX d
```

Rename a window:  
``` PREFIX ,```

Vertical split:  
``` PREFIX "```

Horizontal split:  
``` PREFIX %```

Cycle through split windows:  
``` PREFIX o```

Zoom in/out on the current pane:  
``` PREFIX z```

Switch tmux sessions from within a session:  
``` PREFIX s```

Boot other users from a tmux session (especially if they have low resolution):  
``` PREFIX D```

Then select the offending user. To cancel, hit ```ESC```.

### tmux files

**~/.tmux.conf - tmux configuration file**

```
# remap prefix to Control + a
set -g prefix C-a
unbind C-b
bind C-a send-prefix

# force a reload of the config file
unbind r
bind r source-file ~/.tmux.conf

# quick pane cycling
unbind ^A
bind ^A select-pane -t :.+

# initialize sessions
bind I source-file ~/.tmux/sessionInfrastructure
```

**~/.tmux/sessionInfrastructure - tmux session configuration file**

```
#sessionInfrastructure
new -s <session title> noop
neww -n <window1 title> "<command>"
neww -n <window2 title> "<command>"
neww -n <window3 title> "<command>"
selectw -t 0 
```

**Starting tmux with the session file**  
``` tmux source-file ~/.tmux/sessionInfrastructure```