## SUID

SUID makes it so the owner of the file will be the effective user within the Linux File Permissions. 

This can be set with a `sudo chmod u+s file_name`

![image](https://github.com/seabar24/SEC-335/assets/71162295/a27c92c3-94ba-4f28-82c9-7a996c7a63d8)

This example script can show who the effective user is when running [effective_user.c]()

We can use the following command to search for SUID files within Linux:
```
find / -perm -4000 2>/dev/null
```

![image](https://github.com/seabar24/SEC-335/assets/71162295/8bf6895b-cae8-4d3c-874e-44104ec65265)

As we can see, the `effective_users` script that we have an SUID Flag set for is within this list.

## World Writable

World Writable files are dangerous if they need to be secured files as they are globally writable. 

In this example below, we can use the find command to lookup World Writable files with the `/etc` directory:
```
find /etc -perm -o+w 2>/dev/null
```

![image](https://github.com/seabar24/SEC-335/assets/71162295/5dc59bc6-b82e-47d8-82aa-5854b4297c56)

In this example, I also used `grep` to find the `/etc/test.txt` as it's a REALLY long list to go through.

## Commands

- `find / -perm -4000 2>/dev/null` - Finds SUID files
- `find / -perm -o+w 2>/dev/null` - Finds World Writable Files

## Exploiting Nancurunir
