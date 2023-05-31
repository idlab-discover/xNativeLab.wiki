Your Kubernetes cluster is not accessible to the internet. If you want to deploy and manage applications in your cluster, you need to use the VPN. Each Fed4FIRE user gets an individual VPN configuration. Do not share this config with other users.

> Note: each cluster has an _internal_ and _external_ network. The VPN gives you access to the _external_ network of the cluster. Pods running inside of Kubernetes are only accessible from the _internal_ network by default. To learn how to make services accessible to the external network, see TODO.

You can [download the VPN config file from the CloudNativeLab user interface](https://practicum.cloudnativelab.ilabt.imec.be/Network). After downloading the config file, follow these tutorials to connect your computer to the VPN.

* [Connect an Ubuntu Desktop.](#ubuntu-desktop-client)
* [Connect an Ubuntu Server.](#ubuntu-server-client)
* [Connect a macOS Desktop.](#macos-desktop-client)
* [Connect a Windows Desktop.](#windows-desktop-client)

<a name="ubuntu-desktop-client"></a>
## Connect an Ubuntu Desktop

First, you need to install OpenVPN support:

```bash
sudo apt install network-manager-openvpn-gnome
```

After adding this, reboot your computer. After rebooting, you can add the VPN using Settings.

1. Open the "Settings" app.
2. Go to the "Network" tab and click on the `+` symbol next to "VPN".

   > <img src="https://raw.githubusercontent.com/idlab-discover/CloudNativeLab/main/images/vpn-ubuntu-setting-new-vpn.png" width="600" />
3. Choose **"Import from file..."**

   > <img src="https://raw.githubusercontent.com/idlab-discover/CloudNativeLab/main/images/vpn-ubuntu-settings-import-from-file.png" width="500" />

4. Choose the config file you just downloaded.
5. Go to the IPv4 tab and enable the check box `Use this connection only for resources on its network`.

   > <img src="https://raw.githubusercontent.com/idlab-discover/CloudNativeLab/main/images/vpn-ubuntu-settings-no-gw.png" width="500" />

5. Click "Add" to add the VPN.

   > <img src="https://raw.githubusercontent.com/idlab-discover/CloudNativeLab/main/images/vpn-ubuntu-settings-add.png" width="500" />

After adding the VPN, you can start it either from this Settings panel or by clicking on the applet in the top-right corner of your screen and enabling the VPN from the slide-down menu.

> <img src="https://raw.githubusercontent.com/idlab-discover/CloudNativeLab/main/images/vpn-ubuntu-enable.png" />

<a name="ubuntu-server-client"></a>
## Connect an Ubuntu Server

Use the following instructions to connect an Ubuntu server to the VPN. Replace `<client-name>.openvpn` with the name of the config file you downloaded.

```bash
sudo apt install openvpn
sudo openvpn --config <client-name>.ovpn
# Use the following command if you want to use the DNS settings that the OpenVPN server pushes
sudo openvpn --config <client-name>.ovpn --script-security 2 --up /etc/openvpn/update-resolv-conf --down /etc/openvpn/update-resolv-conf
```

<a name="windows-desktop-client"></a>
## Connect a Windows Desktop

1. Install OpenVPN Connect Client for Windows: https://openvpn.net/client-connect-vpn-for-windows/
1. Start the program.
1. Choose to import a profile from a file.
1. Choose the file you just downloaded.
1. Start the VPN

<a name="macos-desktop-client"></a>
## Connect a macOS Desktop

1. Install OpenVPN Connect Client for macOS: https://openvpn.net/client-connect-vpn-for-mac-os/
1. Start the program.
1. Choose to import a profile from a file.
1. Choose the file you just downloaded.
1. Start the VPN