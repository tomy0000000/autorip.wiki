## Setup

1. Clone this repo

```shell
git clone https://github.com/tomy0000000/autorip.git ~/Music/autorip
cd autorip
```

2. Install `abcde`

```shell
sudo apt update
sudo apt install -y abcde
```

3. Install `dbxcli`

```shell
wget https://github.com/dropbox/dbxcli/releases/download/v3.0.0/dbxcli-linux-amd64 \
    -O /usr/local/bin/dbxcli &&
    chmod +x /usr/local/bin/dbxcli
```

4. Place `abcde`'s config

```shell
ln -s ~/Music/autorip/.abcde.conf ~
```

or

```shell
cp .abcde.conf ~
```

5. Place `udevadm` rules

Make sure to change the username in the rule file.

```shell
sudo ln -s ~/Music/autorip/90-cd-insert.rules /etc/udev/rules.d/
sudo chmod 644 /etc/udev/rules.d/90-cd-insert.rules
```

or

```shell
sudo cp 90-cd-insert.rules /etc/udev/rules.d/
sudo chmod 644 /etc/udev/rules.d/90-cd-insert.rules
```

6. Reload udev rules

```shell
sudo udevadm control --reload-rules
```

7. Setup authentication of `dbxcli`

```shell
dbxcli account  # and complete the flow
```

To Remove the auth token, run

```shell
dbxcli logout
```

or just remove `~/.config/dbxcli/auth.json`

8. Test the setup: Insert a CD and check if everything works

⚠️ Your device may vary. You might need to change the device ID and trigger rule to trigger the script properly.

Use the following command to observe the status change of your CD player.

```shell
udevadm monitor
```

Then, edit the rule file. You can temporarily change the permission bits

```shell
sudo chmod 777 90-cd-insert.rules
```

make the edit, and change it back

```shell
sudo chmod 644 90-cd-insert.rules
```

Finally, reload the rules

```shell
sudo udevadm control --reload-rules
```

Sometimes it might be helpful to check `udev`'s log

```shell
journalctl -b -u systemd-udevd
```