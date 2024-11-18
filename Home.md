The research in this wiki will mostly (exclusively?) be based on the OLED55CX9LA model (firmware 04.50.90).

## Known bugs

- arping and ping in nettools probably allow shell injection


## sysrq_shell backdoor

There's a backdoor for the magic sysrq key.
It appears to be <kbd>x</kbd> and will launch /usr/sbin/sysrq_shell in a root shell.
sysrq_shell will pause lginput2 and start a root shell.


## Hidden menus

- InStart (via ssap / service remote)
- EzAdjust (via ssap / service remote)
- Host Diagnostics: (11111 on program tuning) https://youtu.be/GI041r_670Y?t=194
- Various settings: (Mute 3 times) https://youtu.be/GI041r_670Y?t=99
- HDMI Settings override: (1113111 on picture select mode) https://youtu.be/GI041r_670Y?t=136
- Hotel mode: https://www.youtube.com/watch?v=51lAdeSt5Pg
- VRR Info: (Green button 7 times) https://youtu.be/GI041r_670Y?t=80


## URL collection

- https://gist.github.com/Informatic/1983f2e501444cf1cbd182e50820d6c1
- https://gist.github.com/aabytt/bddbb1bcf031a050d89a89aeee3a6737
- https://gist.github.com/throwaway96/b171240ef59d7f5fd6fb48fc6dfd2941
- https://gist.github.com/throwaway96/827ff726981cc2cbc46a22a2ad7337a1
- https://gist.github.com/throwaway96/40a62e93fcd9c148edddb899b0cd47ae
- https://www.webosbrew.org/
- https://www.webosbrew.org/rooting/#can-i-root-my-tv
- https://webostv.developer.lge.com/develop/tools/sdk-introduction
- LG GPL code releases: http://opensource.lge.com/product/list?page=&ctgr=005&subCtgr=&keyword=oled55cx9LA&schType=
- https://www.bitdefender.com/en-us/blog/labs/vulnerabilities-identified-in-lg-webos