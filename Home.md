You are using mini-dinstall to host your deb repo, make frequent commits to it and are tired of "Hashsum mismatch" errors during apt-get update (cause Packages, Sources and Release are not published simultaneously)?
You can use this branch to solve that problem.

The single commit adds the _atomic_release_ option, that makes Release, Sources, Packages (and their packed copies) to be published at one moment (to be used with generate_release option).

mini-dinstall.conf
> To publish indexes simultaneously by default 

> [DEFAULT]

> atomic_release = 1 

> or you can turn it on in even section:

> [unstable]

> atomic_release = 1

