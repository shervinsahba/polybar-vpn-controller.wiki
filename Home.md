# polybar-module-vpn wiki

The module should be set up for Mullvad VPN users. For other VPN's, please check out these parameters in `vpn_module.sh`. Replacing the commands on the right with the appropriate calls from your VPN's API may suffice to swap VPN services.

```
# Set commands for your VPN. Setup for Mullvad as is.
VPNCOMMAND_CONNECT="mullvad connect"
VPNCOMMAND_DISCONNECT="mullvad disconnect"
VPNCOMMAND_STATUS="mullvad status"
VPNCOMMAND_RELAY_SET_LOCATION="mullvad relay set location"

# TODO maybe change these for VPNs beside Mullvad
VPN_STATUS="$($VPNCOMMAND_STATUS | cut -d' ' -f3)"	# Connected/Connecting/... 
CONNECTED=Connected   
CONNECTING=Connecting 
```

Feel free to open an Issue or Pull Request if you set up commands for other VPN's and want to see them incorporated in the Wiki or code itself.