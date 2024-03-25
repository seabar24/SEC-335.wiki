## Seclists
First we will be installing [seclists](https://www.kali.org/tools/seclists/) which is a security assessment tool with wordlists to test against systems.

Installing `seclists` with the following command:
```
sudo apt install seclists
```

Next, we will be tailing the last 3 entries from both `/etc/passwd` and `/etc/shadow` from the `peregrin.took@10.0.5.21` account as this will allow for elevated privileges.

![image](https://github.com/seabar24/SEC-335/assets/71162295/e5dd581a-da8e-46f2-bbdc-9c8c4385ac1f)

I then copied the output from the `peregrin.took@10.0.5.21` and pasted both into [etc_passwd.txt](https://github.com/seabar24/SEC-335/blob/Home/week6/etc_passwd.txt) and [etc_shadow.txt](https://github.com/seabar24/SEC-335/blob/Home/week6/etc_shadow.txt) on my kali box.

### Hashing Algorithms

To determine the hashing algorithm used within `/etc/shadow` we can see that between the username and `rounds` within the output, there is `$6$`. This delineates what hashing algorithm is being used for the passwords. For this example, `$6$` would be SHA-512.

Hashing Alogrithms:

- `$1$`: `MD5`
- `$2a$`: `Blowfish`
- `$2y$`: `Blowfish`
- `$5$`: `SHA-256`
- `$6$`: `SHA-512`

Further breaking down the output of `/etc/shadow` we can see the `salt` and `hased salt+password`. Salts and hashed salts+passwords are what is used to encrypt a password as to not have it be in plain text but still be decrypted when signing in.

In this example below, the `red` highlighted is the typically the `salt` and the `green` highlighted is the `hashed` part:

![image](https://github.com/seabar24/SEC-335/assets/71162295/32f01238-d471-4bb3-9035-bfa30b9fe1b2)
 
## John the Ripper
For this next part of password cracking, we will be using a tool called [John the Ripper](https://www.kali.org/tools/john/). This takes `unshadowed.txt` files, which is a the hashed files of `/etc/passwd` and `/etc/shadow` and attempts password cracking using a wordlist.

To begin we will use the `unshadow` command to create a `unshadowed.txt` file from our `etc_passwd.txt` and `etc_shadow.txt`. The following command will do so:
```
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
```

Then, we used the following John the Ripper command to start our password cracking:
```
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```
- `wordlist`: Sets the wordlist to be used against unshadowed.txt

## Hashcat

## Reflection