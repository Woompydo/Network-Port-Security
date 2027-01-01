This documentation will guide you through configuring port security. Port security restricts which devices can connect to a physical switch port using a cable by checking their MAC addresses.

## Step 1: Setting Up the Devices

We'll add some basic devices, including two laptops and a switch. Each laptop will demonstrate a different type of security violation. What's that, you may ask? Well, there are three types of security violations that I'll explain to you.

- **Protect**: Blocks traffic from unauthorized devices but keeps the switch port active.
- **Restrict**: Blocks unauthorized traffic and records the violation, usually by increasing a counter and sending a log message.
- **Shutdown**: Disables the switch port when a security violation occurs. The port must be reactivated before it can work again.

Protect and Restrict are quite similar. Both block traffic from unauthorized devices, but Restrict also records the violation. In other words, Restrict offers an additional feature compared to Protect. So, we'll focus on testing the Shutdown and Restrict violation modes.

<img width="410" height="236" alt="image" src="https://github.com/user-attachments/assets/c01e1bdd-3087-4d65-9f8f-610ae4b5f940" />

In the image above, we have a switch, two PCs, and another PC that will attempt to attack the switch port.


## Step 2: Configuring the PC & Switch

### PC

Make sure to configure the PCs first by assigning them IP addresses. Then, verify that you can send PDUs between the PCs connected to the switch. Why do we do this? Because we want the switch to learn the MAC addresses of the connected devices. 

### Switch
We'll be using Sticky to automatically add the learned MAC addresses to the switch's port security configuration. However, there are two ways to do this:

**Sticky**: This allows the switch to learn MAC addresses automatically and add them to the port security configuration. We'll use this method because it's simpler.

**Manual**: This requires us to manually enter the MAC addresses into the switch's port security configuration.

Now, we'll configure the switch to enable port security on the two ports connected to our PCs. We'll use the switch's CLI to do this. Here's how:

<img width="347" height="176" alt="image" src="https://github.com/user-attachments/assets/18e512e4-560d-4a47-9ead-17c4c9e1e7c4" />

Now there's some command lines that I should tell you that's important for configuring the port security, let's take a look at each line...

- `Switch(config-if)# switchport mode access`, this command configures the switch port to operate in access mode, allowing it to connect to an end device (such as a PC or printer) and assign it to a single VLAN.

<sub>Note: A VLAN (Virtual Local Area Network) is a logical network that separates devices into different groups within the same physical network.</sub>

- `Switch-1(config-if)# switchport port-security mac-address sticky`, this command enables sticky MAC address learning, allowing the switch to automatically learn and save the MAC address of the connected device.

- `Switch-1(config-if)# switchport port-security violation shutdown`, this command configures the switch to shut down the port if an unauthorized device connects or a port security violation occurs.

## Step 3: Verification


Now, let's get the switch to automatically learn and store the MAC addresses. To do this, we need to ping the PCs from each other. If the ping is successful, you should see a table like this.


<img width="254" height="86" alt="image" src="https://github.com/user-attachments/assets/001bf0fe-5dae-4efd-95f1-90fa0325960c" />


After that, we can now test Port Security! Disconnect the Ethernet cable from one of the PCs and replace it with a new one connected to the attacker PC. Make sure you use the same Ethernet port that we secured. Then, use the attacker's CLI to ping the other protected PC. If everything is configured correctly, the protected PC should not receive any packets from the attacker PC.


<img width="371" height="151" alt="image" src="https://github.com/user-attachments/assets/d7c8f404-f27a-4c94-b35d-aaa9dc88ebbe" />

And there we go! That's the basics of Port Security and how to set it up. Have fun with your projects!

