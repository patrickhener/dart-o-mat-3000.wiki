# Introduction
Hello and welcome.

If you made it here you might be interested in building an automated dart scorer which will use two webcams and hardware like an raspberry pi to count dart scores thrown to a steel darts board.

This project is intended to give you the opertunity to track your game status on a web interface.

It is programmed using python flask and python flaskIO for websockets.

# Intended usage scenario
This Scoreboard is intended to be used with a steel darts board in a cabinet. The cabinet has two cameras attached. They are directed to the scoreboard in a different angle. In some recognition software it will be from above and in other software it will be from the front.
On top the cabinet there will be a monitor showing the actual scoreboard.
The raspberry pi will be in a local network (best with access to the internet). This local network will be reachable from a smartphone (best achieved using wifi).

After the boot up of the Pi it will display a webbrowser with the corresponding index page in fullscreen mode.
For the setup of the autorun script within the Pi see [Setup Autostart](https://github.com/patrickhener/dart-o-mat-3000/wiki/setupAutostart).
Then you will have to scan the provided qr code with your mobile phone. You will be redirected to the game setup page.

As soon as a game has started the monitor on top of the cabinet will display the game scores.
