1. Stop and disable Kumo service by executing `sudo systemctl stop kumo && sudo systemctl disable kumo`
2. Remove service file with `sudo rm /lib/systemd/system/kumo.service`
3. Now you can safely delete all Kumo files