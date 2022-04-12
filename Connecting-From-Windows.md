## Generating Keys
1. Open a terminal. Can do this by pressing `⊞ Win`+`R` and then entering `cmd` in the dialogue box.
2. Enter `ssh-keygen` in the terminal. This will create a new authentication key pair for SSH.
3. The terminal will prompt you for a file name and password.
4. There should now be a public key and private key in `C:\Users\[Username]`.
5. Create a `.ssh` folder in `C:\Users\[Username]` if one does not already exist.
6. Move both key files into `.ssh`.
7. Send the public key to line manager who will in turn supply an IP address for the Ubuntu machine.

## SSHing in
1. Connect to the STFC VPN.
2. Enter `ssh [FED-ID]@[IP address]` in the terminal followed by your FED-ID password when prompted.
3. Once connected, a config file should be added to the `.ssh` folder. Disconnect from the Ubuntu machine for now by closing the terminal.

## Connecting Through Visual Studio Code
1. Download Visual Studio Code (VSC).
2. Install the "Remote - SSH" extension for VSC through the Extensions tab.
3. Once installed, a green box should appear at the bottom left of the window.
4. Click the green box and select "Open SSH Configuration File" from the drop-down menu.
5. Select the config file in `.ssh`.
6. Make sure the config values for "HostName" and "User" are correct
7. Click the green box again but this time select "Connect Current Window to Host" from the drop-down menu.
8. Select the available IP address.
9. An integrated terminal should open within VSC which is connecting to the Ubuntu machine. Enter you password like before when prompted.
10. From here follow the steps for the [Autoreduction code installation](https://github.com/ISISScientificComputing/autoreduce/wiki/Start-here-(getting-the-code---installation)).
