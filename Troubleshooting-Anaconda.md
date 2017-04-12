## Installing Anaconda

### `pip` Problems

*Problem*: When running `pip install PACKAGE_NAME` you receive a permissions error ending with:

```nohighlight
PermissionError: [WinError 5] Access is denied: 'C:\...'
```

*Solution*: Run Git Bash as an Administrator. Right-click on the Git Bash icon and select *Run as Administrator*. Repeat the `pip install` command.

## `virtualenv` Problems

*Problem*: When running `pip install virtualenv` the file `virtualenv.exe` is not found.

*Solution*: Find a friend that has installed Anaconda successfully and ask them to send you a copy of their `virtualenv.exe` file. Since email filters can often strip `.exe` files, we recommend sharing via Dropbox or another service.

*Problem*: When running `virtualenv venv` the command seems to execute, but no virtualenv is created.

*Solutions*: Reinstall pip:

```nohighlight
$ pip uninstall virtualenv
$ pip install virtualenv
```

