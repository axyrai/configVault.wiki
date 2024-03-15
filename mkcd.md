Whenever we had to create a directory and move into it you would probably do the following steps

**_mkdir dirName_**

**_cd dirName_**

At one point of time we all might have thought life would have been easier if we could make a directory and directly move into it. 
Well this is not directly possible but a little tweak would do the job

Add the following snippet the bashrc file
```
mkcd()
{
  mkdir -p --"$1" &&
    cd -P -- "$1"
}
```
Now mkcd is the new command to replacing mkdir and cd.

Usage: **_mkcd dirName_**

https://github.com/axyrai/configVault/blob/main/mkcd/mkcd.sh

