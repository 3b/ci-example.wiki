```
2021-12-13T16:13:23.3153363Z Found online and idle hosted runner in the current repository's organization account that matches the required labels: 'windows-latest'
2021-12-13T16:13:23.4186868Z Waiting for a Hosted runner in the 'organization' to pick this job...
2021-12-13T16:13:24.3386816Z Job is waiting for a hosted runner to come online.
2021-12-13T16:13:29.7603298Z Job is about to start running on the hosted runner: GitHub Actions 6 (hosted)
2021-12-13T16:13:32.4599693Z Current runner version: '2.285.1'
2021-12-13T16:13:32.4627957Z ##[group]Operating System
2021-12-13T16:13:32.4628756Z Microsoft Windows Server 2019
2021-12-13T16:13:32.4629141Z 10.0.17763
2021-12-13T16:13:32.4629545Z Datacenter
2021-12-13T16:13:32.4629954Z ##[endgroup]
2021-12-13T16:13:32.4630362Z ##[group]Virtual Environment
2021-12-13T16:13:32.4630885Z Environment: windows-2019
2021-12-13T16:13:32.4631294Z Version: 20211207.2
2021-12-13T16:13:32.4632095Z Included Software: https://github.com/actions/virtual-environments/blob/win19/20211207.2/images/win/Windows2019-Readme.md
2021-12-13T16:13:32.4633175Z Image Release: https://github.com/actions/virtual-environments/releases/tag/win19%2F20211207.2
2021-12-13T16:13:32.4633825Z ##[endgroup]
2021-12-13T16:13:32.4634327Z ##[group]Virtual Environment Provisioner
2021-12-13T16:13:32.4634808Z 1.0.0.0-master-20211123-1
2021-12-13T16:13:32.4635234Z ##[endgroup]
2021-12-13T16:13:32.4636779Z ##[group]GITHUB_TOKEN Permissions
2021-12-13T16:13:32.4637974Z Actions: write
2021-12-13T16:13:32.4638394Z Checks: write
2021-12-13T16:13:32.4638807Z Contents: write
2021-12-13T16:13:32.4639200Z Deployments: write
2021-12-13T16:13:32.4639669Z Discussions: write
2021-12-13T16:13:32.4640057Z Issues: write
2021-12-13T16:13:32.4640455Z Metadata: read
2021-12-13T16:13:32.4640832Z Packages: write
2021-12-13T16:13:32.4641258Z Pages: write
2021-12-13T16:13:32.4641645Z PullRequests: write
2021-12-13T16:13:32.4642163Z RepositoryProjects: write
2021-12-13T16:13:32.4642715Z SecurityEvents: write
2021-12-13T16:13:32.4643129Z Statuses: write
2021-12-13T16:13:32.4643618Z ##[endgroup]
2021-12-13T16:13:32.4645905Z Secret source: Actions
2021-12-13T16:13:32.4646716Z Prepare workflow directory
2021-12-13T16:13:32.5623500Z Prepare all required actions
2021-12-13T16:13:32.5631921Z Getting action download info
2021-12-13T16:13:32.8131822Z Download action repository 'msys2/setup-msys2@v2' (SHA:0a19883714c587a4f75d479876152499999eb6ea)
2021-12-13T16:13:34.1703740Z Download action repository 'actions/checkout@v2' (SHA:ec3a7ce113134d7a93b817d10a8272cb61118579)
2021-12-13T16:13:34.5418243Z Download action repository 'actions/cache@v1' (SHA:70655ec8323daeeaa7ef06d7c56e1b9191396cbe)
2021-12-13T16:13:35.8432962Z ##[group]Run msys2/setup-msys2@v2
2021-12-13T16:13:35.8433631Z with:
2021-12-13T16:13:35.8433961Z   path-type: inherit
2021-12-13T16:13:35.8434297Z   msystem: MINGW64
2021-12-13T16:13:35.8434620Z   update: false
2021-12-13T16:13:35.8434928Z   install: false
2021-12-13T16:13:35.8435224Z   pacboy: false
2021-12-13T16:13:35.8435535Z   release: true
2021-12-13T16:13:35.8435861Z   location: RUNNER_TEMP
2021-12-13T16:13:35.8436317Z   platform-check-severity: fatal
2021-12-13T16:13:35.8436729Z ##[endgroup]
2021-12-13T16:13:36.6776709Z ##[group]Downloading MSYS2...
2021-12-13T16:13:39.1276264Z [command]C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe "(Get-FileHash D:\a\_temp\62d12461-1ef5-4d4b-971a-2516335187e5 -Algorithm SHA256)[0].Hash"
2021-12-13T16:13:40.0635508Z 971F247546D1C7F92E711650136004A4F54119CE3131FE558112E24D69D0D352
2021-12-13T16:13:40.1300514Z ##[endgroup]
2021-12-13T16:13:40.1319768Z ##[group]Extracting MSYS2...
2021-12-13T16:13:40.1321800Z [command]C:\hostedtoolcache\windows\msys2-installer\0.0.20211130\x64\base.exe -y
2021-12-13T16:13:40.5308161Z 
2021-12-13T16:13:40.5310372Z 7-Zip SFX 21.03 ZS v1.5.0 R2 (x64) : Copyright (c) 1999-2021 Igor Pavlov, 2016-2021 Tino Reichardt : 2021-10-05
2021-12-13T16:13:40.5311974Z 
2021-12-13T16:13:40.5312760Z Extracting archive: C:\hostedtoolcache\windows\msys2-installer\0.0.20211130\x64\base.exe
2021-12-13T16:13:40.5313810Z --
2021-12-13T16:13:40.5314459Z Path = C:\hostedtoolcache\windows\msys2-installer\0.0.20211130\x64\base.exe
2021-12-13T16:13:40.5315109Z Type = 7z
2021-12-13T16:13:40.5315426Z 
2021-12-13T16:13:40.7241605Z   0%
2021-12-13T16:13:40.7242523Z     
2021-12-13T16:13:40.9709336Z   1% 1388 - msys64\usr\lib\perl5\core_perl\CORE\charclass_invlists.h
2021-12-13T16:13:40.9723284Z                                                                     
2021-12-13T16:13:41.1612093Z   5% 2104 - msys64\usr\lib\terminfo\61\att4410v1-w
2021-12-13T16:13:41.1613245Z                                                   
2021-12-13T16:13:41.3640603Z   5% 3020 - msys64\usr\lib\terminfo\6b\kitty-direct
2021-12-13T16:13:41.3641586Z                                                    
2021-12-13T16:13:41.5680198Z   6% 4002 - msys64\usr\lib\terminfo\74\tw100
2021-12-13T16:13:41.5681322Z                                             
2021-12-13T16:13:41.7710105Z   6% 5036 - msys64\usr\share\bash-completion\completions\lvreduce
2021-12-13T16:13:41.7711150Z                                                                  
2021-12-13T16:13:41.9741120Z   9% 5751 - msys64\usr\share\locale\af\LC_MESSAGES\wget-gnulib.mo
2021-12-13T16:13:41.9749212Z                                                                  
2021-12-13T16:13:42.1776270Z  19% 6269 - msys64\usr\share\locale\lv\LC_MESSAGES\glib20.mo
2021-12-13T16:13:42.1777524Z                                                             
2021-12-13T16:13:42.4014685Z  27% 6633 - msys64\usr\share\locale\zh_CN\LC_MESSAGES\gnutls.mo
2021-12-13T16:13:42.4035085Z                                                                
2021-12-13T16:13:42.5983554Z  29% 7163 - msys64\usr\share\man\man1\perldiag.1perl.gz
2021-12-13T16:13:42.5984677Z                                                        
2021-12-13T16:13:42.8024567Z  30% 8106 - msys64\usr\share\man\man3\curses_trace.3x.gz
2021-12-13T16:13:42.8025612Z                                                         
2021-12-13T16:13:43.0055011Z  31% 9163 - msys64\usr\share\man\man3\Pod.Simple.SimpleTree.3perl.gz
2021-12-13T16:13:43.0056277Z                                                                     
2021-12-13T16:13:43.2228169Z  32% 10024 - msys64\usr\share\man\man3\Tcl_WinUtfToTChar.3.gz
2021-12-13T16:13:43.2229270Z                                                              
2021-12-13T16:13:43.4112540Z  33% 10657 - msys64\usr\share\mintty\lang\messages.pot
2021-12-13T16:13:43.4163554Z                                                       
2021-12-13T16:13:43.6145352Z  39% 11176 - msys64\usr\share\perl5\core_perl\pods\perldiag.pod
2021-12-13T16:13:43.6146803Z                                                                
2021-12-13T16:13:43.8180050Z  42% 11924 - msys64\usr\share\perl5\core_perl\unicore\lib\Sc\Han.pl
2021-12-13T16:13:43.8180892Z                                                                    
2021-12-13T16:13:44.0210039Z  43% 12316 - msys64\usr\share\terminfo\61\ansi+csr
2021-12-13T16:13:44.0220298Z                                                   
2021-12-13T16:13:44.2235448Z  44% 13413 - msys64\usr\share\terminfo\6d\mime-3ax
2021-12-13T16:13:44.2236123Z                                                   
2021-12-13T16:13:44.4271731Z  44% 14467 - msys64\usr\share\terminfo\76\vte-2014
2021-12-13T16:13:44.4272763Z                                                   
2021-12-13T16:13:44.6298113Z  44% 15588 - msys64\usr\share\zoneinfo\posix\America\Grand_Turk
2021-12-13T16:13:44.6304731Z                                                                
2021-12-13T16:13:44.8335095Z  45% 16677 - msys64\usr\share\zoneinfo\US\Eastern
2021-12-13T16:13:44.8335894Z                                                  
2021-12-13T16:13:45.0379308Z  53% 17171 - msys64\usr\bin\gpg-error.exe
2021-12-13T16:13:45.0380820Z                                          
2021-12-13T16:13:45.2401323Z  65% 17310 - msys64\usr\bin\msys-icudata69.dll
2021-12-13T16:13:45.2402168Z                                               
2021-12-13T16:13:45.4432391Z  76% 17340 - msys64\usr\bin\msys-psl-5.dll
2021-12-13T16:13:45.4451186Z                                           
2021-12-13T16:13:45.6811556Z  87% 17378 - msys64\usr\bin\pactree.exe
2021-12-13T16:13:45.6815335Z                                        
2021-12-13T16:13:45.6815997Z Everything is Ok
2021-12-13T16:13:45.6836309Z ##[endgroup]
2021-12-13T16:13:45.6839027Z ##[group]Disable Key Refresh...
2021-12-13T16:13:45.7370605Z [command]C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe "((Get-Content -path D:\a\_temp\msys64\etc\post-install\07-pacman-key.post -Raw) -replace '--refresh-keys', '--version') | Set-Content -Path D:\a\_temp\msys64\etc\post-install\07-pacman-key.post"
2021-12-13T16:13:46.0595772Z ##[endgroup]
2021-12-13T16:13:46.0696123Z ##[group]Restoring package cache...
2021-12-13T16:13:46.8097970Z Received 190 of 190 (100.0%), 0.0 MBs/sec
2021-12-13T16:13:46.8100352Z Cache Size: ~0 MB (190 B)
2021-12-13T16:13:46.8114327Z [command]C:\Windows\System32\tar.exe -z -xf D:/a/_temp/eb63fb61-5ea5-4266-bfb7-891df68fb963/cache.tgz -P -C D:/a/ci-example/ci-example
2021-12-13T16:13:46.8679343Z Cache restored successfully
2021-12-13T16:13:46.8690013Z Cache restore for msys2-pkgs-upd:false-conf:eb933209, got msys2-pkgs-upd:false-conf:eb933209-files:4ff15b936b8851e2caa578b90510bbe590320689
2021-12-13T16:13:46.8693194Z ##[endgroup]
2021-12-13T16:13:46.8703995Z ##[group]Starting MSYS2 for the first time...
2021-12-13T16:13:46.9201275Z [command]C:\Windows\system32\cmd.exe /D /S /C D:\a\_temp\setup-msys2\msys2.cmd -c "'uname' '-a'"
2021-12-13T16:13:47.2371288Z Copying skeleton files.
2021-12-13T16:13:47.2372555Z These files are for the users to personalise their msys2 experience.
2021-12-13T16:13:47.2373285Z 
2021-12-13T16:13:47.2373982Z They will never be overwritten nor automatically updated.
2021-12-13T16:13:47.2376603Z 
2021-12-13T16:13:47.2859512Z './.bashrc' -> '/home/runneradmin/.bashrc'
2021-12-13T16:13:47.3015342Z './.bash_logout' -> '/home/runneradmin/.bash_logout'
2021-12-13T16:13:47.3176029Z './.bash_profile' -> '/home/runneradmin/.bash_profile'
2021-12-13T16:13:47.3334727Z './.inputrc' -> '/home/runneradmin/.inputrc'
2021-12-13T16:13:47.3502341Z './.profile' -> '/home/runneradmin/.profile'
2021-12-13T16:13:47.4071906Z 'C:\Windows\system32\drivers\etc\hosts' -> '/etc/hosts'
2021-12-13T16:13:47.4394490Z 'C:\Windows\system32\drivers\etc\protocol' -> '/etc/protocols'
2021-12-13T16:13:47.4706639Z 'C:\Windows\system32\drivers\etc\services' -> '/etc/services'
2021-12-13T16:13:47.5012704Z 'C:\Windows\system32\drivers\etc\networks' -> '/etc/networks'
2021-12-13T16:13:47.7249848Z gpg: /etc/pacman.d/gnupg/trustdb.gpg: trustdb created
2021-12-13T16:13:47.7340026Z gpg: no ultimately trusted keys found
2021-12-13T16:13:48.1412597Z gpg: starting migration from earlier GnuPG versions
2021-12-13T16:13:48.2026993Z gpg: porting secret keys from '/etc/pacman.d/gnupg/secring.gpg' to gpg-agent
2021-12-13T16:13:48.2027981Z gpg: migration succeeded
2021-12-13T16:13:48.2248182Z ==> Generating pacman master key. This may take some time.
2021-12-13T16:13:48.2422503Z gpg: Generating pacman keyring master key...
2021-12-13T16:13:48.9970996Z gpg: key 892864E30DF26E6C marked as ultimately trusted
2021-12-13T16:13:48.9972091Z gpg: directory '/etc/pacman.d/gnupg/openpgp-revocs.d' created
2021-12-13T16:13:49.0302195Z gpg: revocation certificate stored as '/etc/pacman.d/gnupg/openpgp-revocs.d/4774397C7B1533F25485F80E892864E30DF26E6C.rev'
2021-12-13T16:13:49.0303309Z gpg: Done
2021-12-13T16:13:49.0477861Z ==> Updating trust database...
2021-12-13T16:13:49.0671931Z gpg: marginals needed: 3  completes needed: 1  trust model: pgp
2021-12-13T16:13:49.0673195Z gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
2021-12-13T16:13:49.2054886Z ==> Appending keys from msys2.gpg...
2021-12-13T16:13:50.2414126Z ==> Locally signing trusted keys in keyring...
2021-12-13T16:13:50.8495717Z   -> Locally signed 6 keys.
2021-12-13T16:13:50.8636284Z ==> Importing owner trust values...
2021-12-13T16:13:50.8811955Z gpg: setting ownertrust to 4
2021-12-13T16:13:50.8813150Z gpg: setting ownertrust to 4
2021-12-13T16:13:50.8813619Z gpg: setting ownertrust to 4
2021-12-13T16:13:50.8814056Z gpg: setting ownertrust to 4
2021-12-13T16:13:50.8814468Z gpg: setting ownertrust to 4
2021-12-13T16:13:50.8815176Z gpg: setting ownertrust to 4
2021-12-13T16:13:50.8973670Z ==> Disabling revoked keys in keyring...
2021-12-13T16:13:51.0094286Z   -> Disabled 2 keys.
2021-12-13T16:13:51.0246903Z ==> Updating trust database...
2021-12-13T16:13:51.0458615Z gpg: marginals needed: 3  completes needed: 1  trust model: pgp
2021-12-13T16:13:51.0469589Z gpg: depth: 0  valid:   1  signed:   6  trust: 0-, 0q, 0n, 0m, 0f, 1u
2021-12-13T16:13:51.0480993Z gpg: depth: 1  valid:   6  signed:   6  trust: 0-, 0q, 0n, 6m, 0f, 0u
2021-12-13T16:13:51.0484862Z gpg: depth: 2  valid:   6  signed:   0  trust: 6-, 0q, 0n, 0m, 0f, 0u
2021-12-13T16:13:51.0488399Z gpg: next trustdb check due at 2022-03-03
2021-12-13T16:13:51.0895555Z pacman-key (pacman) 6.0.1
2021-12-13T16:13:51.0896664Z Copyright (c) 2010-2021 Pacman Development Team <pacman-dev@archlinux.org>.
2021-12-13T16:13:51.0897473Z 
2021-12-13T16:13:51.1053710Z This is free software; see the source for copying conditions.
2021-12-13T16:13:51.1055649Z There is NO WARRANTY, to the extent permitted by law.
2021-12-13T16:13:52.1727144Z [H[2J[3J
2021-12-13T16:13:52.1727724Z 
2021-12-13T16:13:52.1728282Z ###################################################################
2021-12-13T16:13:52.1728754Z #                                                                 #
2021-12-13T16:13:52.1729172Z #                                                                 #
2021-12-13T16:13:52.1729609Z #                   C   A   U   T   I   O   N                     #
2021-12-13T16:13:52.1730037Z #                                                                 #
2021-12-13T16:13:52.1730682Z #                  This is first start of MSYS2.                  #
2021-12-13T16:13:52.1731258Z #       You MUST restart shell to apply necessary actions.        #
2021-12-13T16:13:52.1731793Z #                                                                 #
2021-12-13T16:13:52.1732219Z #                                                                 #
2021-12-13T16:13:52.1732640Z ###################################################################
2021-12-13T16:13:52.1732947Z 
2021-12-13T16:13:52.1733209Z 
2021-12-13T16:13:52.2420315Z MINGW64_NT-10.0-17763 fv-az159-574 3.2.0-340.x86_64 2021-08-02 16:30 UTC x86_64 Msys
2021-12-13T16:13:52.2472834Z ##[endgroup]
2021-12-13T16:13:52.2474772Z ##[group]Saving package cache...
2021-12-13T16:13:52.2940157Z [command]C:\Windows\system32\cmd.exe /D /S /C D:\a\_temp\setup-msys2\msys2.cmd -c "'paccache' '-r' '-f' '-u' '-k0'"
2021-12-13T16:13:53.3724120Z ==> no candidate packages found for pruning
2021-12-13T16:13:53.4189795Z [command]C:\Windows\system32\cmd.exe /D /S /C D:\a\_temp\setup-msys2\msys2.cmd -c "'paccache' '-r' '-f' '-k1'"
2021-12-13T16:13:53.8259550Z ==> no candidate packages found for pruning
2021-12-13T16:13:53.8338872Z Cache unchanged, skipping save for msys2-pkgs-upd:false-conf:eb933209-files:4ff15b936b8851e2caa578b90510bbe590320689
2021-12-13T16:13:53.8803440Z [command]C:\Windows\system32\cmd.exe /D /S /C D:\a\_temp\setup-msys2\msys2.cmd -c "'pacman' '--noconfirm' '-Scc'"
2021-12-13T16:13:54.8246849Z 
2021-12-13T16:13:54.8247952Z Cache directory: /var/cache/pacman/pkg/
2021-12-13T16:13:54.8249315Z :: Do you want to remove ALL files from cache? [Y/n] 
2021-12-13T16:13:54.8249994Z removing all files from cache...
2021-12-13T16:13:54.8250329Z 
2021-12-13T16:13:54.8250778Z Database directory: /var/lib/pacman/
2021-12-13T16:13:54.8266835Z :: Do you want to remove unused repositories? [Y/n] 
2021-12-13T16:13:54.8268615Z removing unused sync repositories...
2021-12-13T16:13:54.8318472Z ##[endgroup]
2021-12-13T16:13:54.8602043Z ##[group]Run git config --global core.autocrlf false
2021-12-13T16:13:54.8602850Z [36;1mgit config --global core.autocrlf false[0m
2021-12-13T16:13:54.8603433Z [36;1mecho "ROSWELL_INSTALL_DIR=$HOME/ros" >> $GITHUB_ENV[0m
2021-12-13T16:13:54.8603934Z [36;1mecho "$HOME/ros/bin" >> %GITHUB_PATH[0m
2021-12-13T16:13:54.8610999Z shell: D:\a\_temp\setup-msys2\msys2.CMD {0}
2021-12-13T16:13:54.8611443Z env:
2021-12-13T16:13:54.8611797Z   MSYSTEM: MINGW64
2021-12-13T16:13:54.8612251Z ##[endgroup]
2021-12-13T16:13:55.2792098Z ##[group]Run actions/checkout@v2
2021-12-13T16:13:55.2792522Z with:
2021-12-13T16:13:55.2792972Z   repository: 3b/ci-example
2021-12-13T16:13:55.2793783Z   token: ***
2021-12-13T16:13:55.2794104Z   ssh-strict: true
2021-12-13T16:13:55.2794497Z   persist-credentials: true
2021-12-13T16:13:55.2794893Z   clean: true
2021-12-13T16:13:55.2795214Z   fetch-depth: 1
2021-12-13T16:13:55.2795510Z   lfs: false
2021-12-13T16:13:55.2795823Z   submodules: false
2021-12-13T16:13:55.2796136Z env:
2021-12-13T16:13:55.2796415Z   MSYSTEM: MINGW64
2021-12-13T16:13:55.2796825Z   ROSWELL_INSTALL_DIR: /home/runneradmin/ros
2021-12-13T16:13:55.2797226Z ##[endgroup]
2021-12-13T16:13:57.3431908Z Syncing repository: 3b/ci-example
2021-12-13T16:13:57.3436560Z ##[group]Getting Git version info
2021-12-13T16:13:57.3438632Z Working directory is 'D:\a\ci-example\ci-example'
2021-12-13T16:13:57.3529600Z [command]"C:\Program Files\Git\bin\git.exe" version
2021-12-13T16:13:57.3711063Z git version 2.34.1.windows.1
2021-12-13T16:13:57.3752265Z ##[endgroup]
2021-12-13T16:13:57.3759037Z Deleting the contents of 'D:\a\ci-example\ci-example'
2021-12-13T16:13:57.3858871Z ##[group]Initializing the repository
2021-12-13T16:13:57.3868303Z [command]"C:\Program Files\Git\bin\git.exe" init D:\a\ci-example\ci-example
2021-12-13T16:13:57.4894303Z Initialized empty Git repository in D:/a/ci-example/ci-example/.git/
2021-12-13T16:13:57.4948748Z [command]"C:\Program Files\Git\bin\git.exe" remote add origin https://github.com/3b/ci-example
2021-12-13T16:13:57.5378082Z ##[endgroup]
2021-12-13T16:13:57.5379571Z ##[group]Disabling automatic garbage collection
2021-12-13T16:13:57.5389805Z [command]"C:\Program Files\Git\bin\git.exe" config --local gc.auto 0
2021-12-13T16:13:57.5611099Z ##[endgroup]
2021-12-13T16:13:57.5615307Z ##[group]Setting up auth
2021-12-13T16:13:57.5628594Z [command]"C:\Program Files\Git\bin\git.exe" config --local --name-only --get-regexp core\.sshCommand
2021-12-13T16:13:57.5854868Z [command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2021-12-13T16:13:59.7409155Z [command]"C:\Program Files\Git\bin\git.exe" config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2021-12-13T16:13:59.7638147Z [command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2021-12-13T16:14:00.2120046Z [command]"C:\Program Files\Git\bin\git.exe" config --local http.https://github.com/.extraheader "AUTHORIZATION: basic ***"
2021-12-13T16:14:00.2351517Z ##[endgroup]
2021-12-13T16:14:00.2383594Z ##[group]Fetching the repository
2021-12-13T16:14:00.2397453Z [command]"C:\Program Files\Git\bin\git.exe" -c protocol.version=2 fetch --no-tags --prune --progress --no-recurse-submodules --depth=1 origin +3e874245805d87c077d105695a977d596d7e23cf:refs/remotes/origin/master
2021-12-13T16:14:02.3680962Z remote: Enumerating objects: 11, done.        
2021-12-13T16:14:02.3687824Z remote: Counting objects:   9% (1/11)        
2021-12-13T16:14:02.3695409Z remote: Counting objects:  18% (2/11)        
2021-12-13T16:14:02.3715860Z remote: Counting objects:  27% (3/11)        
2021-12-13T16:14:02.3728876Z remote: Counting objects:  36% (4/11)        
2021-12-13T16:14:02.3734168Z remote: Counting objects:  45% (5/11)        
2021-12-13T16:14:02.3736615Z remote: Counting objects:  54% (6/11)        
2021-12-13T16:14:02.3748376Z remote: Counting objects:  63% (7/11)        
2021-12-13T16:14:02.3749424Z remote: Counting objects:  72% (8/11)        
2021-12-13T16:14:02.3750253Z remote: Counting objects:  81% (9/11)        
2021-12-13T16:14:02.3750918Z remote: Counting objects:  90% (10/11)        
2021-12-13T16:14:02.3751580Z remote: Counting objects: 100% (11/11)        
2021-12-13T16:14:02.3754727Z remote: Counting objects: 100% (11/11), done.        
2021-12-13T16:14:02.3755857Z remote: Compressing objects:  12% (1/8)        
2021-12-13T16:14:02.3756508Z remote: Compressing objects:  25% (2/8)        
2021-12-13T16:14:02.3757155Z remote: Compressing objects:  37% (3/8)        
2021-12-13T16:14:02.3757856Z remote: Compressing objects:  50% (4/8)        
2021-12-13T16:14:02.3758419Z remote: Compressing objects:  62% (5/8)        
2021-12-13T16:14:02.3759020Z remote: Compressing objects:  75% (6/8)        
2021-12-13T16:14:02.3759618Z remote: Compressing objects:  87% (7/8)        
2021-12-13T16:14:02.3760225Z remote: Compressing objects: 100% (8/8)        
2021-12-13T16:14:02.3760806Z remote: Compressing objects: 100% (8/8), done.        
2021-12-13T16:14:02.3761491Z remote: Total 11 (delta 0), reused 5 (delta 0), pack-reused 0        
2021-12-13T16:14:02.4962940Z From https://github.com/3b/ci-example
2021-12-13T16:14:02.4964104Z  * [new ref]         3e874245805d87c077d105695a977d596d7e23cf -> origin/master
2021-12-13T16:14:02.5425505Z ##[endgroup]
2021-12-13T16:14:02.5427173Z ##[group]Determining the checkout info
2021-12-13T16:14:02.5428310Z ##[endgroup]
2021-12-13T16:14:02.5429321Z ##[group]Checking out the ref
2021-12-13T16:14:02.5439278Z [command]"C:\Program Files\Git\bin\git.exe" checkout --progress --force -B master refs/remotes/origin/master
2021-12-13T16:14:02.5924795Z Branch 'master' set up to track remote branch 'master' from 'origin'.
2021-12-13T16:14:02.5926277Z Reset branch 'master'
2021-12-13T16:14:02.5968110Z ##[endgroup]
2021-12-13T16:14:02.6234231Z [command]"C:\Program Files\Git\bin\git.exe" log -1 --format='%H'
2021-12-13T16:14:02.6424662Z '3e874245805d87c077d105695a977d596d7e23cf'
2021-12-13T16:14:02.8021580Z ##[group]Run actions/cache@v1
2021-12-13T16:14:02.8022059Z with:
2021-12-13T16:14:02.8022385Z   path: ~/.roswell
2021-12-13T16:14:02.8024150Z   key: Windows-dot-roswell-sbcl-bin-5634240f2019baf83ea3fd8830f0d07ef95fc2bf0917334a55e49a48d32fcdb6
2021-12-13T16:14:02.8026489Z   restore-keys: Windows-dot-roswell-sbcl-bin-
Windows-dot-roswell-

2021-12-13T16:14:02.8027180Z env:
2021-12-13T16:14:02.8027512Z   MSYSTEM: MINGW64
2021-12-13T16:14:02.8027976Z   ROSWELL_INSTALL_DIR: /home/runneradmin/ros
2021-12-13T16:14:02.8028429Z ##[endgroup]
2021-12-13T16:14:08.7549304Z Cache Size: ~61 MB (64250516 B)
2021-12-13T16:14:08.7573379Z [command]C:\Windows\System32\tar.exe -xz -f D:\a\_temp\65e44f4e-2eac-4204-b767-71741ac50929\cache.tgz -C C:\Users\runneradmin\.roswell
2021-12-13T16:14:13.4821810Z Cache restored from key: Windows-dot-roswell-sbcl-bin-5634240f2019baf83ea3fd8830f0d07ef95fc2bf0917334a55e49a48d32fcdb6
2021-12-13T16:14:13.5017806Z ##[group]Run curl -L https://raw.githubusercontent.com/roswell/roswell/master/scripts/install-for-ci.sh | sh -x
2021-12-13T16:14:13.5019180Z [36;1mcurl -L https://raw.githubusercontent.com/roswell/roswell/master/scripts/install-for-ci.sh | sh -x[0m
2021-12-13T16:14:13.5021983Z shell: D:\a\_temp\setup-msys2\msys2.CMD {0}
2021-12-13T16:14:13.5022374Z env:
2021-12-13T16:14:13.5022687Z   MSYSTEM: MINGW64
2021-12-13T16:14:13.5023113Z   ROSWELL_INSTALL_DIR: /home/runneradmin/ros
2021-12-13T16:14:13.5023511Z   LISP: sbcl-bin
2021-12-13T16:14:13.5023945Z ##[endgroup]
2021-12-13T16:14:13.8573651Z   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
2021-12-13T16:14:13.8577111Z                                  Dload  Upload   Total   Spent    Left  Speed
2021-12-13T16:14:13.8581809Z 
2021-12-13T16:14:13.8932449Z   0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
2021-12-13T16:14:13.9029321Z 100  9529  100  9529    0     0   230k      0 --:--:-- --:--:-- --:--:--  251k
2021-12-13T16:14:13.9031625Z + set -e
2021-12-13T16:14:13.9034204Z + ROSWELL_RELEASE_VERSION=21.10.14.111
2021-12-13T16:14:13.9056491Z + ROSWELL_TARBALL_PATH=/home/runneradmin/roswell.tar.gz
2021-12-13T16:14:13.9057313Z + ROSWELL_DIR=/home/runneradmin/.roswell
2021-12-13T16:14:13.9058280Z + ROSWELL_REPO=https://github.com/roswell/roswell
2021-12-13T16:14:13.9058889Z + ROSWELL_BRANCH=release
2021-12-13T16:14:13.9059435Z + ROSWELL_INSTALL_DIR=/home/runneradmin/ros
2021-12-13T16:14:13.9060253Z + ROSWELL_PLATFORMHTML_BASE=https://github.com/roswell/sbcl_bin/releases/download/files/sbcl-bin_uri.tsv
2021-12-13T16:14:13.9061201Z + ROSWELL_SBCL_BIN_URI=https://github.com/roswell/sbcl_bin/releases/download/
2021-12-13T16:14:13.9062099Z + ROSWELL_QUICKLISP_DIST_URI=http://beta.quicklisp.org/dist/quicklisp.txt
2021-12-13T16:14:13.9062782Z + USE_LISP=sbcl-bin
2021-12-13T16:14:13.9063185Z + unset LISP
2021-12-13T16:14:13.9063679Z + LISP_IMPLS_BIN=/home/runneradmin/ros/bin
2021-12-13T16:14:13.9064337Z + LISP_IMPLS_DIR=/home/runneradmin/.roswell/impls/system
2021-12-13T16:14:13.9080092Z + '[' xtrue = xtrue ']'
2021-12-13T16:14:13.9080579Z + which sudo
2021-12-13T16:14:14.0183506Z which: no sudo in (/mingw64/bin:/usr/local/bin:/usr/bin:/bin:/d/a/_temp/setup-msys2:/c/Program Files/MongoDB/Server/5.0/bin:/c/aliyun-cli:/c/vcpkg:/c/cf-cli:/c/Program Files (x86)/NSIS:/c/tools/zstd:/c/Program Files/Mercurial:/c/hostedtoolcache/windows/stack/2.7.3/x64:/c/tools/ghc-9.2.1/bin:/c/Program Files/dotnet:/c/mysql/bin:/c/Program Files/R/R-4.1.2/bin/x64:/c/SeleniumWebDrivers/GeckoDriver:/c/Program Files (x86)/sbt/bin:/c/Rust/.cargo/bin:/c/Program Files (x86)/GitHub CLI:/c/Program Files/Git/bin:/c/Program Files (x86)/pipx_bin:/c/hostedtoolcache/windows/go/1.15.15/x64/bin:/c/hostedtoolcache/windows/Python/3.7.9/x64/Scripts:/c/hostedtoolcache/windows/Python/3.7.9/x64:/c/hostedtoolcache/windows/Ruby/2.5.9/x64/bin:/c/tools/kotlinc/bin:/c/hostedtoolcache/windows/Java_Temurin-Hotspot_jdk/8.0.312-7/x64/bin:/c/npm/prefix:/c/Program Files (x86)/Microsoft SDKs/Azure/CLI2/wbin:/c/ProgramData/kind:/c/Program Files/Eclipse Foundation/jdk-8.0.302.8-hotspot/bin:/c/Windows/system32:/c/Windows:/c/Windows/System32/Wbem:/c/Windows/System32/WindowsPowerShell/v1.0:/c/Windows/System32/OpenSSH:/c/ProgramData/Chocolatey/bin:/c/Program Files/Docker:/c/Program Files/PowerShell/7:/c/Program Files/Microsoft/Web Platform Installer:/c/Program Files/dotnet:/c/Program Files/Microsoft SQL Server/130/Tools/Binn:/c/Program Files/Microsoft SQL Server/Client SDK/ODBC/170/Tools/Binn:/c/Program Files (x86)/Windows Kits/10/Windows Performance Toolkit:/c/Program Files (x86)/Microsoft SQL Server/110/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/120/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/130/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/140/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/150/DTS/Binn:/c/Program Files/nodejs:/c/Program Files/OpenSSL/bin:/c/Strawberry/c/bin:/c/Strawberry/perl/site/bin:/c/Strawberry/perl/bin:/c/ProgramData/chocolatey/lib/pulumi/tools/Pulumi/bin:/c/Program Files/TortoiseSVN/bin:/c/Program Files/CMake/bin:/c/ProgramData/chocolatey/lib/maven/apache-maven-3.8.4/bin:/c/Program Files/Microsoft Service Fabric/bin/Fabric/Fabric.Code:/c/Program Files/Microsoft SDKs/Service Fabric/Tools/ServiceFabricLocalClusterManager:/c/Program Files/Git/cmd:/c/Program Files/Git/mingw64/bin:/c/Program Files/Git/usr/bin:/c/tools/php:/c/Program Files (x86)/sbt/bin:/c/SeleniumWebDrivers/ChromeDriver:/c/SeleniumWebDrivers/EdgeDriver:/c/Program Files/Amazon/AWSCLIV2:/c/Program Files/Amazon/SessionManagerPlugin/bin:/c/Program Files/Amazon/AWSSAMCLI/bin:/c/Program Files (x86)/Google/Cloud SDK/google-cloud-sdk/bin:/c/Program Files (x86)/Microsoft BizTalk Server:/c/Program Files/LLVM/bin:/c/Users/runneradmin/.dotnet/tools:/c/Users/runneradmin/AppData/Local/Microsoft/WindowsApps:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl)
2021-12-13T16:14:14.0194197Z + install_all
2021-12-13T16:14:14.0194591Z + install_roswell
2021-12-13T16:14:14.0194928Z + which ros
2021-12-13T16:14:14.0203416Z which: no ros in (/mingw64/bin:/usr/local/bin:/usr/bin:/bin:/d/a/_temp/setup-msys2:/c/Program Files/MongoDB/Server/5.0/bin:/c/aliyun-cli:/c/vcpkg:/c/cf-cli:/c/Program Files (x86)/NSIS:/c/tools/zstd:/c/Program Files/Mercurial:/c/hostedtoolcache/windows/stack/2.7.3/x64:/c/tools/ghc-9.2.1/bin:/c/Program Files/dotnet:/c/mysql/bin:/c/Program Files/R/R-4.1.2/bin/x64:/c/SeleniumWebDrivers/GeckoDriver:/c/Program Files (x86)/sbt/bin:/c/Rust/.cargo/bin:/c/Program Files (x86)/GitHub CLI:/c/Program Files/Git/bin:/c/Program Files (x86)/pipx_bin:/c/hostedtoolcache/windows/go/1.15.15/x64/bin:/c/hostedtoolcache/windows/Python/3.7.9/x64/Scripts:/c/hostedtoolcache/windows/Python/3.7.9/x64:/c/hostedtoolcache/windows/Ruby/2.5.9/x64/bin:/c/tools/kotlinc/bin:/c/hostedtoolcache/windows/Java_Temurin-Hotspot_jdk/8.0.312-7/x64/bin:/c/npm/prefix:/c/Program Files (x86)/Microsoft SDKs/Azure/CLI2/wbin:/c/ProgramData/kind:/c/Program Files/Eclipse Foundation/jdk-8.0.302.8-hotspot/bin:/c/Windows/system32:/c/Windows:/c/Windows/System32/Wbem:/c/Windows/System32/WindowsPowerShell/v1.0:/c/Windows/System32/OpenSSH:/c/ProgramData/Chocolatey/bin:/c/Program Files/Docker:/c/Program Files/PowerShell/7:/c/Program Files/Microsoft/Web Platform Installer:/c/Program Files/dotnet:/c/Program Files/Microsoft SQL Server/130/Tools/Binn:/c/Program Files/Microsoft SQL Server/Client SDK/ODBC/170/Tools/Binn:/c/Program Files (x86)/Windows Kits/10/Windows Performance Toolkit:/c/Program Files (x86)/Microsoft SQL Server/110/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/120/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/130/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/140/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/150/DTS/Binn:/c/Program Files/nodejs:/c/Program Files/OpenSSL/bin:/c/Strawberry/c/bin:/c/Strawberry/perl/site/bin:/c/Strawberry/perl/bin:/c/ProgramData/chocolatey/lib/pulumi/tools/Pulumi/bin:/c/Program Files/TortoiseSVN/bin:/c/Program Files/CMake/bin:/c/ProgramData/chocolatey/lib/maven/apache-maven-3.8.4/bin:/c/Program Files/Microsoft Service Fabric/bin/Fabric/Fabric.Code:/c/Program Files/Microsoft SDKs/Service Fabric/Tools/ServiceFabricLocalClusterManager:/c/Program Files/Git/cmd:/c/Program Files/Git/mingw64/bin:/c/Program Files/Git/usr/bin:/c/tools/php:/c/Program Files (x86)/sbt/bin:/c/SeleniumWebDrivers/ChromeDriver:/c/SeleniumWebDrivers/EdgeDriver:/c/Program Files/Amazon/AWSCLIV2:/c/Program Files/Amazon/SessionManagerPlugin/bin:/c/Program Files/Amazon/AWSSAMCLI/bin:/c/Program Files (x86)/Google/Cloud SDK/google-cloud-sdk/bin:/c/Program Files (x86)/Microsoft BizTalk Server:/c/Program Files/LLVM/bin:/c/Users/runneradmin/.dotnet/tools:/c/Users/runneradmin/AppData/Local/Microsoft/WindowsApps:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl)
2021-12-13T16:14:14.0212651Z + echo 'Installing Roswell...'
2021-12-13T16:14:14.0213054Z + install_roswell_bin
2021-12-13T16:14:14.0213369Z + which ros
2021-12-13T16:14:14.0222199Z which: no ros in (/mingw64/bin:/usr/local/bin:/usr/bin:/bin:/d/a/_temp/setup-msys2:/c/Program Files/MongoDB/Server/5.0/bin:/c/aliyun-cli:/c/vcpkg:/c/cf-cli:/c/Program Files (x86)/NSIS:/c/tools/zstd:/c/Program Files/Mercurial:/c/hostedtoolcache/windows/stack/2.7.3/x64:/c/tools/ghc-9.2.1/bin:/c/Program Files/dotnet:/c/mysql/bin:/c/Program Files/R/R-4.1.2/bin/x64:/c/SeleniumWebDrivers/GeckoDriver:/c/Program Files (x86)/sbt/bin:/c/Rust/.cargo/bin:/c/Program Files (x86)/GitHub CLI:/c/Program Files/Git/bin:/c/Program Files (x86)/pipx_bin:/c/hostedtoolcache/windows/go/1.15.15/x64/bin:/c/hostedtoolcache/windows/Python/3.7.9/x64/Scripts:/c/hostedtoolcache/windows/Python/3.7.9/x64:/c/hostedtoolcache/windows/Ruby/2.5.9/x64/bin:/c/tools/kotlinc/bin:/c/hostedtoolcache/windows/Java_Temurin-Hotspot_jdk/8.0.312-7/x64/bin:/c/npm/prefix:/c/Program Files (x86)/Microsoft SDKs/Azure/CLI2/wbin:/c/ProgramData/kind:/c/Program Files/Eclipse Foundation/jdk-8.0.302.8-hotspot/bin:/c/Windows/system32:/c/Windows:/c/Windows/System32/Wbem:/c/Windows/System32/WindowsPowerShell/v1.0:/c/Windows/System32/OpenSSH:/c/ProgramData/Chocolatey/bin:/c/Program Files/Docker:/c/Program Files/PowerShell/7:/c/Program Files/Microsoft/Web Platform Installer:/c/Program Files/dotnet:/c/Program Files/Microsoft SQL Server/130/Tools/Binn:/c/Program Files/Microsoft SQL Server/Client SDK/ODBC/170/Tools/Binn:/c/Program Files (x86)/Windows Kits/10/Windows Performance Toolkit:/c/Program Files (x86)/Microsoft SQL Server/110/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/120/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/130/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/140/DTS/Binn:/c/Program Files (x86)/Microsoft SQL Server/150/DTS/Binn:/c/Program Files/nodejs:/c/Program Files/OpenSSL/bin:/c/Strawberry/c/bin:/c/Strawberry/perl/site/bin:/c/Strawberry/perl/bin:/c/ProgramData/chocolatey/lib/pulumi/tools/Pulumi/bin:/c/Program Files/TortoiseSVN/bin:/c/Program Files/CMake/bin:/c/ProgramData/chocolatey/lib/maven/apache-maven-3.8.4/bin:/c/Program Files/Microsoft Service Fabric/bin/Fabric/Fabric.Code:/c/Program Files/Microsoft SDKs/Service Fabric/Tools/ServiceFabricLocalClusterManager:/c/Program Files/Git/cmd:/c/Program Files/Git/mingw64/bin:/c/Program Files/Git/usr/bin:/c/tools/php:/c/Program Files (x86)/sbt/bin:/c/SeleniumWebDrivers/ChromeDriver:/c/SeleniumWebDrivers/EdgeDriver:/c/Program Files/Amazon/AWSCLIV2:/c/Program Files/Amazon/SessionManagerPlugin/bin:/c/Program Files/Amazon/AWSSAMCLI/bin:/c/Program Files (x86)/Google/Cloud SDK/google-cloud-sdk/bin:/c/Program Files (x86)/Microsoft BizTalk Server:/c/Program Files/LLVM/bin:/c/Users/runneradmin/.dotnet/tools:/c/Users/runneradmin/AppData/Local/Microsoft/WindowsApps:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl)
2021-12-13T16:14:14.0230442Z Installing Roswell...
2021-12-13T16:14:14.0287193Z + uname -s
2021-12-13T16:14:14.0395765Z + grep -E 'MSYS_NT|MINGW64|MINGW32'
2021-12-13T16:14:14.0502129Z + '[' release = release ']'
2021-12-13T16:14:14.0504515Z + '[' '' = true ']'
2021-12-13T16:14:14.0509555Z + pacman -S mingw-w64-x86_64-roswell
2021-12-13T16:14:14.7969199Z resolving dependencies...
2021-12-13T16:14:14.7970167Z looking for conflicting packages...
2021-12-13T16:14:14.8084507Z 
2021-12-13T16:14:14.8085534Z Packages (1) mingw-w64-x86_64-roswell-21.10.14.111-1
2021-12-13T16:14:14.8086041Z 
2021-12-13T16:14:14.8086469Z Total Download Size:   0.13 MiB
2021-12-13T16:14:14.8086959Z Total Installed Size:  0.43 MiB
2021-12-13T16:14:14.8087297Z 
2021-12-13T16:14:14.8089820Z :: Retrieving packages...
2021-12-13T16:14:17.0240753Z  mingw-w64-x86_64-roswell-21.10.14.111-1-any downloading...
2021-12-13T16:14:17.0241975Z checking keyring...
2021-12-13T16:14:17.1151809Z checking package integrity...
2021-12-13T16:14:17.2544929Z loading package files...
2021-12-13T16:14:17.2568072Z checking for file conflicts...
2021-12-13T16:14:17.2619200Z checking available disk space...
2021-12-13T16:14:17.2628179Z :: Processing package changes...
2021-12-13T16:14:17.2628920Z installing mingw-w64-x86_64-roswell...
2021-12-13T16:14:17.3970171Z :: Proceed with installation? [Y/n] + install_roswell_src
2021-12-13T16:14:17.3971192Z + which ros
2021-12-13T16:14:17.4132614Z + echo 'Roswell has been installed.'
2021-12-13T16:14:17.4133350Z Roswell has been installed.
2021-12-13T16:14:17.4134227Z + install_sbcl_bin
2021-12-13T16:14:17.4134659Z Installing sbcl-bin...
2021-12-13T16:14:17.4135834Z + true
2021-12-13T16:14:17.4136581Z + install_lisp_dependency
2021-12-13T16:14:17.4137151Z + case "$USE_LISP" in
2021-12-13T16:14:17.4137639Z + install_lisp
2021-12-13T16:14:17.4138183Z + echo 'Installing sbcl-bin...'
2021-12-13T16:14:17.4138739Z + case "$USE_LISP" in
2021-12-13T16:14:17.4139735Z + ros use sbcl-bin
2021-12-13T16:14:17.6810626Z + install_asdf
2021-12-13T16:14:17.6811361Z $ ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup
2021-12-13T16:14:17.6819638Z + log 'ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup'
2021-12-13T16:14:17.6821305Z + echo '$ ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup'
2021-12-13T16:14:17.6884797Z ++ ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup
2021-12-13T16:14:20.0436559Z + echo
2021-12-13T16:14:20.0436800Z 
2021-12-13T16:14:20.0444527Z + '[' '' ']'
2021-12-13T16:14:20.0444948Z $ ros version
2021-12-13T16:14:20.0446188Z + show_setup
2021-12-13T16:14:20.0446534Z + log 'ros version'
2021-12-13T16:14:20.0446930Z + echo '$ ros version'
2021-12-13T16:14:20.0512337Z ++ ros version
2021-12-13T16:14:20.2552965Z roswell 21.10.14.111(NO-GIT-REVISION)
2021-12-13T16:14:20.2553925Z build with gcc.exe (Rev8, Built by MSYS2 project) 10.3.0
2021-12-13T16:14:20.2717335Z Quicklisp=2021-02-13
2021-12-13T16:14:20.2719072Z Dist=2021-12-09
2021-12-13T16:14:20.2720011Z lispdir='D:\a\_temp\msys64\mingw64\etc\roswell\'
2021-12-13T16:14:20.2720640Z homedir='C:\Users\runneradmin\.roswell\'
2021-12-13T16:14:20.2721173Z sbcl-bin-variant=''
2021-12-13T16:14:20.2885437Z + echo
2021-12-13T16:14:20.2885697Z 
2021-12-13T16:14:20.2891458Z + ros -e '(format t "~&~A ~A up and running! (ASDF ~A)~2%"
2021-12-13T16:14:20.2892326Z                     (lisp-implementation-type)
2021-12-13T16:14:20.2893059Z                     (lisp-implementation-version)
2021-12-13T16:14:20.2893740Z                     #+asdf(asdf:asdf-version) #-asdf "not required")'
2021-12-13T16:14:20.9649692Z SBCL 2.1.11 up and running! (ASDF 3.3.1)
2021-12-13T16:14:20.9650767Z 
2021-12-13T16:14:20.9861640Z + setup_source_regisry
2021-12-13T16:14:20.9862582Z + '[' 'C:\Users\runneradmin\AppData\Local' ']'
2021-12-13T16:14:20.9863637Z + ASDF_SR_CONF_DIR='C:\Users\runneradmin\AppData\Local/config/common-lisp/source-registry.conf.d'
2021-12-13T16:14:20.9865418Z + ASDF_SR_CONF_FILE='C:\Users\runneradmin\AppData\Local/config/common-lisp/source-registry.conf.d/ci.conf'
2021-12-13T16:14:20.9866618Z + LOCAL_LISP_TREE=/home/runneradmin/lisp
2021-12-13T16:14:20.9867591Z + mkdir -p 'C:\Users\runneradmin\AppData\Local/config/common-lisp/source-registry.conf.d'
2021-12-13T16:14:21.0046883Z + mkdir -p /home/runneradmin/lisp
2021-12-13T16:14:21.0207517Z + '[' '' ']'
2021-12-13T16:14:21.0209490Z + '[' '' ']'
2021-12-13T16:14:21.0210222Z + '[' 'D:\a\ci-example\ci-example' ']'
2021-12-13T16:14:21.0285403Z + uname -s
2021-12-13T16:14:21.0398017Z + grep -E 'MSYS_NT|MINGW'
2021-12-13T16:14:21.0654214Z ++ echo 'D:\a\ci-example\ci-example'
2021-12-13T16:14:21.0721417Z ++ sed -e 's/\\/\//g'
2021-12-13T16:14:21.0858964Z + GITHUB_WORKSPACE_LISP=D:/a/ci-example/ci-example
2021-12-13T16:14:21.0860043Z ASDF source registry configurations at C:\Users\runneradmin\AppData\Local/config/common-lisp/source-registry.conf.d/ci.conf.
2021-12-13T16:14:21.0861161Z + echo '(:tree "D:/a/ci-example/ci-example/")'
2021-12-13T16:14:21.0862106Z + echo '(:tree "/home/runneradmin/lisp/")'
2021-12-13T16:14:21.0863699Z + echo 'ASDF source registry configurations at C:\Users\runneradmin\AppData\Local/config/common-lisp/source-registry.conf.d/ci.conf.'
2021-12-13T16:14:21.0868698Z + exit 0
2021-12-13T16:14:21.1083508Z ##[group]Run ros -e '(format t "~a:~a on ~a~%...~%~%" (lisp-implementation-type) (lisp-implementation-version) (machine-type))'
2021-12-13T16:14:21.1085135Z [36;1mros -e '(format t "~a:~a on ~a~%...~%~%" (lisp-implementation-type) (lisp-implementation-version) (machine-type))'[0m
2021-12-13T16:14:21.1086238Z [36;1mros -e '(format t " fixnum bits:~a~%" (integer-length most-positive-fixnum))'[0m
2021-12-13T16:14:21.1087093Z [36;1mros -e "(ql:quickload 'trivial-features)" -e '(format t "features = ~s~%" *features*)'[0m
2021-12-13T16:14:21.1090573Z shell: D:\a\_temp\setup-msys2\msys2.CMD {0}
2021-12-13T16:14:21.1091011Z env:
2021-12-13T16:14:21.1091421Z   MSYSTEM: MINGW64
2021-12-13T16:14:21.1091892Z   ROSWELL_INSTALL_DIR: /home/runneradmin/ros
2021-12-13T16:14:21.1092355Z ##[endgroup]
2021-12-13T16:14:22.0649996Z SBCL:2.1.11 on X86-64
2021-12-13T16:14:22.0650961Z ...
2021-12-13T16:14:22.0651257Z 
2021-12-13T16:14:22.7349642Z  fixnum bits:62
2021-12-13T16:14:23.4153271Z To load "trivial-features":
2021-12-13T16:14:23.4154125Z   Load 1 ASDF system:
2021-12-13T16:14:23.4154616Z     trivial-features
2021-12-13T16:14:23.4155148Z ; Loading "trivial-features"
2021-12-13T16:14:23.4908239Z 
2021-12-13T16:14:23.4911472Z features = (:WINDOWS :QUICKLISP :QUICKLISP-SUPPORT-HTTPS :ASDF3.3 :ASDF3.2
2021-12-13T16:14:23.4913569Z             :ASDF3.1 :ASDF3 :ASDF2 :ASDF :OS-WINDOWS :NON-BASE-CHARS-EXIST-P
2021-12-13T16:14:23.4914539Z             :ASDF-UNICODE :ROS.INIT :X86-64 :GENCGC :64-BIT :ANSI-CL
2021-12-13T16:14:23.4915632Z             :COMMON-LISP :IEEE-FLOATING-POINT :LITTLE-ENDIAN
2021-12-13T16:14:23.4916745Z             :PACKAGE-LOCAL-NICKNAMES :SB-LDB :SB-PACKAGE-LOCKS :SB-SAFEPOINT
2021-12-13T16:14:23.4917677Z             :SB-THREAD :SB-UNICODE :SBCL :WIN32)
2021-12-13T16:14:23.5279110Z ##[group]Run ros -e "(ql:update-all-dists :prompt nil)"
2021-12-13T16:14:23.5279831Z [36;1mros -e "(ql:update-all-dists :prompt nil)"[0m
2021-12-13T16:14:23.5282253Z shell: D:\a\_temp\setup-msys2\msys2.CMD {0}
2021-12-13T16:14:23.5282638Z env:
2021-12-13T16:14:23.5282947Z   MSYSTEM: MINGW64
2021-12-13T16:14:23.5283350Z   ROSWELL_INSTALL_DIR: /home/runneradmin/ros
2021-12-13T16:14:23.5283750Z ##[endgroup]
2021-12-13T16:14:24.4762252Z 1 dist to check.
2021-12-13T16:14:24.6356881Z Downloading http://beta.quicklisp.org/dist/quicklisp.txt
2021-12-13T16:14:24.6357569Z 
2021-12-13T16:14:24.6593171Z [##########################################################################]100%
2021-12-13T16:14:24.6681601Z You already have the latest version of "quicklisp": 2021-12-09.
2021-12-13T16:14:24.7068075Z ##[group]Run ros -e '(handler-bind (#+asdf3.2(asdf:bad-SYSTEM-NAME (function MUFFLE-WARNING))) (handler-case (ql:quickload :ci-example/test) (error (a) (format t "caught error ~s~%~a~%" a a) (uiop:quit 123))))' -e '(ci-example.test:run-tests-for-ci)'
2021-12-13T16:14:24.7070140Z [36;1mros -e '(handler-bind (#+asdf3.2(asdf:bad-SYSTEM-NAME (function MUFFLE-WARNING))) (handler-case (ql:quickload :ci-example/test) (error (a) (format t "caught error ~s~%~a~%" a a) (uiop:quit 123))))' -e '(ci-example.test:run-tests-for-ci)'[0m
2021-12-13T16:14:24.7073527Z shell: D:\a\_temp\setup-msys2\msys2.CMD {0}
2021-12-13T16:14:24.7073950Z env:
2021-12-13T16:14:24.7074342Z   MSYSTEM: MINGW64
2021-12-13T16:14:24.7074846Z   ROSWELL_INSTALL_DIR: /home/runneradmin/ros
2021-12-13T16:14:24.7075310Z ##[endgroup]
2021-12-13T16:14:25.6654144Z To load "ci-example/test":
2021-12-13T16:14:25.6663577Z   Load 1 ASDF system:
2021-12-13T16:14:25.6664269Z     ci-example/test
2021-12-13T16:14:25.6665033Z ; Loading "ci-example/test"
2021-12-13T16:14:26.4161779Z [package alexandria]..............................
2021-12-13T16:14:26.5329258Z [package alexandria-2]............................
2021-12-13T16:14:26.5415067Z [package ci-example]..............................
2021-12-13T16:14:26.5469809Z [package ci-example.test]
2021-12-13T16:14:26.6920071Z Post job cleanup.
2021-12-13T16:14:26.7488056Z Cache hit occurred on the primary key Windows-dot-roswell-sbcl-bin-5634240f2019baf83ea3fd8830f0d07ef95fc2bf0917334a55e49a48d32fcdb6, not saving cache.
2021-12-13T16:14:26.7703268Z Post job cleanup.
2021-12-13T16:14:28.6924064Z [command]"C:\Program Files\Git\bin\git.exe" version
2021-12-13T16:14:28.7127185Z git version 2.34.1.windows.1
2021-12-13T16:14:28.7188950Z [command]"C:\Program Files\Git\bin\git.exe" config --local --name-only --get-regexp core\.sshCommand
2021-12-13T16:14:28.7423656Z [command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2021-12-13T16:14:29.3557534Z [command]"C:\Program Files\Git\bin\git.exe" config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2021-12-13T16:14:29.3725251Z http.https://github.com/.extraheader
2021-12-13T16:14:29.3771086Z [command]"C:\Program Files\Git\bin\git.exe" config --local --unset-all http.https://github.com/.extraheader
2021-12-13T16:14:29.3993428Z [command]"C:\Program Files\Git\bin\git.exe" submodule foreach --recursive "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2021-12-13T16:14:29.8485383Z Cleaning up orphan processes
```