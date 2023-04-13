## Forwarding a USB smartcard device to a VM

My Yubikey 4 has my GPG private key on it. In this walkthrough, I'm going to plug my Yubikey 4 into my laptop, and then forward it to a VM running on my laptop.

### Step 1: Create the guest VM

I set up a bare CentOS 7 VM on my laptop using the latest CentOS 7 cloud image. The unprivileged user on my VM is named "centos".
```
ssh centos@192.168.122.136
```

### Step 2: Ensure the hypervisor is not using the USB device

On my laptop, I'll kill my `gpg-agent` process, just to ensure that my laptop is not fighting my VM for the USB device, and stop the smartcard daemon as well:
```
pkill gpg-agent
sudo systemctl stop pcscd
```

### Step 3: Forward USB device to VM with virt-manager

I have my Yubikey plugged into my laptop, and I can see it when I run `lsusb` on my laptop:
```
lsusb
...
Bus 001 Device 019: ID 1050:0407 Yubico.com Yubikey 4 OTP+U2F+CCID
```
When I fire up `virt-manager`, I click "Add Hardware" and "USB Host Device". The Yubikey USB device is in the list, so I select it and click "Finish".

### Step 4: Verify the VM sees the USB device
When I run "lsusb" in the VM, I can see my Yubikey device now:
```
sudo yum -y install usbutils  # (for /usr/bin/lsusb)
lsusb
...
Bus 001 Device 003: ID 1050:0407 Yubico.com Yubikey 4 OTP+U2F+CCID
```

### Step 5: Install smartcard support for GPG.
You'll need the following package for GPG to talk to pcscd:
```
yum -y install gnupg2-smime
```

### Step 6: Start the smartcard daemon.
The smartcard daemon is "pcscd". Here is how to install it and start it:

```
sudo yum -y install pcsc-lite
sudo systemctl enable --now pcscd
```
You can verify it is running:
```
sudo systemctl status pcscd -l
```
There may be some error messages about `CreateChannelByNameOrChannel failed`. These do not seem to affect the behavior.

### Step 7: Allow unprivileged users to communicate to pcscd

In order to allow an unprivileged user's `gpg-agent` processes to communicate to pcscd, I had to [create the a PolicyKit rule file](https://access.redhat.com/blogs/766093/posts/1976313) at `/usr/share/polkit-1/rules.d/smartcard.rules` with the following contents:
```javascript
polkit.addRule(function(action, subject) {
    if (action.id == "org.debian.pcsc-lite.access_pcsc" &&
        subject.user == "centos") {
            return polkit.Result.YES;
    }
});

polkit.addRule(function(action, subject) {
    if (action.id == "org.debian.pcsc-lite.access_card" &&
        subject.user == "centos") {
            return polkit.Result.YES;
    }
});
```
Note: my unprivileged username was "centos" here, and yours may be different. (No need to restart pcscd or gpg-agent for this. Once the file is in place, `gpg2 --card-status` worked as a non-privileged user.)

### Step 8: Import your public key from the keyserver
This will create your `~/.gnupg` diretory, create an empty public keyring, and then import my "kdreyer" GPG public key into the keyring:
```
curl https://people.redhat.com/~kdreyer/kdreyer.asc | gpg2 --import
```
To verify that this is successful, `gpg2 -k` should now print your public key.

### Step 9: Check that gpg-agent can communicate with your card:
This command should show a screen full of information about your Yubikey:
```
gpg2 --card-status
```
Troubleshooting:
* If you see `IsClientAuthorized` errors in `systemctl status pcscd -l`, verify that your PolicyKit file is correct for your username (see earlier PolicyKit step).

### Step 10: Export the GPG_TTY environment variable
`gpg-agent` needs to know where to prompt you (via pinetry) for the PIN to unlock the key. You must set `GPG_TTY` like so:
```
export GPG_TTY=$(tty)
```

### Step 11: Test signing something
Here's how I test signing a simple "hi" message with my `kdreyer@redhat.com` key:
```
echo hi | gpg2 --clearsign -u kdreyer@redhat.com
```
You should see a GPG-signed message on STDOUT.

Troubleshooting:
* If you get an error like:
  ```
  gpg: signing failed: Inappropriate ioctl for device
  gpg: [stdin]: clear-sign failed: Inappropriate ioctl for device
  ```
  Solution: See the GPG_TTY environment variable above.

* If you find the connection to the `gpg-agent` dies, you may need to enable persistent processes for your user account. As root:
  ```
  loginctl enable-linger <user>
  ```
  You can show a list of lingering users with `ls /var/lib/systemd/linger/`

### Epilogue: Configure sha256 signing

The gnupg2 default is to use SHA1 for signatures, which is weak, and in fact apt-get will no longer process these signatures.
Edit `~/.gnupg/gpg.conf` to have this line:
```
digest-algo SHA256
```
See https://github.com/alfredodeza/merfi/issues/73 for fixing this within merfi itself.