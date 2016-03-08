This is a brief tutorial on how to setup use x11fs to create your own standalone window manager.
sxhkd will be used as the keybinding daemon.

This tutorial assumes you start X using startx with a .xinitrc file. Although you could probably carry this over fairly simply to a script for a display manager I don't know exactly how to do that. Please edit this page if you do.

First off, install x11fs like so:  
`git clone https://github.com/sdhand/x11fs`  
`make`  
`sudo make install`

Then install sxhkd. This may well be in your distros repositories.

Next create an sxhkd configuration file, by default this should live in .config/sxhkd/sxhkdrc a very small example configuration file is provided below

    #run a terminal
    super + Return
        urxvt

    #Close a window
    super + q
        rmdir $X11fS/$(<$X11fS/focused)

    #Move a window
    super + {h,j,k,l}
        echo $(($(<$X11FS/$(<$X11fS/focused)/{x,y,y,x}){+6,-6,+6,-6})) > $X11FS/$(<$X11fS/focused)/{x,y,y,x}

    #Exit the wm (this will just kill the focuser script)
    super + Escape
        killall focuser
   

You then want to copy paste this script to somewhere on your path, and call it focuser

    while IFS=": " read ev wid; do
	case $ev in
		# Focus new windows
		CREATE) $(<$X11FS/$wid/ignored) || echo $wid > $X11FS/focused ;;

		# Mapping requests
		MAP) $(<$X11FS/$wid/ignored) || echo $wid > $X11FS/focused  ;;

		# Focus entered window
		ENTER)  $(<$X11FS/$wid/ignored) || echo $wid > $X11FS/focused ;;
	esac
    done

Finally, tie this all together in a .xinitrc

    export X11FS=<your mointpoint here>
    x11fs $X11FS
    cat $X11FS/event | focuser
    fusermount -u $X11FS

When you run startx, you should be able to use super+Enter to start a terminal, super+{h,j,k,l} to move windows around and super+q to close a window. 