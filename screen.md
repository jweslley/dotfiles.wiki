# Screen

## Starts a new screen

    screen -a

or

    screen -a -S session_name

## Detaching the screen

    Press Ctrl+A+D

## Reattaching a screen session

    screen -r pid

or

    screen -r session_name

## To create a new window inside of a running screen session

    Ctrl+A C

## To switch from one screen window to another

    Ctrl+A Ctrl+A

## Switch to the previous window

    Ctrl+A p

## Switch to the next window

    Ctrl+A n

## Destroy current window

    Ctrl+A k

## Lists the currents screen sessions

    screen -list
