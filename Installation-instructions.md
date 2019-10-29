1. Install [.NET Core 2.2](https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/runtime-2.2.0) on your machine
2. [Download latest Kumo release](https://github.com/Zaczero/Kumo/releases/latest) and unzip it
3. Make sure you are fine with where Kumo files are located *(you won't be able to move it without full re-installation)*
4. Open Kumo installation directory *(so you can see Kumo.dll etc. files after executing `ls` command)*
5. Make `install-service.sh` file executable using `sudo chmod +x install-service.sh` command
6. And then execute it with `sudo ./install-service.sh`
7. Configure Kumo by editing `config.json` file *([documentation](Config-documentation))*
8. Configure Nginx to work with Kumo *([tutorial](Nginx-configuration))*
9. Test your configuration with `dotnet Kumo.dll` command *(Ctrl+C to exit)*
10. Start service by running `sudo systemctl start kumo`