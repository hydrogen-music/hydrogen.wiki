The log messages of Hydrogen do help us _a lot_ when debugging your issues. Especially when it comes to crashes or problems during startup.

You can tell Hydrogen to create them by starting the application as described below and than just copy & paste all output into your issue.

## macOS and Linux

Open a **terminal** and start Hydrogen using the following command

```bash
hydrogen -VDebug
```

## Windows

Open the **Command Prompt** 

![Screenshot (3)](https://github.com/hydrogen-music/hydrogen/assets/14164547/f228ae9b-94fb-411f-b5e7-235ffd056f89)

and enter the following command:

```cmd
start /b "" "C:\Program Files\Hydrogen\hydrogen.exe" --verbose "DEBUG"
```

![Screenshot (4)](https://github.com/hydrogen-music/hydrogen/assets/14164547/196b9771-470e-4e75-a04f-c0f331800da7)

## OS-independent

You can also set the log level and open the log form within Hydrogen. If you struggle with the approaches above, this might be your way to go. However, since the log level is not set from the beginning you might miss some important messages during startup.

1. Set the log level

![Debug Level](https://github.com/hydrogen-music/hydrogen/assets/14164547/b65be562-d1e8-41ce-a4ff-85dcd8d2641c)

2. Try to reproduce the behaviour you want to report

3. Open the log

![Log File](https://github.com/hydrogen-music/hydrogen/assets/14164547/1d6561fa-0488-4f07-9236-6dbe3e3221dc)
