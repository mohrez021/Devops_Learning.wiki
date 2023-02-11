## Tmux CLI

- new session
```
# Start a new session
tmux

#Start a new named session
tmux new -s session-name

#Show all sessions
tmux ls
```
- Attach session
```
# Attach to last session
tmux a

# Attach to named
tmux a -t session-name
```


- Kill session
```
# Kill a session by name
tmux kill-ses -t session-name

# Kill sessions but the current
tmux kill-ses -a

# Kill sessions but 'session-name'
tmux kill-ses -a -t session-name
```

- Show every session, window, pane, etc.
```
tmux info
```

- Config
```
# Reload config
tmux source-file ~/.tmu­x.conf

#Show config
tmux show-options -g
```

- copy mode
```
# Enter copy mode
Ctrl+b [

# Start selection
<Space>

# Copy selection
Enter

# Quit copy mode
q

# Paste contents of buffer_0
Ctrl+b ]
``` 

- Killing a window uder the session
```
tmux kill-window -t 3
```

## shortcuts
-  These all play off of the ctrl-b shortcut.
```
ctrl-b-? get help (List all shortcuts)
  
# Session management 
ctrl-b-s list sessions
ctrl-b-$ rename the current session
ctrl-b-d detach from the current session
ctrl-b-( previous session
ctrl-b-) next session

# Windows(Tabs) management
ctrl-b-c create a new window
ctrl-b-, rename the current window
ctrl-b-w list windows
ctrl-b-% split horizontally
ctrl-b-" split vertically
ctrl-b-n change to the next window
ctrl-b-p change to the previous window
ctrl-b-0 to ctrl-b-9 go to windows 0 through 9
ctrl-b-f find window
ctrl-b-l last window
ctrl-b-. move window
ctrl-b-& close window 

# Panes (Splits) management
ctrl-b-% create a horizontal pane
ctrl-b-" create a vertical pane
ctrl-b-q show pane numbers
ctrl-b-o toggle between panes
ctrl-b-} swap with next pane
ctrl-b-{ swap with previous pane
ctrl-b-! break the pane out of the window
ctrl-b-x kill the current pane
ctrl-b-<Arrow> Navigate panes
ctrl-b-<Space> Toggle layouts
ctrl-b-z toggle full-screen
ctrl-b-; Toggle Last pane
ctrl-b-q-0 ... ctrl-b-q-9 Go to pane 0 through 9
```

