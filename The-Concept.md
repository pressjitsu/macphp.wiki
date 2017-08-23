MacPHP (pronounced _mek-pff_ :trollface:) is a PHP extension that provides a mandatory access control between an individual PHP file and the underlying system calls that it ends up being the source of. Think Content-Security-Policy but for PHP scripts. Think AppArmor, SELinux, TOMOYO but for PHP scripts.

By controlling which calling script chain can read and/or write specific files, open connections to specific addresses or execute a specific executable, we should be able to mitigate absolutely any type of PHP malware, some zero-days, and other cases where a PHP file begins misbehaving.

All "unconfined" files are confined to nothing by default. They are unable to require files, open sockets, execute anything. If a piece of malware is uploaded it cannot do much except use built in PHP functions. Reading /etc/passwd - bzzz, MacPHP won't allow that.

What about a file that was confined to a specific ruleset and it's infected? Rulesets include a file hash checksum (md5). Once the file is modified it's back to having the default ruleset ("unconfined", unable to do anything unless specified in a default).

Thus, new files, modified files become instantly inert.

A WordPress plugin would never need to read /etc/passwd, given a zero-day LFI exploit an attacker won't be able to read that file because no MacPHP rule would ever whitelist a PHP file with read grants to /etc/passwd. Another similar case:

_test.php_
```php
function include_page() {
    require 'templates/' . $_GET['page'];
}
```

Classic... but fear not! MacPHP does not whitelist config.php to be readable by test.php, nothing will happen in case of exploit.

RFI? Portscanning? Spam? If a file is not allowed specific outbound connections on specific IPs (or ranges) it's completely pointless. MacPHP will not allow this.

## Configuration

Format to be determined, although syntax compatibility with AppArmor would be nice. Configuration should contain:

1. specific filepath (e.g. /path/to/www/wp-config.php)
2. a hash guaranteeing file integrity
3. whitelist rules

## Rules

1. `inherit` a ruleset (for example wp-core-ruleset would contain a maintained configuration, recipe)
2. `/path/to/file r|w|x` read, write, execute permissions on a specific file or directory (support pattern matching)
3. `0.0.0.0/0:80,443-500` allow connection to IP ranges, ports

## Modes

MacPHP can run in learning mode and enforce mode. Learning mode will complain about rule infringement into a log file but allow the script to do its thing. Useful for configuration development. Enforce will log infringements and not allow them at all.

## Challenges

1. This is C (or maybe Rust w/ FFI? :rofl:)
2. This needs to be compiled, and deployed by sysadmins.
3. Management requires root (or privileges to restart PHP or Apache when using mod_php).
4. Configuration files. Lots of them. And for every little change you might need to review, rebuild the configs. Your DevOps will "thank" you ;)