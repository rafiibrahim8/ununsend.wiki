After installation, Ununsend can be found by opening your terminal/command prompt and entering `ununsend`.

If you are running ununsend for the first time, you will see a message:
```
Cookie is not configured. Run ununsend -c to configure.
Without cookies Ununsent can not show unsent messages.
```
This is because we did not add cookies to ununsend to work with. Will will be talking about it in a moment.

First, let's see what are the arguments for Ununsend.
Enter `ununsend --help` to view a list of possible command-line options.
```
usage: ununsend [-h] [-v] [-D | [-r | -R |] -c] [-p PORT]

View messages that were unsent on Messenger.

optional arguments:
  -h, --help            show this help message and exit
  -v, --version         Show version information.
  -D, --new-device      Authenticate new device/browser.
  -r, --run-localhost   Run the listener with the server on localhost only (default behaviour).
  -R, --run-all         Run the listener with the server on all interfaces.
  -c, --configure       Interactively configure the program.
  -p PORT, --port PORT  Port in which the website will run. Default: 5000
```

Let's go deeper into the arguments.

`-h, --help` shows helps page of Ununsend and exits.

`-v, --version` shows the current version of Ununsend you are running.

`-D, --new-device` Ununsent supports viewing unsent messages on browsers and also updates dynamically as new messages get unsend. However, to protect user privacy, users must authenticate the browser they want to view the message in. To authenticate a browser you have to enter this command (e.g: `ununsend --new-device`). After running this command you will a given some links (number depends on the number of networks you are connected to) like `http://127.0.0.1:5000/auth?token=0d5b11....`. If you want to view the messages on the same PC, use the link with `127.0.0.1` on it. If you want to view your messages over the network (e.g: another pc over the home router) then select the appropriate network link.
Visiting the link will authenticate the browser and the link will be invalid for further use.

`-r, --run-localhost` run Ununsend on localhost only. This will not expose your Ununsend server to the network. But only the browsers on the PC you are running ununsend on can access the messages. ***This the default, if you run Ununsend without any argument.***

`-R, --run-all` run Ununsend on all networks. This will expose your Ununsend server to the network (e.g: devices connected to your home network). But they will see this message if they are not authenticated before.

![Unauth Message](https://i.imgur.com/pVRFfMd.png)

This is helpful when you want to access your messages on another device over the home network.

`-c, --configure` before Ununsend can show you unsent messages, you have to configure it first. You can configure it using this argument. We will be talking about it on the [next page](https://github.com/rafiibrahim8/ununsend/wiki/Configuring-Ununsend).

`-p PORT, --port PORT` you can specify the port on which the web server will run. By default, it will run on port 5000. You can choose a port between 1025 and 65535.
