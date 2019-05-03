The project consists of two sections:

• a mandatory section, which MUST be completed: display a prompt, parse and execute some com-
mands (see below),

• an optional section, which will only be evaluated if the mandatory section is fully functionnal.

Authorized functions: all functions included in the libC or the ncurses library.



•
•
•
•
•
•
•
spaces and tabs,

$PATH and environment,

errors and return value,

redirections (‘<’, ‘>’, ‘<<’ and ‘>>’),

pipes (‘|’),

builtins: cd, echo, exit, setenv, unsetenv,

separators: ‘;’, ‘&&’, ‘||’.

For instance, you should be able to execute the following command:

∇
Terminal

-

∼/B-PSU-210> ./42sh

42sh> cd ; </etc/hosts od -c | grep xx | wc >> /tmp/z -l
