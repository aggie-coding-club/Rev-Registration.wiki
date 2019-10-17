# VSCode Setup(In Progress)

We recommend to use VSCode for the project, as it is very flexible and will work for both Backend & Frontend. It has a variety of plugins that will assist in the developing of the project.

## Recommended Extensions

## Recommended Settings

### Running Django Server

Add this to `.vscode/launch.json` (or create if it doesn't exist). 

Pressing `F5` will automatically run the Django server. This also will allow you to set breakpoints and step through the program.


```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Django",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}\\autoscheduler\\manage.py",
            "args": [
                "runserver",
                "--noreload"
            ],
            "django": true
        }
    ]
}
```