The normal RCON server is a light implementation of the telnet protocoll and works with the Windows telnet client or Putty in RAW mode.

If you want to actually send commands to the server via scripts, the minimal RCON is probably the better option.

```php
<?php
	sendCommand("127.0.0.1", "1234","changeme","shutdown");

	function sendCommand($ip, $port,$password,$command){
		$socket = @fsockopen($ip, $port,$errno,$errmsg) or die ($errmsg);
		fputs ($socket, $password."|".$command);
		$buffer = fread($socket,8);
		fclose($socket);
		return $buffer === "true";
	}
?>
```