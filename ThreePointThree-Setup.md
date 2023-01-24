My learnings attempting to start contributing to the sapphire project. if you are reading this, then i likely was able to do _something_

I jump between wsl and windows powershell shit through the doc because some things just had to be done in powershell, but my job is linux 

# step 1: getting the game
I am going to start contributing to the current fastest moving branch in the project, `ThreePointOh` (or `ThreePointThree` if they got there). 

## Patch files
The game does delta updates via patch files with sometimes moving the base download version. The current base download version is H2017.06.06.0000.0001, sometime in stormblood, too old for `ThreePointOh` dev, so we have to download the delta patches from the server ourselves and apply them with something. Likely the SE patcher can do it for us but i didn't look into it. instead lets use the wonderful launcher `XIVLauncher`

## getting the patch files 
[from this gist](https://gist.github.com/Cryotechnic/5e550cfd361d2f751d7f86c78dbc29c8)

[other useful patch links](https://gist.github.com/xx-mage-xx/5d719114a50903b14b672e55336678f5)

[these are all the ones you want](https://gist.github.com/xx-mage-xx/7d7bab085f8c7760ab15cb60571ae3a9)

or [thaliak](https://thaliak.xiv.dev/)

to check links
```
url=$1
if curl --output /dev/null --silent --head --fail "$url"; then
  echo "URL exists: $url"
else
  echo "URL does not exist: $url"
fi
```

### Doing the thing
[results](https://gist.github.com/xx-mage-xx/f69d87a8983cdde5c9e4cc5a87b03ace)

[patches.txt](https://gist.github.com/xx-mage-xx/2748d569b883bd89272ff3ea7d290190)

[download_patches.py](https://gist.github.com/xx-mage-xx/f389c7185d97cb2a9a7d55b09d7009a5)
```
for patch in $(cat ~/patches.txt); do mkdir -p "$(dirname $patch)"  ; done
args=""; while read -u 3 -r file1 && read -u 4 -r file2; do args="$args -f  http://patch-dl.ffxiv.com/$file1 $file2 "; done 3<~/patches.txt 4<~/patches.txt
python3 ~/download_patches.py $args
```

```
 gci E:\ffxiv\patches -recurse


    Directory: E:\ffxiv\patches


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         1/21/2023   6:56 PM                boot
d-----         1/21/2023   6:56 PM                game


    Directory: E:\ffxiv\patches\boot


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         1/21/2023   7:11 PM                2b5cbc63


    Directory: E:\ffxiv\patches\boot\2b5cbc63


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         1/21/2023   8:22 PM        1742552 D2013.06.18.0000.0000.patch


    Directory: E:\ffxiv\patches\game


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         1/21/2023   8:31 PM                4e9a232b


    Directory: E:\ffxiv\patches\game\4e9a232b


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         1/21/2023   8:24 PM     1498700671 D2013.06.29.0000.0000.patch
-a----         1/21/2023   8:24 PM     1499233123 D2013.06.29.0001.0000.patch
-a----         1/21/2023   8:31 PM     1498710404 D2013.06.29.0002.0000.patch
-a----         1/21/2023   8:24 PM     1498837531 D2013.06.29.0003.0000.patch
-a----         1/21/2023   8:24 PM     1338394725 D2013.06.29.0004.0000.patch
-a----         1/21/2023   8:24 PM     1499488272 D2013.08.09.0000.0000.patch
-a----         1/21/2023   8:24 PM     1104799732 D2013.08.09.0001.0000.patch
-a----         1/21/2023   8:23 PM     1109561688 D2013.11.26.0000.0002.patch
-a----         1/21/2023   8:25 PM     1499965706 D2013.12.05.0000.0000.patch
-a----         1/21/2023   8:24 PM      536825180 D2013.12.05.0001.0000.patch
-a----         1/21/2023   8:24 PM      682380696 D2014.03.06.0000.0002.patch
-a----         1/21/2023   8:26 PM     1370456092 D2014.05.12.0000.0002.patch
-a----         1/21/2023   8:26 PM     1354814256 D2014.05.27.0000.0000.patch
-a----         1/21/2023   8:24 PM       14290027 D2014.06.21.0000.0001.patch
-a----         1/21/2023   8:26 PM     1499810701 D2014.06.25.0000.0000.patch
-a----         1/21/2023   8:24 PM       11623769 D2014.06.25.0001.0000.patch
-a----         1/21/2023   8:25 PM      565120022 D2014.10.03.0000.0002.patch
-a----         1/21/2023   8:26 PM     1499999037 D2014.10.17.0000.0000.patch
-a----         1/21/2023   8:25 PM       74222565 D2014.10.17.0001.0000.patch
-a----         1/21/2023   8:26 PM     1372945182 D2015.02.10.0000.0001.patch
-a----         1/21/2023   8:25 PM      347123426 D2015.05.20.0000.0002.patch
-a----         1/21/2023   8:27 PM     1499889857 D2015.05.26.0000.0000.patch
-a----         1/21/2023   8:27 PM     1499987140 D2015.05.26.0001.0000.patch
-a----         1/21/2023   8:27 PM      801468542 D2015.05.26.0002.0000.patch
-a----         1/21/2023   8:26 PM      481251195 D2015.07.25.0000.0002.patch
-a----         1/21/2023   8:27 PM     1031856541 D2015.10.27.0000.0001.patch
-a----         1/21/2023   8:26 PM       35695740 D2015.11.14.0000.0001.patch
-a----         1/21/2023   8:26 PM       21522682 D2015.11.28.0000.0001.patch
-a----         1/21/2023   8:27 PM      821798528 D2016.02.08.0000.0001.patch
-a----         1/21/2023   8:26 PM       50172626 D2016.03.16.0000.0001.patch
-a----         1/21/2023   8:26 PM       45277444 D2016.03.25.0000.0001.patch
-a----         1/21/2023   8:27 PM      837717550 D2016.05.21.0000.0001.patch
-a----         1/21/2023   8:27 PM      122145410 D2016.07.05.0000.0001.patch
```


# step 2: Installing the game
1. install XIVQuickLauncher
2. powershell window to the install dir
    * AppData\Local\XIVLauncher
3. this mess
```
$o=(Get-Content .\patches.txt | ForEach-Object{$p=$_.ToString().Split('/')[0]; (Resolve-Path "$pwd\patches\$_").Path})-join " "; $o="install " + $o + " E:\ffxiv\ffxiv3.3\$p"

Start-Process -FilePath C:\Users\mattG\AppData\Local\XIVLauncher\XIVLauncher.PatchInstaller.exe -ArgumentList $o
```
  * This forks to the background so check your process list for XIVLauncher.PatchInstaller.exe

4. [file hashes](https://gist.github.com/xx-mage-xx/40c61dbd9470efeacaf4ebd71f923510)
