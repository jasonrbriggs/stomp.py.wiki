Stomp.py can be used from the command line by running:

> python stomp -H localhost -P 61613

Or with version 2.0.x:

> python stomp/cli.py localhost 61613

Then typing commands such as:

> subscribe /queue/test
>
> send /queue/test hello world

Type help for more information once you’re running the command-line interface.