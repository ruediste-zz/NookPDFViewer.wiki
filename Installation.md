First, you have to root your nook. This used to be simple, but got more and more difficult with new nook revisions.
My nook had firmware 1.5, which i could not downgrade to 1.4 using the power button pressing procedure, and a post 
10030 serial number. The following instructions are copied from [[http://nookdevs.com/Rooting_1.5_on_any_hardware]], cleaned up and improved.

***

This method of rooting works for software v1.5, on the newest nook hardware revision. It is also known to work on 1.4 and some older hardware revisions. Unlike the other rooting methods, this one involves an element of luck -- it takes advantage of a memory-corrupting bug in the web browser, and its success depends on the current contents of the memory which depends on more variables than we can control. As such, the method requires a little bit of patience.

# Preparation

You will need to install the official [http://developer.android.com/sdk/index.html Android platform tools] to get the **adb** Android remote-control software. You don't have to install any of the other SDK components, only the latest revision of the platform tools.

Your nook needs to be connected to a wireless access point, and the PC that you installed **adb** on must have direct (non-firewalled) access to the nook's IP address in order to make an **adb** connection. Find out what your nook's current IP address is by going into the Wi-fi configuration and selecting the wireless network you're currently connected to. You will need this IP address for the next step.

# Enabling adbd 

This is the part that requires some persistence. Open the nook's web browser and navigate to the web site
[[adb.html || NookPDFViewer/adbd.html]] 
[http://goonies.be/~neilk/adbd.html](http://goonies.be/~neilk/adbd.html). (You can also download this HTML file, save it on your SD card, and navigate to **file://system/media/sdcard/adbd.html**. A copy is located in the git repository.)

When you load this web page, the browser will crash. (It may automatically reload itself a few times first.) When it crashes, it 'might' enable **adbd**. Try to make a connection, by running the following command on your PC (from a command shell -- **adb** has no GUI at the moment):

    adb connect <nook's IP>

One of two things will happen:

* You will get the message 'unable to connect to <ip address>:5555'. In this case, restart your web browser and load the web page again (from the history). You may have to do this a dozen times or more, so keep at it! (You can also navigate to http://goonies.be/~neilk/, set a bookmark, and edit the bookmark to point to 
http://goonies.be/~neilk/adbd.html). It is not unusual that you have to repeat this step more than 10 times, but it's usually less than 30 times.
* You will get the message 'connected to <ip address>:5555'. Success!

== Getting root access ==

You got the web browser to launch **adbd* and now you have a higher level of access to your nook; but you only have the privilege level of the web browser's user, **system**. To install software and to to start **adbd** when the nook reboots, you'll need to get root access.

You can download just what you need here on the wiki: [[foo|NookPDFViewer/Rageagainstthecage.zip]]. This zip file contains a file called <tt>ratc.bin</tt>. According to the author's instructions, this is how you use it:

    adb push ratc.bin /sqlite_stmt_journals
    adb shell
    $ cd /sqlite_stmt_journals
    $ /system/bin/chmod 0777 ./ratc.bin
    $ ./ratc.bin
(several lines of output follow -- don't do anything, a few seconds later <tt>adb</tt> will disconnect you)
 adb kill-server
 adb connect <nook IP>
 adb shell
 #

If you see the '#' prompt after the last <tt>adb shell</tt> command, that means it worked. Proceed quickly to the next step, since this exploit has been known to crash the device shortly after use, and now that you have root, you want to configure your nook to start up with <tt>adbd</tt> running.

=== If that didn't work ===

Sometimes, this exploit fails -- either the <tt>adb connect</tt> command will fail or the <tt>adb shell</tt> command will give a '$' prompt instead of a '#'. In the second case you can try starting over from the <tt>./ratc_bin</tt> step; in the first, the only choice is to start over from the beginning. In both of these cases I have found it necessary to do a hard reboot of the nook (hold down the power button for 4 seconds, until the e-ink screen goes blank to shutdown, then hold it down again to boot) since the exploit leaves the system in an unstable condition, especially if it fails.

If your nook becomes unstable too quickly, the following procedure may work more reliably (it worked for me). Once you get the non-root shell:

 adb pull /init.rc
 (edit the file as per "keeping root access" below)
 adb push ratc.bin /sqlite_stmt_journals
 adb shell
 $ cd /sqlite_stmt_journals
 $ /system/bin/chmod 0777 ./ratc.bin
 $ ./ratc.bin
(several lines of output follow -- don't do anything, a few seconds later <tt>adb</tt> will disconnect you)
 adb connect <nook IP>
 adb push init.rc /


RageAgainstTheCage was made by [http://c-skills.blogspot.com/2010/08/droid2.html c-skills] and Android Exploid Crew, credit where due. The source can be found at: [http://stealth.openwall.net/xSports/RageAgainstTheCage.tgz]

-PhoenixSoftware
Always, Mine Says Access Denied, When Im Pushing Something...
i cant push the init.rc it just access denies

== Keeping root access ==

Now that you have root access, the first thing you should do is edit the <tt>/init.rc</tt> file to reconfigure your nook to start <tt>adbd</tt> with root access on every reboot. Download the file with:

 adb pull /init.rc

Edit this file with a plain text editor and make a change around line 432. It says:

 service adbd /sbin/adbd
     disabled

Change 'disabled' to 'enabled,' save, and push this version to your nook:
 adb push init.rc /

You're set! You may want to reboot your nook now because the exploit in the previous step can leave the system in a precarious state which is likely to use the battery up quickly.
