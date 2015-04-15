If you want your server to auto restart, instead of auto shutdown, create a .bat file in the directory where your Unturned.exe is and have your shortcut you use to start the server point to your bat file instead.  Make sure that make it is set executable too.

`  :unturned`

  `echo (%time%) Unturned started.`

  `Unturned.exe -nographics -batchmode +<secureserver/insecureserver/lanserver>/<servername>`

  `echo (%time%) WARNING: Unturned closed or crashed, restarting.`

  `ping 1.1.1.1 -n 1 -w 10000 >nul`

  `goto unturned`