# Frequently asked questions

## Using iReload

### What is iReload?

It's an internal ballistics simulation program. You typically use it for handloading.

### Is it the same as GRT or QuickLOAD?

No. But it was created with GRT in mind and Gordon's Reloading Tool was the main inspiration for it. You can say this application is supposed to be a continuation of GRT's idea.

Without Gordon and his enormous contribution to the shooting world, this software would not exist, simple as that.

### What's the difference between GRT and iReload then? Should I just continue to use GRT?

More platforms to support (macOS, Android, iOS, iPadOS).

Some small bug fixes.

Improvements, like synchronization of data between your devices, or importing from newer Garmin chronographs.

Access to additional model estimates, including powders that never had a published model before.

You absolutely can continue to use GRT. It will provide you an additional option to check.

### Does it use GRT or QuickLOAD code or data?

No. Neither program is open source, and with the untimely passing of Gordon (1975-2022), getting their sources is not an option. It's written from scratch and doesn't use any data shipped with those programs. You can import that data if you want and if you have those apps installed.

### What is it written in?

C#, Perl, and a little bit of Python.

### Was AI used for it?

As of December 2026, the only code being written by humans is coding interviews for new jobs. So the answer is yes. Claude Fable 5.2 and Claude Opus 5.5 were used in creating this software.

The answers in this FAQ were written by a human.

### Can it use GRT plugins?

Yes! GRT plugins have a well-documented protocol, so it was easy to implement.

### Is iReload free?

iReload desktop and Android apps are free. A future iOS app may have a nominal price. The iOS beta is free.

There are also no ads, no personal information selling, or anything like that.

### Is it open source?

The sources for the application will be released on GitHub when the beta testing period is over.

Full data for the models will not be released publicly. You wouldn't be able to recalculate the models because those use privately submitted data and some copyrighted information, so it cannot be published until the copyright expires.

### How was "iReload fit" data calculated?

The data was calculated and estimated based on propellant and projectile manufacturer manuals with published data. Over 200,000 loads were analyzed, over 39,000 charges with measured pressures and velocities were used, and tens of millions of simulated shot calculations were performed to fit the powder model to make sure the iReload estimates come close to published velocities and pressure.

### I don't feel like using "iReload fit" data

That's totally fair. You can always import GRT data and use it instead. You actually should, just to check different estimates, and don't forget to always check the manufacturer's manuals.

### Can I use iReload's results as load data?

Not really. iReload's results are computer predictions, not the officially published load data. They may not be the same in real life.

Always use manufacturer manuals and double-check everything you do. Don't even blindly trust manuals. For example, during the powder model calculations, some mistakes and typos were found in existing manuals. Some pressure values in PSI were just simple multiplication of CUP pressures by some number. You should really be careful with all this and use multiple sources to confirm what you're doing. You only have 10 digits at most on your hands after all.

### Do I need Gordon's Reloading Tool or QuickLOAD installed?

No, unless you plan to import the data. Yes, if you do, but only during the import stage.

But see above about using multiple sources for verification.

### Can I open my GRT loads?

Yes, you can import and export your GRT loads.

### How do I move my loads between my computer, tablet, and phone?

You need a desktop version to act as a server (Windows, macOS, or Linux).

Then, start sharing and all devices on the same network (say, connected to the same Wi-Fi) will be able to synchronize the data between devices.

You can also designate one computer to be the server, and it will allow syncing as long as iReload is open there. You can also do it with multiple computers if you like to complicate things.

Imagine that you have an iMac as your main computer in your office room, a Windows laptop in your garage next to a reloading press, and a phone you take with you to the range.

You can import your GRT loads using a Windows laptop, synchronize everything to your iMac, make the iMac your new server, and then open your phone and synchronize everything there as well. Now, your iMac would be the master server for all your data, and other devices and computers will be able to get data back and forth.

Note that iPhone and iPad may not find your server automatically; you may need to type the IP address manually. Usually, they do find it without a problem. 

### Which systems does iReload run on?

Windows 7 SP1, Windows 8.1, Windows 10, Windows 11.

macOS 12 Monterey and higher, both Intel and Apple silicon.

Linux, both x64 and arm64, with a graphical desktop, like Debian 12 or newer, or Ubuntu 22.04 or newer. Any release since 2018, like Debian 10 or Ubuntu 18.04, may work too, but that's not confirmed. Alpine and other distros built on musl are not supported. 

Android 7.0 and higher (most likely anything released after 2016).

iOS/iPadOS 15.0 and higher (iPhone 6s / SE (1st gen) and newer; iPad Air 2, iPad mini 4, iPad (5th gen), and every iPad Pro).

### Where are my data and loads kept?

Locally on your computers and phones. Nothing is shared "in the cloud"; the data never leaves your home network, unless you personally choose to share it somewhere else.

You can submit your data with velocity measurements to make models better, but it's completely optional.

### Why can't I download iReload in my country?

Either your country is an enemy to the Western world, or there's a geolocation bug.

### How do I report a problem or suggest a feature?

Create a GitHub issue at <https://github.com/stro/iReload/issues>.

## Submitting measurements

### What is submit.ireload.net for?

It's a website where you can submit your loads with measurements that include chronograph data, so they can be used to calibrate the powder model. More measurements mean better model data for everyone.

Its usage is completely optional.

### What happens to the measurements I submit?

They will get verified and potentially used to recalibrate the powder model in the next versions of the software.

### Is my data shared with anyone?

Nope, with two exceptions: your IP address is sent to proxycheck.io to check the location, and the sign-in emails for submissions go through an email server. That is also optional and only used during submissions. Check <https://ireload.net/privacy/> for more information. 

### Which measurements are useful?

Proper barrel length, outside temperature, exact sizes (COAL, etc.), and properly measured velocities.

### How do I sign in?

Type your email address and open the link you receive in the mail. There are no passwords or passkeys or anything like that. Use File -> Submit measurements.

### "Submit measurements" is grayed out, why?

You need a ladder load with at least two velocity measurements for that ladder, otherwise the data has almost no use.

### Can I submit from my phone or tablet?

No: submitting is done from iReload on a computer. The phone and tablet apps send nothing except the sync with your own computer.

### How do I delete a submission or my account?

Log in using your email, then click the button to delete your data. You can either delete a single submission or your whole account along with all submitted data. 

### Why can't I sign in from my country or through a VPN?

See the "Why can't I download iReload in my country?" answer above. VPN and proxy submissions are also blocked for the same reason.
