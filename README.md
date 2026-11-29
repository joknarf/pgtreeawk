[![Joknarf Tools](https://img.shields.io/badge/Joknarf%20Tools-Visit-darkgreen?logo=github)](https://joknarf.github.io/joknarf-tools)
[![Build and Release Packages](https://github.com/joknarf/pgtreeawk/actions/workflows/release.yml/badge.svg)](https://github.com/joknarf/pgtreeawk/actions/workflows/release.yml)
[![Shell](https://img.shields.io/badge/shell-bash%203.x%2b%20-blue.svg)]()
[![Licence](https://img.shields.io/badge/licence-MIT-blue.svg)](https://shields.io/)
[![Packages](https://img.shields.io/badge/Packages-%20rpm%20|%20deb%20|%20pkg%20|%20apk%20|%20brew%20-darkgreen.svg)](https://github.com/joknarf/pgtreeawk/releases/latest)

# pgtree
Unix process hierachy tree display for specific processes (kind of mixed pgrep + pstree)
Same features as [joknarf/pgtree](https://github.com/joknarf/pgtree) but most portable, as no python needed

## pre-requisites
* bash
* awk (any version)

## Features

* display process tree (parent + children) and optionnally threads
* filter process/threads tree using pgrep options / pattern
* limit tree to processes and their children
* customize ps fields to output
* can send kill or kill -9 to processes and their children
* watch process tree 
* supports all unix/linux/macos
* interactive TUI live filtering

## Demo interactive mode
![pgtree_interactive](https://github.com/user-attachments/assets/0ba84ce7-f758-4aa7-806f-89c651b9993a)



The purpose is to have the tool working out of the box on any Unix box.

Should work on any Unix that can execute :
```
# /usr/bin/pgrep 
# /usr/bin/ps ax -o pid,ppid,stime,user,ucomm,args
```

if `pgrep` command not available (AIX), pgtree uses built-in pgrep (`-f -i -x -u <user>` supported).

`-T` option to display threads only works if `ps ax -T -o spid,ppid` / `pgrep -w` available on system (ubuntu/redhat...)

_pgtree Tested on various versions of RedHat / CentOS / Ubuntu / Debian / Suse / FreeBSD / ArchLinux / MacOS / Solaris / AIX including old versions_

_(uses -o fname on Solaris)_

## Examples
show all parents and children of processes matching `bash`

<img alt="# pgtree bash" src="https://user-images.githubusercontent.com/10117818/91555007-7d69a900-e930-11ea-98a2-8d81b7fdf0d3.png" width="850px">

show processes matching `bash` and their children

<img alt="# pgtree -c bash" src="https://user-images.githubusercontent.com/10117818/91555156-c15cae00-e930-11ea-9479-7c9b2c7b249e.png" width="850px">

kill all `sh` processes of user joknarf and their children

<img alt="#pgtree -k -u joknarf -x sh" src="https://user-images.githubusercontent.com/10117818/91555424-48aa2180-e931-11ea-8f19-6054458aa79c.png" width="850px">

Customize ps output fields:

<img width="719" alt="image" src="https://user-images.githubusercontent.com/10117818/215278250-83440d9c-f1a1-4ac7-afa5-db4f1b1c6395.png">

Put default options in PGTREE env variable:
```
# export PGTREE='-1 -O %cpu,stime -C y'
# pgtree
```

Use watch utility to follow process tree:
```
# pgtree -W bash
```
![image](https://user-images.githubusercontent.com/10117818/215317322-7df4559c-ccf4-41f6-b008-55d1fc8f0bb7.png)

## Demo

![pgtree](https://github.com/user-attachments/assets/9e47439b-e212-48d0-9f5e-1347dbfe3bea)


## Install
FYI, the `pgtreeawk/pgtree` is standalone and can be directly copied/used anywhere without any installation (interactive mode needs `selector` file)

install using famous plugin manager [thefly](https://github.com/joknarf/thefly):
```
# fly add joknarf/pgtreeawk
```

or use your prefered method according to your OS:

```
brew install joknarf/tools/pgtree
```

```
sudo dnf install https://github.com/joknarf/pgtreeawk/releases/latest/download/pgtree.rpm
```

```
curl -OL https://github.com/joknarf/pgtreeawk/releases/latest/download/pgtree.deb
sudo dpkg -i pgtree.deb
```

```
curl -OL https://github.com/joknarf/pgtreeawk/releases/latest/download/pgtree.apk
sudo apk add --allow-untrusted pgtree.apk
```

```
curl -OL https://github.com/joknarf/pgtreeawk/releases/latest/download/pgtree.pkg
sudo installer -pkg pgtree.pkg -target /
```

## Usage
```
# pgtree -h
    usage: pgtree [-W|-M] [-RIya] [-C <when>] [-O <psfield>] [-c|-k|-K] [-1|-p <pid1>,...|<pgrep args>]

    -M : interactive mode
    -I : use -o uid instead of -o user for ps command
         (if uid/user mapping is broken ps command can be stuck)
    -c : display processes and children only 
    -k : kill -TERM processes and children
    -K : kill -KILL processes and children
    -y : do not ask for confirmation to kill
    -R : force use of internal pgrep
    -C : color preference : y/yes/always or n/no/never (default auto)
    -w : tty wrap text : y/yes or n/no (default y)
    -W : watch and follow process tree every 2s
    -a : use ascii characters
    -T : display threads (ps -T)
    -O <psfield>[,psfield,...] : display multiple <psfield> instead of 'stime' in output
                   <psfield> must be valid with ps -o <psfield> command

    by default display full process hierarchy (parents + children of selected processes)

    -p <pids> : select processes pids to display hierarchy (default 0)
    -1 : display hierachy children of pid 1 (not including pid 0)
    <pgrep args> : use pgrep to select processes (see pgrep -h)

    found pids are prefixed with ▶
```
