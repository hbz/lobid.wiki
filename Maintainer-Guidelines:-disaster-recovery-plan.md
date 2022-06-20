All services are under control of **monit**. 
If there is need to manually start services: here is a how to. 

(see how monit does it at `root@quaoar1:~#/etc/monit/conf.d/play-instances.rc`)

First, login to the server: `ssh sol@quaoar1` for production, `ssh sol@quaoar2` for stage/fallback.


## lobid-resources-alma

```
/home/sol/git/lobid-resources-alma/web/monit_restart.sh lobid-resources-alma/web start 7507 -Xmx12G,-Xms12G
```
Read https://github.com/hbz/lobid-resources/wiki/Maintaining-Alma.lobid-API for more background and hints.


## lobid-resources

```
/home/sol/git/lobid-resources/web/monit_restart.sh lobid-resources/web start 7500 -Xmx32768m,-Xms32768m
```

## lobid-organisations

```
bash  /home/sol/git/lobid-organisations/monit_restart.sh lobid-organisations start 7200 -Xms1024m,-Xmx8192m
```

## nwbib
```
/home/sol/git/nwbib/monit_restart.sh nwbib start 8000 -Xmx2048m,-Xms2048m
```

## skohub-vocabs
```
ssh lod@gaia
/bin/bash /etc/init.d/skohub-vocabs.sh start
```