### Git: How to download a tarball of the repository

You may use the command 
```
wget https://github.com/BenMql/coral/archive/v1.1.9.tar.gz
```
where `v1.1.9` refers to any tag, and should be replaced by the last published tag. This is particularly useful when the cluster you use has limited access to the web (and no access to github). If this case, you can download a tarball on your desktop machine, and then `scp` this file to the cluster.