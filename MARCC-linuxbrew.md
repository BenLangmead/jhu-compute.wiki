THESE INSTRUCTIONS DO NOT WORK

RECOMMEND YOU MAKE DO WITH WHATEVER IS POSSIBLE WITH `module`

To install linuxbrew on MARCC:

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"
cd $HOME/.linuxbrew/bin
for i in g++ g++-5 g++-5.2 ; do ln -s -f /cm/shared/apps/gcc/5.2.0/bin/g++ ${i} ; done
for i in gcc gcc-5 gcc-5.2 ; do ln -s -f /cm/shared/apps/gcc/5.2.0/bin/gcc ${i} ; done
cd
brew install glibc
```
