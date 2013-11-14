Assuming stomp.py is installed (using pip) in the site-packages directory (e.g. lib/python3.3/site-packages), hereby referred to as ${SITEPACKAGES}, then you can run the command line client as follows:

> python ${SITEPACKAGES}/stomp -H localhost -P 61613

As of version 4.0.3, a stomp.py is also installed into the bin dir (at least on unix), so you can also run:

> stomp -H localhost -P 61613

After a successful connection, you can type commands such as:

> subscribe /queue/test
>
> send /queue/test hello world

If you need to pass a username and password to the client:

> python ${SITEPACKAGES}/stomp -H localhost -P 61613 -U admin -W password

Type help for more information once you’re running the command-line interface, or run the following to see the list of startup arguments:

> python ${SITEPACKAGES}/stomp --help

or:

> stomp --help
