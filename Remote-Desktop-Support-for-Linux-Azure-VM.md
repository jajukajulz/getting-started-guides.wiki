### **Install Desktop Environment (Optional)**

The desktop is now ready to be used but we still have no place to display it since no monitor is connected to the VM. 

- Install a VNC server for displaying the desktop over the network.

```jsx
$sudo apt-get install vnc4server
```

### Other - To install RDP Support on Linux VM (Optional)

To install RDP support on Linux VM, we will use SSH to install *xrdp.* We will also need to make sure there is a desktop UI installed on the Linux VM so RDP will work once installed. *lxde* package is recommended as it is simple and lightweight.

- Make sure package lists are all up to date:

```jsx
$sudo apt-get update
```

- Install a Desktop graphical UI (User Interface):

```jsx
$sudo apt-get install lxde -y
```

- Install RDP support:

```
$sudo apt-get install xrdp -y
```

- Start up *xrdp* on the VM:

```
$/etc/init.d/xrdp start
```