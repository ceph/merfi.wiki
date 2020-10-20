## Initializing a Nitrokey

This guide walks through creating a GPG keypair and uploading it to a Nitrokey.

Remember, with GPG there is a "public" key that we distribute to the world, and a "private" key that we must carefully control.

### Generating a new GPG keypair for testing

This command generates an entirely new keypair for testing purposes:
```
gpg2 --quick-generate-key "Ken Testing <kdreyer+test@redhat.com>" rsa4096 sign never
```

GPG will prompt you for a passphrase. This passphrase protects the key on disk. For testing I'm just going to use "asdf".

GPG will write the public and private keys into `~/.gnupg`.

### Checking our GPG keypair

The `-k` and `-K` options will show your public and private keys in `~/.gnupg`. Go ahead and run them to verify your public and private keys:

```
# public keys:
gpg2 -k
# private keys:
gpg2 -K
```

### Testing signing with private keyfile

Let's practice signing a simple message "hi".

We need to set this environment variable to tell gpg-agent how to prompt us for our passphrase:
```
export GPG_TTY=$(tty)
```

Now we can sign our message:
```
echo hi | gpg2 --clearsign
```

Since our private key was encrypted with our passphrase, gpg2 will spawn a "gpg-agent" process that will pop-up a prompt for a passphrase to unlock the key.

```
  ┌────────────────────────────────────────────────────────────────┐
  │ Please enter the passphrase to unlock the OpenPGP secret key:  │
  │ "Ken Testing <kdreyer+test@redhat.com>"                        │
  │ 4096-bit RSA key, ID C1851AB8A0CA6EEC,                         │
  │ created 2019-01-24.                                            │
  │                                                                │
  │ Passphrase: ****______________________________________________ │
  │                                                                │
  │         <OK>                                    <Cancel>       │
  └────────────────────────────────────────────────────────────────┘
```

I type my passphrase "asdf" here. `gpg-agent` uses that to decrypt my private key on disk, and then gpg2 prints out my signed "hi" message.

gpg-agent will cache my passphrase for a certain amount of time (configurable), so if we run `gpg2 --clearsign` again, we will not get another passphrase prompt:

```
echo hi again | gpg2 --clearsign
```

However, if you kill the gpg-agent process, you'll get the prompt again:
```
pkill gpg-agent
echo hello | gpg2 --clearsign kdreyer+test@redhat.com
```

### Backing up the keypair

Before we upload the key to the Nitrokey, it's important to backup our keypair files. The upload procedure will *move* (ie delete) the key from the main `~/.gnupg` location, and the private key will only exist on the Nitrokey if we do not make a backup copy here.

```
cp -a ~/.gnupg ~/.gnupg.backup
```

You can verify this backup's contents are good with `--homedir`:
```
gpg2 --homedir ~/.gnupg.backup -K
```

And to protect us from ourselves at this point, we'll make this backup read-only:
```
sudo chattr -R +i ~/.gnupg.backup/
```

Now onward to the Nitrokey.

### Checking the card status

You should be able to communicate with your Nitrokey on this machine. Test it like so:

```
gpg2 --card-status
```

(Review the steps at [gpg-smartcard] if this is not working.)

### changing the PINs

```
gpg/card> admin
Admin commands are allowed

gpg/card> passwd
gpg: OpenPGP card no. XXXXX detected

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 1
PIN changed.

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 3
PIN changed.

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? q

```

For the love of all you hold dear, write these PINs down, because if you enter the admin PIN wrong three times, the Nitrokey must be sent back to the factory for resetting.

## Disabling the strict PIN requirement

By default, gpg-agent will prompt us to enter the Nitrokey user PIN on *every* signing operation, which is really impractical for Ceph. You can disable this behavior with `gpg2 --edit-card`:

```
gpg2 --edit-card
gpg/card> admin
gpg/card> forcesig
gpg/card> q
```

## Uploading the private key to the Nitrokey

```
gpg2 --edit-key kdreyer+test@redhat.com
> toggle
> keytocard
```

This will prompt you `Really move the primary key? (y/N)`, because it is going to move (delete) the private key from ~/.gnupg into the Nitrokey. Hit `y` to continue.

At the next prompt, make sure our key goes into the "signature" slot:
```
Please select where to store the key:
   (1) Signature key
   (3) Authentication key
Your selection? 1
```

At the next prompt, enter the passphrase that protects the private keyfile (mine was "asdf", from above):
```
 ┌───────────────────────────────────────────────────────────────────────────┐
 │ Please enter your passphrase, so that the secret key can be unlocked for  │
 │ this session                                                              │
 │                                                                           │
 │ Passphrase: ****_________________________________________________________ │
 │                                                                           │
 │           <OK>                                           <Cancel>         │
 └───────────────────────────────────────────────────────────────────────────┘
```

Now GnuPG will prompt us for the Nitrokey's admin PIN. The factory default is "12345678", and this walkthrough is bad and does not tell you how to change this default, so let's enter "12345678" here.
```
  ┌────────────────────────────────────────────────────┐
  │ Please enter the Admin PIN                         │
  │                                                    │
  │ Number: 0005 00005036                              │
  │ Holder:                                            │
  │                                                    │
  │ Admin PIN ________________________________________ │
  │                                                    │
  │       <OK>                            <Cancel>     │
  └────────────────────────────────────────────────────┘
```

Now GnuPG will prompt us for the Nitrokey's admin PIN. The factory default is "12345678", and this walkthrough is bad and does not tell you how to change this default, so let's enter "12345678" here.

Finally the key is moved. Quit the gpg prompt with "q", saving changes with "y":
```
gpg> q
Save changes? (y/N) y
```

## Verifying your key on the Nitrokey
The output to "gpg2 -K" looks slightly different now:
```
gpg2 -K
/home/fedora/.gnupg/pubring.kbx
-------------------------------
sec>  rsa4096 2019-01-24 [SC]
      6EB829BFE5D2AC20FBF3BA06C1851AB8A0CA6EEC
      Card serial no. = 0005 00005036
uid           [ultimate] Ken Testing <kdreyer+test@redhat.com>
```

See the "Card serial no" line? That means this entry is just a reference to the Nitrokey that contains the private key material.

Test a signature with the card:

```
echo hi | gpg2 --clear-sign
```

gpg-agent will prompt us to unlock the card:

```
  ┌──────────────────────────────────────────────┐
  │ Please unlock the card                       │
  │                                              │
  │ Number: 0005 00005036                        │
  │ Holder:                                      │
  │ Counter: 0                                   │
  │                                              │
  │ PIN *******_________________________________ │
  │                                              │
  │      <OK>                        <Cancel>    │
  └──────────────────────────────────────────────┘
```

Once you enter your user PIN, the Nitrokey will sign your message "hi" and gpg2 will print the signed message to STDOUT.