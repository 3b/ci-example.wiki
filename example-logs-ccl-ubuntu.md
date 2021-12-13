```
2021-12-13T16:13:23.0492349Z Found online and idle hosted runner in the current repository's organization account that matches the required labels: 'ubuntu-latest'
2021-12-13T16:13:23.1466059Z Waiting for a Hosted runner in the 'organization' to pick this job...
2021-12-13T16:13:23.6678603Z Job is waiting for a hosted runner to come online.
2021-12-13T16:13:28.8898382Z Job is about to start running on the hosted runner: GitHub Actions 2 (hosted)
2021-12-13T16:13:33.1847838Z Current runner version: '2.285.1'
2021-12-13T16:13:33.1890705Z ##[group]Operating System
2021-12-13T16:13:33.1891782Z Ubuntu
2021-12-13T16:13:33.1892312Z 20.04.3
2021-12-13T16:13:33.1892900Z LTS
2021-12-13T16:13:33.1893405Z ##[endgroup]
2021-12-13T16:13:33.1894230Z ##[group]Virtual Environment
2021-12-13T16:13:33.1894845Z Environment: ubuntu-20.04
2021-12-13T16:13:33.1895604Z Version: 20211209.3
2021-12-13T16:13:33.1896599Z Included Software: https://github.com/actions/virtual-environments/blob/ubuntu20/20211209.3/images/linux/Ubuntu2004-README.md
2021-12-13T16:13:33.1898003Z Image Release: https://github.com/actions/virtual-environments/releases/tag/ubuntu20%2F20211209.3
2021-12-13T16:13:33.1899311Z ##[endgroup]
2021-12-13T16:13:33.1899910Z ##[group]Virtual Environment Provisioner
2021-12-13T16:13:33.1900590Z 1.0.0.0-master-20211123-1
2021-12-13T16:13:33.1901105Z ##[endgroup]
2021-12-13T16:13:33.1903615Z ##[group]GITHUB_TOKEN Permissions
2021-12-13T16:13:33.1905166Z Actions: write
2021-12-13T16:13:33.1905776Z Checks: write
2021-12-13T16:13:33.1906339Z Contents: write
2021-12-13T16:13:33.1906994Z Deployments: write
2021-12-13T16:13:33.1907543Z Discussions: write
2021-12-13T16:13:33.1908273Z Issues: write
2021-12-13T16:13:33.1908748Z Metadata: read
2021-12-13T16:13:33.1909501Z Packages: write
2021-12-13T16:13:33.1909999Z Pages: write
2021-12-13T16:13:33.1910597Z PullRequests: write
2021-12-13T16:13:33.1911209Z RepositoryProjects: write
2021-12-13T16:13:33.1911885Z SecurityEvents: write
2021-12-13T16:13:33.1912692Z Statuses: write
2021-12-13T16:13:33.1913827Z ##[endgroup]
2021-12-13T16:13:33.1918424Z Secret source: Actions
2021-12-13T16:13:33.1919475Z Prepare workflow directory
2021-12-13T16:13:33.3296895Z Prepare all required actions
2021-12-13T16:13:33.3310168Z Getting action download info
2021-12-13T16:13:33.6078658Z Download action repository 'msys2/setup-msys2@v2' (SHA:0a19883714c587a4f75d479876152499999eb6ea)
2021-12-13T16:13:35.5465744Z Download action repository 'actions/checkout@v2' (SHA:ec3a7ce113134d7a93b817d10a8272cb61118579)
2021-12-13T16:13:35.9130642Z Download action repository 'actions/cache@v1' (SHA:70655ec8323daeeaa7ef06d7c56e1b9191396cbe)
2021-12-13T16:13:36.3836870Z ##[group]Run actions/checkout@v2
2021-12-13T16:13:36.3837683Z with:
2021-12-13T16:13:36.3838221Z   repository: 3b/ci-example
2021-12-13T16:13:36.3839218Z   token: ***
2021-12-13T16:13:36.3839682Z   ssh-strict: true
2021-12-13T16:13:36.3840282Z   persist-credentials: true
2021-12-13T16:13:36.3841002Z   clean: true
2021-12-13T16:13:36.3841461Z   fetch-depth: 1
2021-12-13T16:13:36.3841921Z   lfs: false
2021-12-13T16:13:36.3842321Z   submodules: false
2021-12-13T16:13:36.3842808Z ##[endgroup]
2021-12-13T16:13:37.2203661Z Syncing repository: 3b/ci-example
2021-12-13T16:13:37.2205480Z ##[group]Getting Git version info
2021-12-13T16:13:37.2207896Z Working directory is '/home/runner/work/ci-example/ci-example'
2021-12-13T16:13:37.2209671Z [command]/usr/bin/git version
2021-12-13T16:13:37.2210475Z git version 2.34.1
2021-12-13T16:13:37.2212786Z ##[endgroup]
2021-12-13T16:13:37.2213942Z Deleting the contents of '/home/runner/work/ci-example/ci-example'
2021-12-13T16:13:37.2216991Z ##[group]Initializing the repository
2021-12-13T16:13:37.2218212Z [command]/usr/bin/git init /home/runner/work/ci-example/ci-example
2021-12-13T16:13:37.2219522Z hint: Using 'master' as the name for the initial branch. This default branch name
2021-12-13T16:13:37.2220584Z hint: is subject to change. To configure the initial branch name to use in all
2021-12-13T16:13:37.2222199Z hint: of your new repositories, which will suppress this warning, call:
2021-12-13T16:13:37.2222977Z hint: 
2021-12-13T16:13:37.2223996Z hint: 	git config --global init.defaultBranch <name>
2021-12-13T16:13:37.2224749Z hint: 
2021-12-13T16:13:37.2225715Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2021-12-13T16:13:37.2227008Z hint: 'development'. The just-created branch can be renamed via this command:
2021-12-13T16:13:37.2227825Z hint: 
2021-12-13T16:13:37.2228594Z hint: 	git branch -m <name>
2021-12-13T16:13:37.2230474Z Initialized empty Git repository in /home/runner/work/ci-example/ci-example/.git/
2021-12-13T16:13:37.2231884Z [command]/usr/bin/git remote add origin https://github.com/3b/ci-example
2021-12-13T16:13:37.2233477Z ##[endgroup]
2021-12-13T16:13:37.2234736Z ##[group]Disabling automatic garbage collection
2021-12-13T16:13:37.2235791Z [command]/usr/bin/git config --local gc.auto 0
2021-12-13T16:13:37.2236988Z ##[endgroup]
2021-12-13T16:13:37.2240541Z ##[group]Setting up auth
2021-12-13T16:13:37.2241793Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2021-12-13T16:13:37.2243744Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2021-12-13T16:13:37.2245507Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2021-12-13T16:13:37.2247853Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2021-12-13T16:13:37.2250151Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2021-12-13T16:13:37.2251739Z ##[endgroup]
2021-12-13T16:13:37.2252974Z ##[group]Fetching the repository
2021-12-13T16:13:37.2254728Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --progress --no-recurse-submodules --depth=1 origin +3e874245805d87c077d105695a977d596d7e23cf:refs/remotes/origin/master
2021-12-13T16:13:37.2256137Z remote: Enumerating objects: 11, done.        
2021-12-13T16:13:37.2256859Z remote: Counting objects:   9% (1/11)        
2021-12-13T16:13:37.2257537Z remote: Counting objects:  18% (2/11)        
2021-12-13T16:13:37.2258197Z remote: Counting objects:  27% (3/11)        
2021-12-13T16:13:37.2258872Z remote: Counting objects:  36% (4/11)        
2021-12-13T16:13:37.2259563Z remote: Counting objects:  45% (5/11)        
2021-12-13T16:13:37.2260223Z remote: Counting objects:  54% (6/11)        
2021-12-13T16:13:37.2261107Z remote: Counting objects:  63% (7/11)        
2021-12-13T16:13:37.2261874Z remote: Counting objects:  72% (8/11)        
2021-12-13T16:13:37.2262540Z remote: Counting objects:  81% (9/11)        
2021-12-13T16:13:37.2263213Z remote: Counting objects:  90% (10/11)        
2021-12-13T16:13:37.2263871Z remote: Counting objects: 100% (11/11)        
2021-12-13T16:13:37.2264567Z remote: Counting objects: 100% (11/11), done.        
2021-12-13T16:13:37.2265286Z remote: Compressing objects:  12% (1/8)        
2021-12-13T16:13:37.2265992Z remote: Compressing objects:  25% (2/8)        
2021-12-13T16:13:37.2266711Z remote: Compressing objects:  37% (3/8)        
2021-12-13T16:13:37.2267619Z remote: Compressing objects:  50% (4/8)        
2021-12-13T16:13:37.2268472Z remote: Compressing objects:  62% (5/8)        
2021-12-13T16:13:37.2269195Z remote: Compressing objects:  75% (6/8)        
2021-12-13T16:13:37.2269928Z remote: Compressing objects:  87% (7/8)        
2021-12-13T16:13:37.2271131Z remote: Compressing objects: 100% (8/8)        
2021-12-13T16:13:37.2271868Z remote: Compressing objects: 100% (8/8), done.        
2021-12-13T16:13:37.2273120Z remote: Total 11 (delta 0), reused 5 (delta 0), pack-reused 0        
2021-12-13T16:13:37.2274231Z From https://github.com/3b/ci-example
2021-12-13T16:13:37.2275389Z  * [new ref]         3e874245805d87c077d105695a977d596d7e23cf -> origin/master
2021-12-13T16:13:37.2276681Z ##[endgroup]
2021-12-13T16:13:37.2277819Z ##[group]Determining the checkout info
2021-12-13T16:13:37.2278944Z ##[endgroup]
2021-12-13T16:13:37.2280016Z ##[group]Checking out the ref
2021-12-13T16:13:37.2281108Z [command]/usr/bin/git checkout --progress --force -B master refs/remotes/origin/master
2021-12-13T16:13:37.2282157Z Reset branch 'master'
2021-12-13T16:13:37.2283137Z Branch 'master' set up to track remote branch 'master' from 'origin'.
2021-12-13T16:13:37.2284638Z ##[endgroup]
2021-12-13T16:13:37.2285498Z [command]/usr/bin/git log -1 --format='%H'
2021-12-13T16:13:37.2286592Z '3e874245805d87c077d105695a977d596d7e23cf'
2021-12-13T16:13:38.0621550Z ##[group]Run actions/cache@v1
2021-12-13T16:13:38.0621997Z with:
2021-12-13T16:13:38.0622345Z   path: ~/.roswell
2021-12-13T16:13:38.0623468Z   key: Linux-dot-roswell-ccl-bin/1.12-24c4cab3bb5bbaee693a99033b2d7f197eea5cd180d17a7dd2af7d366dfe0d27
2021-12-13T16:13:38.0625094Z   restore-keys: Linux-dot-roswell-ccl-bin/1.12-
Linux-dot-roswell-

2021-12-13T16:13:38.0625800Z ##[endgroup]
2021-12-13T16:13:49.4343553Z Cache Size: ~136 MB (142491074 B)
2021-12-13T16:13:49.4394507Z [command]/usr/bin/tar -xz -f /home/runner/work/_temp/a4c499c7-7e28-44ca-9e0f-50beb6a891f2/cache.tgz -C /home/runner/.roswell
2021-12-13T16:13:52.7560048Z Cache restored from key: Linux-dot-roswell-ccl-bin/1.12-24c4cab3bb5bbaee693a99033b2d7f197eea5cd180d17a7dd2af7d366dfe0d27
2021-12-13T16:13:52.7675052Z ##[group]Run curl -L https://raw.githubusercontent.com/roswell/roswell/master/scripts/install-for-ci.sh | sh -x
2021-12-13T16:13:52.7676901Z [36;1mcurl -L https://raw.githubusercontent.com/roswell/roswell/master/scripts/install-for-ci.sh | sh -x[0m
2021-12-13T16:13:52.7728040Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2021-12-13T16:13:52.7729625Z env:
2021-12-13T16:13:52.7730403Z   LISP: ccl-bin/1.12
2021-12-13T16:13:52.7730865Z ##[endgroup]
2021-12-13T16:13:52.7913083Z   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
2021-12-13T16:13:52.7921814Z                                  Dload  Upload   Total   Spent    Left  Speed
2021-12-13T16:13:52.7922787Z 
2021-12-13T16:13:52.9400421Z   0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
2021-12-13T16:13:52.9401369Z 100  9529  + 100  9set52 -e9
2021-12-13T16:13:52.9401899Z     0     0+  ROSWELL_RELEASE_VERSION=21.10.14.111 
2021-12-13T16:13:52.9402640Z 64385  +  ROSWELL_TARBALL_PATH=/home/runner/roswell.tar.gz 
2021-12-13T16:13:52.9403521Z   0+  ROSWELL_DIR=/home/runner/.roswell-
2021-12-13T16:13:52.9404470Z -:--:+ -ROSWELL_REPO=https://github.com/roswell/roswell-
2021-12-13T16:13:52.9405420Z  --:+ -ROSWELL_BRANCH=release-
2021-12-13T16:13:52.9406149Z :-- + -ROSWELL_INSTALL_DIR=/usr/local-
2021-12-13T16:13:52.9407355Z :--:-+ - 63953ROSWELL_PLATFORMHTML_BASE=https://github.com/roswell/sbcl_bin/releases/download/files/sbcl-bin_uri.tsv
2021-12-13T16:13:52.9408101Z 
2021-12-13T16:13:52.9408793Z 1+ 00ROSWELL_SBCL_BIN_URI=https://github.com/roswell/sbcl_bin/releases/download/ 
2021-12-13T16:13:52.9409909Z  952+ 9ROSWELL_QUICKLISP_DIST_URI=http://beta.quicklisp.org/dist/quicklisp.txt 
2021-12-13T16:13:52.9410892Z  10+ 0USE_LISP=ccl-bin/1.12 
2021-12-13T16:13:52.9411415Z  95+ 2unset9 LISP 
2021-12-13T16:13:52.9411928Z    0  +  LISP_IMPLS_BIN=/usr/local/bin 
2021-12-13T16:13:52.9412560Z  0  + 6LISP_IMPLS_DIR=/home/runner/.roswell/impls/system4
2021-12-13T16:13:52.9413327Z 385      0 --:--:-- --:--:-- --:--:-- 63953
2021-12-13T16:13:52.9413791Z + [ xtrue = xtrue ]
2021-12-13T16:13:52.9414209Z + which sudo
2021-12-13T16:13:52.9414618Z + SUDO=sudo
2021-12-13T16:13:52.9415025Z + install_all
2021-12-13T16:13:52.9415457Z + install_roswell
2021-12-13T16:13:52.9415863Z + which ros
2021-12-13T16:13:52.9427227Z + echo Installing Roswell...
2021-12-13T16:13:52.9427822Z Installing Roswell...
2021-12-13T16:13:52.9428817Z + install_roswell_bin
2021-12-13T16:13:52.9429458Z + which ros
2021-12-13T16:13:52.9444321Z + uname -s
2021-12-13T16:13:52.9448798Z + grep -E MSYS_NT|MINGW64|MINGW32
2021-12-13T16:13:52.9465661Z + uname -s
2021-12-13T16:13:52.9466946Z + grep Linux
2021-12-13T16:13:52.9483020Z + uname -m
2021-12-13T16:13:52.9485763Z + grep x86_64
2021-12-13T16:13:52.9500298Z + [ /usr/local = /usr/local ]
2021-12-13T16:13:52.9501178Z + apt_unless_installed curl
2021-12-13T16:13:52.9502141Z + apt_installed_p curl
2021-12-13T16:13:52.9504876Z + uname -s
2021-12-13T16:13:52.9508032Z + grep -E MSYS|MINGW
2021-12-13T16:13:52.9524351Z + uname
2021-12-13T16:13:52.9532785Z + [ Linux = Darwin ]
2021-12-13T16:13:52.9534966Z + uname
2021-12-13T16:13:52.9546192Z + [ Linux = FreeBSD ]
2021-12-13T16:13:52.9547223Z + which dpkg
2021-12-13T16:13:52.9561110Z + dpkg -s curl
2021-12-13T16:13:52.9817539Z + 
2021-12-13T16:13:52.9818561Z + apt_unless_installed make
2021-12-13T16:13:52.9819348Z + apt_installed_p make
2021-12-13T16:13:52.9820740Z + uname -s
2021-12-13T16:13:52.9825819Z + grep -E MSYS|MINGW
2021-12-13T16:13:52.9843828Z + uname
2021-12-13T16:13:52.9854336Z + [ Linux = Darwin ]
2021-12-13T16:13:52.9856184Z + uname
2021-12-13T16:13:52.9866468Z + [ Linux = FreeBSD ]
2021-12-13T16:13:52.9867161Z + which dpkg
2021-12-13T16:13:52.9877917Z + dpkg -s make
2021-12-13T16:13:53.0136465Z + 
2021-12-13T16:13:53.0138328Z + uname -m
2021-12-13T16:13:53.0148870Z + FILE=roswell-21.10.14.111-linux-x86_64
2021-12-13T16:13:53.0151070Z Downloading https://github.com/roswell/roswell/releases/download/v21.10.14.111/roswell-21.10.14.111-linux-x86_64.tar.bz2...
2021-12-13T16:13:53.0153448Z + [ release = release ]
2021-12-13T16:13:53.0168020Z + fetch https://github.com/roswell/roswell/releases/download/v21.10.14.111/roswell-21.10.14.111-linux-x86_64.tar.bz2 /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2
2021-12-13T16:13:53.0172095Z + echo Downloading https://github.com/roswell/roswell/releases/download/v21.10.14.111/roswell-21.10.14.111-linux-x86_64.tar.bz2...
2021-12-13T16:13:53.0176005Z + curl --no-progress-bar --retry 10 -o /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2 -L https://github.com/roswell/roswell/releases/download/v21.10.14.111/roswell-21.10.14.111-linux-x86_64.tar.bz2
2021-12-13T16:13:53.0244431Z   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
2021-12-13T16:13:53.0245777Z                                  Dload  Upload   Total   Spent    Left  Speed
2021-12-13T16:13:53.0246198Z 
2021-12-13T16:13:53.2068332Z   0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
2021-12-13T16:13:53.2069400Z 100   678  100   678    0     0   3725      0 --:--:-- --:--:-- --:--:--  3725
2021-12-13T16:13:53.9097047Z 
2021-12-13T16:13:54.2532167Z   2 4714k    2  126k    0     0   142k      0  0:00:32 --:--:--  0:00:32  142k
2021-12-13T16:13:54.2532947Z 100 4714k  100 4714k    0     0  3836k      0  0:00:01  0:00:01 --:--:-- 13.0M
2021-12-13T16:13:54.2572257Z + return 0
2021-12-13T16:13:54.2573613Z Extracting a tarball /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2 into /tmp/roswell...
2021-12-13T16:13:54.2574811Z + [ -f /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2 ]
2021-12-13T16:13:54.2576220Z + extract -j /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2 /tmp/roswell
2021-12-13T16:13:54.2577195Z + opt=-j
2021-12-13T16:13:54.2578082Z + file=/tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2
2021-12-13T16:13:54.2578729Z + destination=/tmp/roswell
2021-12-13T16:13:54.2579745Z + echo Extracting a tarball /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2 into /tmp/roswell...
2021-12-13T16:13:54.2580819Z + mkdir -p /tmp/roswell
2021-12-13T16:13:54.2592562Z + tar -C /tmp/roswell --strip-components=1 -j -xf /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2
2021-12-13T16:13:55.0065826Z + sudo make -C /tmp/roswell install
2021-12-13T16:13:55.0330026Z make: Entering directory '/tmp/roswell'
2021-12-13T16:13:55.0332437Z mkdir -p /usr/local/bin
2021-12-13T16:13:55.0344913Z mkdir -p /usr/local/etc/roswell/patch
2021-12-13T16:13:55.0365454Z mkdir -p /usr/local/share/man
2021-12-13T16:13:55.0377343Z install -c ros /usr/local/bin
2021-12-13T16:13:55.0828765Z install -c -m 644 lisp/helper.el lisp/init.lisp lisp/util.lisp lisp/util-main.lisp lisp/util-swank.lisp lisp/locations.lisp lisp/patch-quicklisp.lisp lisp/extend-quicklisp.lisp lisp/extend-quicklisp-system.lisp lisp/system.lisp lisp/balus.ros lisp/build.ros lisp/build-ros.lisp lisp/build-asd.lisp lisp/checkout.ros lisp/client.ros lisp/client-swank.lisp lisp/config.ros lisp/compile-file.ros lisp/util-config.lisp lisp/ecl-config.ros lisp/emacs.ros lisp/exec.ros lisp/dist.ros lisp/dist-list.lisp lisp/dist-clean.lisp lisp/dist-enable.lisp lisp/dist-disable.lisp lisp/dist-add.lisp lisp/dist-delete.lisp lisp/dist-use.lisp lisp/dist-versions.lisp lisp/dist-preference.lisp lisp/dist-default.lisp lisp/fmt.ros lisp/get.ros lisp/git.ros lisp/hg.ros lisp/run.ros lisp/setup.ros lisp/shell.ros lisp/version.ros lisp/wait.ros lisp/delete.ros lisp/delete-default.lisp lisp/delete-dump.lisp lisp/delete-git.lisp lisp/delete-asdf.lisp lisp/delete-env.lisp lisp/dump.ros lisp/util-dump.lisp lisp/dump-ccl.lisp lisp/dump-clisp.lisp lisp/dump-cmucl.lisp lisp/dump-ecl.lisp lisp/dump-sbcl.lisp lisp/help.ros lisp/help-install.lisp lisp/help-options.lisp lisp/help-run.lisp lisp/init.ros lisp/init-default.lisp lisp/init-env.lisp lisp/init-dist.lisp lisp/install.ros lisp/util-install.lisp lisp/util-install-quicklisp.lisp lisp/install+7zip.lisp lisp/install-abcl-bin.lisp lisp/install-allegro.lisp lisp/install-ccl-bin.lisp lisp/install-clasp-bin.lisp lisp/install-clasp.lisp lisp/install-clisp.lisp lisp/install-clisp-head.lisp lisp/install-cmu-bin.lisp lisp/install-ecl.lisp lisp/install-quicklisp.lisp lisp/install-sbcl-bin.lisp lisp/install-sbcl.lisp lisp/install-sbcl-source.lisp lisp/install-sbcl-head.lisp lisp/install-slime.lisp lisp/install-sly.lisp lisp/install-lispworks.lisp lisp/install-mkcl.lisp lisp/install-npt.lisp lisp/install+externals-clasp.lisp lisp/install+ffcall.lisp lisp/install+msys2.lisp lisp/install+sigsegv.lisp lisp/install-asdf.lisp lisp/serve.ros lisp/serve-default.lisp lisp/serve-swank.lisp lisp/update.ros lisp/update-git.lisp lisp/update-hg.lisp lisp/update-quicklisp.lisp lisp/update-default.lisp lisp/list.ros lisp/list-default.lisp lisp/list-dump.lisp lisp/list-git.lisp lisp/list-installed.lisp lisp/list-versions.lisp lisp/list-asdf.lisp lisp/list-env.lisp lisp/make-depends.ros lisp/template.ros lisp/util-template.lisp lisp/use.ros lisp/util-use.lisp lisp/use-asdf.lisp lisp/use-env.lisp lisp/which.ros /usr/local/etc/roswell
2021-12-13T16:13:55.0886247Z install -c -m 644 patch/sbcl-1.3.11.patch patch/sbcl-posix-tests.patch /usr/local/etc/roswell/patch
2021-12-13T16:13:55.0920635Z install -c man/ros.1 man/ros-checkout.1 man/ros-dump.1 man/ros-init.1 man/ros-install.1 man/ros-list.1 man/ros-setup.1 man/ros-template.1 man/ros-config.1 man/ros-delete.1 man/ros-emacs.1 man/ros-run.1 man/ros-use.1 man/ros-wait.1 man/ros-asdf.1 man/ros-build.1 man/ros-update.1 man/ros-help.1 man/ros-client.1 man/ros-serve.1 /usr/local/share/man
2021-12-13T16:13:55.0952547Z make: Leaving directory '/tmp/roswell'
2021-12-13T16:13:55.0965180Z + rm -rf /tmp/roswell-21.10.14.111-linux-x86_64.tar.bz2
2021-12-13T16:13:55.0995816Z + rm -rf /tmp/roswell
2021-12-13T16:13:55.1048168Z + install_roswell_src
2021-12-13T16:13:55.1048717Z + which ros
2021-12-13T16:13:55.1095662Z + echo Roswell has been installed.
2021-12-13T16:13:55.1096367Z Roswell has been installed.
2021-12-13T16:13:55.1147577Z + install_sbcl_bin
2021-12-13T16:13:55.1148915Z Installing ccl-bin/1.12...
2021-12-13T16:13:55.1150968Z + true
2021-12-13T16:13:55.1155762Z + install_lisp_dependency
2021-12-13T16:13:55.1156906Z + install_lisp
2021-12-13T16:13:55.1158428Z + echo Installing ccl-bin/1.12...
2021-12-13T16:13:55.1159754Z + ros install ccl-bin/1.12
2021-12-13T16:14:00.6883645Z Installing ccl-bin/1.12...
2021-12-13T16:14:00.6884859Z Skip downloading https://github.com/roswell/ccl_bin/releases/download/1.12/ccl-1.12-linuxx86.tar.gz
2021-12-13T16:14:00.6912956Z specify download.force=t to download it again.
2021-12-13T16:14:00.6913420Z 
2021-12-13T16:14:00.6914851Z Extracting archive:/home/runner/.roswell/archives/ccl-1.12-linuxx86.tar.gz
2021-12-13T16:14:01.5493491Z Making core for Roswell...
2021-12-13T16:14:02.2202744Z building dump:/home/runner/.roswell/env/roswell/impls/x86-64/linux/sbcl-bin/2.1.11/dump/roswell.core
2021-12-13T16:14:19.9945778Z WARNING: :SB-EVAL is no longer present in *FEATURES*
2021-12-13T16:14:23.7179525Z + ros use ccl-bin/1.12
2021-12-13T16:14:23.9788985Z + install_asdf
2021-12-13T16:14:23.9790304Z $ ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup
2021-12-13T16:14:23.9792337Z + log ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup
2021-12-13T16:14:23.9793962Z + echo $ ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup
2021-12-13T16:14:23.9795321Z + ros quicklisp.dist=http://beta.quicklisp.org/dist/quicklisp.txt setup
2021-12-13T16:14:24.7061017Z + echo
2021-12-13T16:14:24.7061326Z 
2021-12-13T16:14:24.7061980Z $ ros version
2021-12-13T16:14:24.7066514Z + [  ]
2021-12-13T16:14:24.7067129Z + show_setup
2021-12-13T16:14:24.7067695Z + log ros version
2021-12-13T16:14:24.7068368Z + echo $ ros version
2021-12-13T16:14:24.7068931Z + ros version
2021-12-13T16:14:25.0031382Z roswell 21.10.14.111(NO-GIT-REVISION)
2021-12-13T16:14:25.0032159Z build with gcc (Alpine 10.2.1_pre1) 10.2.1 20201203
2021-12-13T16:14:25.0033228Z libcurl=7.76.1
2021-12-13T16:14:25.0259576Z Quicklisp=2021-02-13
2021-12-13T16:14:25.0260640Z Dist=2021-12-09
2021-12-13T16:14:25.0261538Z lispdir='/usr/local/etc/roswell/'
2021-12-13T16:14:25.0263023Z homedir='/home/runner/.roswell/'
2021-12-13T16:14:25.0264081Z sbcl-bin-variant=''
2021-12-13T16:14:25.0277518Z + echo
2021-12-13T16:14:25.0277805Z 
2021-12-13T16:14:25.0279300Z + ros -e (format t "~&~A ~A up and running! (ASDF ~A)~2%"
2021-12-13T16:14:25.0280723Z                     (lisp-implementation-type)
2021-12-13T16:14:25.0281962Z                     (lisp-implementation-version)
2021-12-13T16:14:25.0283214Z                     #+asdf(asdf:asdf-version) #-asdf "not required")
2021-12-13T16:14:28.1692249Z + setup_source_regisry
2021-12-13T16:14:28.1693478Z Clozure Common Lisp Version 1.12 (v1.12) LinuxX8664 up and running! (ASDF 3.3.3)
2021-12-13T16:14:28.1695703Z + [  ]
2021-12-13T16:14:28.1696174Z 
2021-12-13T16:14:28.1705201Z + ASDF_SR_CONF_DIR=/home/runner/.config/common-lisp/source-registry.conf.d
2021-12-13T16:14:28.1707548Z + ASDF_SR_CONF_FILE=/home/runner/.config/common-lisp/source-registry.conf.d/ci.conf
2021-12-13T16:14:28.1708485Z + LOCAL_LISP_TREE=/home/runner/lisp
2021-12-13T16:14:28.1709597Z + mkdir -p /home/runner/.config/common-lisp/source-registry.conf.d
2021-12-13T16:14:28.1710682Z + mkdir -p /home/runner/lisp
2021-12-13T16:14:28.1723587Z + [  ]
2021-12-13T16:14:28.1724269Z + [  ]
2021-12-13T16:14:28.1725254Z + [ /home/runner/work/ci-example/ci-example ]
2021-12-13T16:14:28.1726119Z + uname -s
2021-12-13T16:14:28.1735092Z + grep -E MSYS_NT|MINGW
2021-12-13T16:14:28.1750734Z + echo (:tree "/home/runner/work/ci-example/ci-example/")
2021-12-13T16:14:28.1752020Z ASDF source registry configurations at /home/runner/.config/common-lisp/source-registry.conf.d/ci.conf.
2021-12-13T16:14:28.1753518Z + echo (:tree "/home/runner/lisp/")
2021-12-13T16:14:28.1754823Z + echo ASDF source registry configurations at /home/runner/.config/common-lisp/source-registry.conf.d/ci.conf.
2021-12-13T16:14:28.1755981Z + exit 0
2021-12-13T16:14:28.1808537Z ##[group]Run ros -e '(format t "~a:~a on ~a~%...~%~%" (lisp-implementation-type) (lisp-implementation-version) (machine-type))'
2021-12-13T16:14:28.1810383Z [36;1mros -e '(format t "~a:~a on ~a~%...~%~%" (lisp-implementation-type) (lisp-implementation-version) (machine-type))'[0m
2021-12-13T16:14:28.1811625Z [36;1mros -e '(format t " fixnum bits:~a~%" (integer-length most-positive-fixnum))'[0m
2021-12-13T16:14:28.1812581Z [36;1mros -e "(ql:quickload 'trivial-features)" -e '(format t "features = ~s~%" *features*)'[0m
2021-12-13T16:14:28.1860081Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2021-12-13T16:14:28.1860614Z ##[endgroup]
2021-12-13T16:14:30.1102861Z Clozure Common Lisp:Version 1.12 (v1.12) LinuxX8664 on x86_64
2021-12-13T16:14:30.1103959Z ...
2021-12-13T16:14:30.1104421Z 
2021-12-13T16:14:32.0433764Z  fixnum bits:60
2021-12-13T16:14:33.9863191Z To load "trivial-features":
2021-12-13T16:14:33.9864295Z   Load 1 ASDF system:
2021-12-13T16:14:33.9865367Z     trivial-features
2021-12-13T16:14:33.9964195Z ; Loading "trivial-features"
2021-12-13T16:14:33.9965647Z 
2021-12-13T16:14:33.9970802Z features = (:64-BIT :LITTLE-ENDIAN :QUICKLISP :QUICKLISP-SUPPORT-HTTPS :ASDF3.3 :ASDF3.2 :ASDF3.1 :ASDF3 :ASDF2 :ASDF :OS-UNIX :ASDF-UNICODE :ROS.INIT :PRIMARY-CLASSES :COMMON-LISP :OPENMCL :CCL :CCL-1.2 :CCL-1.3 :CCL-1.4 :CCL-1.5 :CCL-1.6 :CCL-1.7 :CCL-1.8 :CCL-1.9 :CCL-1.10 :CCL-1.11 :CCL-1.12 :CLOZURE :CLOZURE-COMMON-LISP :ANSI-CL :UNIX :OPENMCL-UNICODE-STRINGS :IPV6 :OPENMCL-NATIVE-THREADS :OPENMCL-PARTIAL-MOP :MCL-COMMON-MOP-SUBSET :OPENMCL-MOP-2 :OPENMCL-PRIVATE-HASH-TABLES :STATIC-CONSES-SHOULD-WORK-WITH-EGC-IN-CCL :PACKAGE-LOCAL-NICKNAMES :X86-64 :X86_64 :X86-TARGET :X86-HOST :X8664-TARGET :X8664-HOST :LINUX-HOST :LINUX-TARGET :LINUXX86-TARGET :LINUXX8664-TARGET :LINUXX8664-HOST :64-BIT-TARGET :64-BIT-HOST :LINUX :LITTLE-ENDIAN-TARGET :LITTLE-ENDIAN-HOST)
2021-12-13T16:14:34.0046024Z ##[group]Run ros -e "(ql:update-all-dists :prompt nil)"
2021-12-13T16:14:34.0046855Z [36;1mros -e "(ql:update-all-dists :prompt nil)"[0m
2021-12-13T16:14:34.0092087Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2021-12-13T16:14:34.0092800Z ##[endgroup]
2021-12-13T16:14:35.9894794Z Downloading http://beta.quicklisp.org/dist/quicklisp.txt
2021-12-13T16:14:36.1395111Z 1 dist to check.
2021-12-13T16:14:36.2094509Z 
2021-12-13T16:14:36.2110337Z [##########################################################################]100%
2021-12-13T16:14:36.2217696Z You already have the latest version of "quicklisp": 2021-12-09.
2021-12-13T16:14:36.2282253Z ##[group]Run ros -e '(handler-bind (#+asdf3.2(asdf:bad-SYSTEM-NAME (function MUFFLE-WARNING))) (handler-case (ql:quickload :ci-example/test) (error (a) (format t "caught error ~s~%~a~%" a a) (uiop:quit 123))))' -e '(ci-example.test:run-tests-for-ci)'
2021-12-13T16:14:36.2284254Z [36;1mros -e '(handler-bind (#+asdf3.2(asdf:bad-SYSTEM-NAME (function MUFFLE-WARNING))) (handler-case (ql:quickload :ci-example/test) (error (a) (format t "caught error ~s~%~a~%" a a) (uiop:quit 123))))' -e '(ci-example.test:run-tests-for-ci)'[0m
2021-12-13T16:14:36.2334335Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2021-12-13T16:14:36.2334874Z ##[endgroup]
2021-12-13T16:14:38.1719739Z To load "ci-example/test":
2021-12-13T16:14:38.1721011Z   Load 1 ASDF system:
2021-12-13T16:14:38.1722059Z     ci-example/test
2021-12-13T16:14:38.1945531Z ; Loading "ci-example/test"
2021-12-13T16:14:38.4079301Z [package alexandria]..............................
2021-12-13T16:14:38.7714023Z ..................................................
2021-12-13T16:14:38.8597601Z ..................................................
2021-12-13T16:14:38.9023316Z [package alexandria-2]............................
2021-12-13T16:14:38.9065372Z [package ci-example]..............................
2021-12-13T16:14:38.9122937Z [package ci-example.test]
2021-12-13T16:14:38.9972281Z Post job cleanup.
2021-12-13T16:14:39.0505085Z Cache hit occurred on the primary key Linux-dot-roswell-ccl-bin/1.12-24c4cab3bb5bbaee693a99033b2d7f197eea5cd180d17a7dd2af7d366dfe0d27, not saving cache.
2021-12-13T16:14:39.0647117Z Post job cleanup.
2021-12-13T16:14:39.2116436Z [command]/usr/bin/git version
2021-12-13T16:14:39.2168399Z git version 2.34.1
2021-12-13T16:14:39.2215086Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2021-12-13T16:14:39.2255419Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2021-12-13T16:14:39.2534603Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2021-12-13T16:14:39.2570979Z http.https://github.com/.extraheader
2021-12-13T16:14:39.2582914Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2021-12-13T16:14:39.2627325Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2021-12-13T16:14:39.2942355Z Cleaning up orphan processes

```