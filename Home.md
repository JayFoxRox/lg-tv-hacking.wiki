The research in this wiki will mostly (exclusively?) be based on the OLED55CX9LA model (firmware 04.50.90).


## Bootloader

According to hellobox on openlgtv discord, the bootloader is "lxboot for LX SoCs; otherwise uboot"


## Firmware reverse engineering

- You can get most previous firmwares on the korean website **FIXME**
- For some models you can also get them on other websites or some russian telegram channel **FIXME**
- You can use https://github.com/openlgtv/epk2extract to extract the firmware image

The kernel base is probably ffffffc000088000.

## Interesting interfaces

- TCP Port 3000 / 3001: SSAP / com.webos.service.secondscreen for smart-phone remote control

    There might even be a bluetooth variant of this **FIXME**
    See https://github.com/throwaway96/webos-ssap-web/blob/master/demo.js

- TCP Port 9761 / IP Control / tvlink-network-proxy

    See https://github.com/WesSouza/lgtv-ip-control/blob/main/packages/lgtv-ip-control/src/classes/LGTV.ts#L40

- USB export / import of settings to `GlobalClone00001.TLL` etc.

- control4 [?] **FIXME**

    https://www.control4.com/blog/55/home-automation-technologies/ claims this is zigbee - I doubt it. Will have to check out the SSDP and their driver.

- USB Storage (including Thumbnail generation)

- Access USB


## Interesting folders

- /etc/palm/schemas/
    Contains some outdated schema for luna calls
- /usr/palm/applications/
    Contains the JS applications (not run as root?)
- /usr/palm/services/
    Contains the JS services (run as root?)
- /usr/share/luna-service2/
    Contains the ACG / trust level stuff
- /usr/share/ls2/roles/
    More trust level stuff
- /etc/palm/db/
    db8 kinds
- /etc/palm/luna-downloadmgr/
    Contains the regex for allowed downloads.
    Additionally, the code will disallow ".." in the `targetDir`.
    `targetFilename` also has some restrictions **FIXME**
- /usr/palm/services/com.webos.service.secondscreen.gateway/interfaces/
    Mapped functions for ssap
- /usr/palm/services/com.webos.service.secondscreen.gateway/permission-types/
    Permission types for ssap (unsigned permissions ignore anything with "SECURE")


## Acroynms

- sm = security manager
- sam = [system?] application manager
- asm = attached storage manager
- cis = ? (roomconnect? Only in some regions)
- cbox = content box (also responsible for media indexing? had the lrc bug in DejaVuln)
- mojo = ? (media indexer?)
- bam
- utp
- mss
- drm
- sdx
- acr2
- pbs
- tnm
- asc
- msc
- fepg
- tvrm
- hdcp2
- dmr
- bosp
- ssc
- nopd
- dmost
- swue
- bsp


## Known bugs

- ssap allows alert creation because it (probably accidentally) uses `WRITE_NOTIFICATION_TOAST` instead of unused permission-type `WRITE_NOTIFICATION_ALERT` which is `SECURE` (wrong privileges)
- the android ssap app client manifest does also allow `WRITE_NOTIFICATION_ALERT` (least privileges violation)
- arping and ping in nettools probably allow shell injection (shell injection)
- memchute-ready runs script from /home/root (shell injection by arbitrary write)
- ssap server verifies clients by signature and stores them in db8, but likely also provides access to db8 (privilege escalation)

#### Accept EULA without internet

Can be done like this:

`luna://com.webos.service.apiadapter/settings/setSystemSettings`

(then only add known keys for your TV, on mine this is the following)

```
{
  "settings": {
    "eulaStatus": {
      "additional3Allowed": true,
      "additionalDataAllowed": true,
      "takeOnAllowed": true,
      "additional2Allowed": true,
      "additional1Allowed": true,
      "networkAllowed": true,
      "generalTermsAllowed": true,
      "chpAllowed": true,
      "customAdAllowed": true,
      "remoteDiagAllowed": true,
      "acrOnAllowed": true,
      "thirdPartySharingAllowed": true,
      "cookiesAllowed": true,
      "customadsAllowed": true,
      "additional5Allowed": true,
      "acrAllowed": true,
      "voice2Allowed": true,
      "voiceAllowed": true,
      "additional4Allowed": true,
      "acrGdprAllowed": true,
      "acrAdAllowed": true
    }
  }
}
```

#### Potential read-oracle

`luna://com.webos.service.apiadapter/settings/getSystemSettings`
```
{
  "keys": [
    "eulaInfoNetwork"
  ]
}
```
shows a local URL (HTML)

## AccessUSB

Some device by LG that can be used to unlock more features:

- https://habr.com/ru/articles/656565/
- https://xdaforums.com/t/lg-accessusb-webos-debug-root-access.3982339/


## sysrq_shell backdoor

There's a backdoor for the magic sysrq key (https://wiki.hevs.ch/uit/index.php5/Tools/Linux/MagicSysRqKey#Serial_ports)
It appears to be <kbd>x</kbd> and will launch /usr/sbin/sysrq_shell in a root shell.
sysrq_shell will pause lginput2 and start a root shell.

- The kernel is compiled with `CONFIG_MAGIC_SYSRQ=y` and `CONFIG_MAGIC_SYSRQ_DEFAULT_ENABLE=0x1` so it should be enabled on boot
- `/etc/sysctl.conf` pulls it to 0 via `kernel.sysrq=0`
- `/etc/systemd/system/sysctl-starfish.service` has `ExecStart=/bin/sh -euc 'echo 1 > /proc/sys/kernel/sysrq'` if `ConditionKernelCommandLine=!debugMode=5`

So there is a chance that sysrq is enabled during early booting (untested).


## Hidden menus

- InStart (via ssap / service remote), default password is 0413
- EzAdjust (via ssap / service remote), default password is 0413
- Host Diagnostics: (11111 on program tuning) https://youtu.be/GI041r_670Y?t=194
- Various settings: (Mute 3 times) https://youtu.be/GI041r_670Y?t=99
- HDMI Settings override: (1113111 on picture select mode) https://youtu.be/GI041r_670Y?t=136
- Hotel mode: (Hold settings button for about 10 seconds, past the first menu, then enter the hotel mode password (default: 1105) and press the center scrollwheel) https://www.youtube.com/watch?v=51lAdeSt5Pg
- VRR Info: (Green button 7 times) https://youtu.be/GI041r_670Y?t=80


## Open source code

- db8 userspace tools: https://github.com/webosose/db8
- LG GPL code releases: http://opensource.lge.com/product/list?page=&ctgr=005&subCtgr=&keyword=oled55cx9LA&schType=


## Official docs

- https://webostv.developer.lge.com/develop/tools/sdk-introduction
- https://www.webosose.org/docs/tools/commands/luna-send/


## URL collection

- https://gist.github.com/Informatic/1983f2e501444cf1cbd182e50820d6c1
- https://gist.github.com/aabytt/bddbb1bcf031a050d89a89aeee3a6737
- https://gist.github.com/throwaway96/b171240ef59d7f5fd6fb48fc6dfd2941
- https://gist.github.com/throwaway96/827ff726981cc2cbc46a22a2ad7337a1
- https://gist.github.com/throwaway96/40a62e93fcd9c148edddb899b0cd47ae
- https://www.webosbrew.org/
- https://www.webosbrew.org/rooting/#can-i-root-my-tv
- https://www.bitdefender.com/en-us/blog/labs/vulnerabilities-identified-in-lg-webos