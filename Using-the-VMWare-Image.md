# Using the VMWare FreeMED Image

1.  Download the [VMware player](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0) from VMware download site.
2.  Install the player.
3.  Download the [FreeMED-VMware image](https://drive.google.com/file/d/0B0se5mbYKcOST2NLU0NvOWU4WlU/view) from Google Drive: 
You will see a message that the file can’t be previewed. Just click on the blue Download button. You will then see that the Google cannot perform a virus scan on this file because it is too large.  Click on “Download Anyway”.  This is a 2GB file and will take a little while to download.
4. If your Operating System is MSWindows, [download WinRar](http://www.google.com/url?q=http%3A%2F%2Fwww.win-rar.com%2Fdownload.html%3F%26L%3D0&sa=D&sntz=1&usg=AFQjCNF_3MtV_iaeXJU1obCoM8zjUfGD5Q). Install WinRar after you have downloaded it
5. If you are using Linux, decompress the image file with: ```tar jxvf FreeMED-VMware-Image.tar.bz2```                                                              If you are using MSWindows, make sure you have installed WinRar and then double-click on the downloaded FreeMED-VMware-Image.tar.bz2 file to decompress it.
5. Open the VMware Player and click on Open a Virtual Machine. Double click on the Debian 7.x 64-bit folder to open this folder and then click on the Open button when the Debian 7.x64-bit.vmx file is highlighted.
6. You will see a message stating that the image may have been copied or imported.  State that you copied it.  If this does not work, state that you imported it
7.  While in the VMware Player, highlight the image you have just installed and then click on “Virtual Machine” in the top bar
8.  Then click on Virtual Machine Setting
9.  Click on “Network Adapter” and then put a dot in front of “Bridged: Connected directly to the physical network” and then click on “Save”
10. Now click on Play virtual machine which will open the Debian-FreeMED image.
11. Put the mouse over the black field in the opened image and left click
12. Log into the image with User: eswaran and Password: arumugam
13. Once you are logged into the image, type: ```sudo -s```
14. Now type: ```cd /usr/share/freemed```
15. Then type: ```git pull``` to add any updates to FreeMED since the image was created
16. Now type ```ifconfig```
17. You will now see in the ‘eth0’ section: ```inet addr: 192.168.1.11```                                                                                                 This number will probably be different in your system
18. To return to your Operating System after having been working in the Debian image, click on the Ctrl-Alt keys together
19. In your Operating System, open a browser and navigate to: http://192.168.1.11/freemed  (be sure use the number you see in step 15)
20. Log into freemed with User: root and Password: MoonShot11
21. Remember that you are the root administrator and can destroy FreeMED functionality.  Learn about adding users with limited access permissions.
22. To close the  VMware image, put you mouse over the black screen in the image and then type: ```sudo shutdown -h now```
23. Post questions at https://groups.google.com/forum/#!forum/freemed-support
