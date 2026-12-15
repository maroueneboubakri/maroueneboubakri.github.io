---
title: EBCTF 2013 - WEB200 - Writeup
tags: [ctf, web]
---

Hi!

Challenge WEB200 “Hipster NoSQL hangout”
We found a place where the hipster NoSQL admins hang out and share their secrets. We understood this new cutting edge technology is very secure, can you break in?

By googling these commands (listed on the login page), we can identify the database system used.

PSUBSCRIBE, PUBSUB, PUBLISH, PUNSUBSCRIBE, SUBSCRIBE, UNSUBSCRIBE, DISCARD, EXEC, UNWATCH, WATCH, MULTI, EVAL, EVALSHA, ECHO, BGREWRITEAOF, BGSAVE, CLIENT, CONFIG, DEBUG, MONITOR, SAVE, SHUTDOWN, SLAVEOF AND SLOWLOG

It is Redis (REmote DIctionary Server), a key-value store.

Now we inject some values in the login form. The pair foo/bar gives "User not found".

<!--more-->

We try to inject some special characters. With foo+bar as username and bar as password, we get:

Our open source, BSD licensed, advanced key-value store returned an error: -ERR wrong number of arguments for 'get' command

At this point we have a useful piece of information (the execution of a command), which makes us think of a CRLF injection: we can append additional, malicious commands to queries.

Let's try with "foo%0D%0Aping" as login and "bar" as password: http://54.217.3.87:5000/?&action=login&username=foo%0D%0Aping&password=bar

Nice, here we get new information: User found however the SHA-1 hash in the database does not match the SHA-1 hash of the password you provided.

Good :D We have a "valid login" but we are missing a valid password (one whose SHA1 hash is equal to the SHA1 stored in the db), so we have to try to inject more commands to disclose it.

The list of commands supported by Redis is available here: http://redis.io/commands

All commands which seem to be dangerous are disabled (EVAL, EVALSHA...), but there is an interesting command: SCRIPT LOAD

Command description: Load a script into the scripts cache, without executing it. After the specified command is loaded into the script cache it will be callable using EVALSHA with the correct SHA1 digest of the script, exactly like after the first successful invocation of EVAL.

This command returns the SHA1 digest of the script added into the script cache.

Let's try to inject it (the script passed as argument is a Lua script).

Login: %0D%0Ascript+load+return
Password: bar

The result of the execution: Our open source, BSD licensed, advanced key-value store returned an error: -ERR wrong number of arguments for 'get' command 63143b6f8007b98c53ca2149822777b3566f9241

Yes :D We got another useful piece of information for the injection, which lets us bypass the password test, since 63143b6f8007b98c53ca2149822777b3566f9241 is the SHA1 hash of "return".

Now all that is left is to organize our injection values like this :D

Login: foo%0D%0Ascript+load+return
Password: return

Congrats, the flag is: ebCTF{de26ceb319c7636f09adf6238e7fd606}

;)


