---
subtitle: The basics of basic pupper setup
title: Mini pupper
---

  ---- ------------------------------------------------------------------
       It's important to start early!

  ---- ------------------------------------------------------------------

Plug in and turn on your mini-pupper

1.  Make sure you have the necessary equipment:

    -   Mini-hdmi to hdmi adapter

    -   RPI 4 psu

    -   5W battery charger

    -   Mouse/keyboard

    -   Monitor

    -   Minipupper robot

    -   micro-SD card

```{=html}
<!-- -->
```
1.  Change hostname to your teams name or color:

    1.  Press the \[Super\] key on your keyboard and type in "settings"
        and press enter

    2.  Navigate to the submenu "Sharing" and change the computer name.

    3.  Enable "remote login" and "remote desktop". It should look
        roughly like
        this:![](Setup-Images/media/image1.png){width="6.5in"
        height="2.843089457567804in"}

    4.  Reboot the Raspberry Pi.

```{=html}
<!-- -->
```
1.  Enable X forwarding:

    1.  Press \[CTRL\] + \[ALT\] + \[T\] on your keyboard to bring up
        the terminal

    2.  Enter "sudo ln -s /home/ubuntu/.Xauthority /root/.Xauthority"
        This bridges the host files for user and root.

    3.  Enter "xhost +" this enables access from any external client.

2.  Network acces:

    1.  You should already have access to the internet, but if you
        don't:

        1.  Ask a teacher or assistant teacher for the relevant
            credentials

    ```{=html}
    <!-- -->
    ```
    1.  In the top right corner of the desktop, click "select wireless
        network"

    2.  This should bring up a menu where you can find the relevant
        network

    3.  When it asks, type in the relevant password.

    4.  If there is any trouble, don't hesitate to ask for help.
