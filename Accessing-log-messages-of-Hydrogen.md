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

