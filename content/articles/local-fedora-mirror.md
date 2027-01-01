+++
date = '2026-09-06T01:50:01-04:00'
lastmod = '2026-12-31T22:00:00-05:00'
title = 'Local Fedora Mirror'                                      
description = 'Building a lightweight local mirror of Fedora repositories with dnf reposync, createrepo_c and nginx.'
categories = ['tech']
tags = ['software','Fedora']
+++
If you maintain more than a few Fedora systems, having each machine download
the same updates through your internet connection can waste time and bandwidth.
A local repository mirror lets you download those packages once to your network
and reuse them. It can also serve your own locally produced packages to your
systems.

## Planning

This script is a deliberately simple setup, not the Fedora MirrorManager 
[Mirror Management System](https://fedoraproject.org/wiki/Infrastructure/Mirroring)
which may be more appropriate depending on what you are doing. This script can
be hosted on a physical or virtual server, and the architectures and releases it
mirrors do not have to match that server's own. Mirroring the actively updated
repositories for x86_64 can take upwards of 550 GiB with the default settings
below, and adding aarch64 takes roughly another 240 GiB, so it is probably worth
giving it its own drive. Whether that is part of the root filesystem or a
dedicated mount, the script and steps below assume that storage is at
`/opt/mirror`.

After setup, the routine operations can run from a non-root account. I call it
`muser` ("mirror user") below, but any account works.

Specifically:

- It mirrors whichever architectures you list, by default just that of the
  mirror server. The x86_64 tree includes the i686 packages, as Fedora's own
  does, and every tree includes the noarch packages.
- Each noarch RPM in Fedora's repositories is the same file for every
  architecture, so the script downloads it once and hard-links it into the other
  architectures' trees. All of the trees must be on one filesystem for that to
  work; otherwise each tree downloads its own copy. For three releases of x86_64
  and aarch64, this saves about 200 GiB of both storage and downloading.
- Beyond that, it does not do the full hard-linking that the officially
  supported mirror tools do. In exchange, it needs no coordination with mirror hosts and uses
  [dnf reposync](https://dnf5.readthedocs.io/en/latest/dnf5_plugins/reposync.8.html)
  and dnf's built-in mirror selection to fetch from an appropriate upstream
  mirror. The reposync documentation describes architecture selection, destination
  paths, deletion of packages removed upstream, and metadata downloading.
- By default it keeps the Fedora release running on the server and the two
  previous releases, so upgrading the server moves the mirror to the new release.
  Since Fedora only supports the current release and the previous release with
  updates, this should be sufficient for an update server. You can instead set
  the newest release, and the number to keep, yourself.
- It can publish a directory of your own packages as an additional repository.
- It does *not* currently mirror Rawhide or testing.
- With `--download-metadata`, reposync can retain upstream repository
  metadata instead of rebuilding it with `createrepo_c`. Do not combine that
  approach with `--newest-only` without accounting for metadata that still
  refers to omitted older packages. Additionally we don't use that in this
  script because we keep only the newest version of each package.

You can serve the mirror securely by configuring nginx for TLS with a
certificate from [Let's Encrypt](https://letsencrypt.org/), issued by any
[ACME client](https://letsencrypt.org/docs/client-options/).

## Setup

```sh
sudo dnf install dnf5-plugins nginx createrepo_c

# modify /etc/nginx/nginx.conf to use /opt/mirror as its directory
# by changing the root directive to /opt/mirror
sudo vi /etc/nginx/nginx.conf

# one directory for an architecture you will mirror; the script creates the rest
sudo mkdir -p /opt/mirror/x86_64/

# assuming you have SELinux enabled
sudo semanage fcontext -a -t httpd_sys_content_t "/opt/mirror(/.*)?"
sudo restorecon -Rv /opt/mirror
```

The `semanage fcontext` rule labels the mirror so SELinux lets nginx read it
(see Red Hat's guide to
[Setting up nginx](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/deploying_web_servers_and_reverse_proxies/setting-up-and-configuring-nginx) which talks about configuring the contexts),
and `restorecon` applies the label to files already in place. The mirror
directory, with at least one architecture directory in it, must exist before the
script runs. The script refuses to start without one, so that a drive that failed
to mount does not result in filling the root filesystem.

## The mirror script

The script is in the
[DNFLocalMirror](https://github.com/hdholm/DNFLocalMirror) repository. As the
user that will run the mirror:

```sh
git clone https://github.com/hdholm/DNFLocalMirror.git ~/DNFLocalMirror
cd ~/DNFLocalMirror
cp mirror.conf.example mirror.conf
vi mirror.conf
```

The only setting you must change in `mirror.conf` is `dl_host`, the hostname your
clients will use to reach the mirror. With nothing else set, the script mirrors
the server's own architecture and release. To mirror others, list them:

```sh
dl_host=dl.example.com

# Any of x86_64, aarch64, ppc64le and s390x
arches=(x86_64 aarch64)

# Releases 44 and 43, whatever this server runs
release_number=44
releases_kept=2

# Repositories to mirror in addition to "fedora" itself ...
repos=(updates google-chrome fedora-cisco-openh264)
# ... and a different list for one architecture
arch_repos[aarch64]="updates fedora-cisco-openh264"

# Your own packages, if you have any
local_packages=/opt/mirror/local-packages
```

Notes on the script:

- **Other architectures.** Listing an architecture with reposync's `-a` option is
  not enough, because that only filters the packages within a repository. Each
  Fedora architecture is a separate repository, chosen by `$basearch` in its URL.
  The script passes dnf's `--forcearch` option, which changes `$basearch`, and
  `--releasever`, which does the same for the release. Nothing from the other
  architecture is executed, so no emulation is needed.
- **noarch packages.** Before syncing a repository, the script asks dnf which
  noarch packages it contains and hard-links any that another architecture's tree
  already has. Reposync then checks them against the upstream checksums and
  downloads only the rest. Removing an outdated package from one tree leaves the
  other trees' links alone.
- **Be careful which repositories share noarch packages.** Reposync replaces a
  file whose checksum is wrong by writing over it in place, which changes every
  hard link to it. That is harmless when the file really is the same everywhere,
  as in Fedora's own repositories. Repositories such as
  [Copr](https://copr.fedorainfracloud.org/) can build a noarch package separately
  for each architecture, giving different files the same name, and linking those
  would have each architecture break the other's copy. Only the repositories in
  `shared_noarch_repos` (by default `fedora` and `updates`) are linked.
- **Unreachable repositories.** Fedora sets `skip_if_unavailable` for third-party
  repositories. With that set, reposync treats a repository it cannot reach as an
  empty one, and `--delete` then removes your whole copy of it. The script turns
  the setting off, so an outage is reported and the packages are kept. *If you
  use the earlier version of this script, which did not do this, it is worth
  updating.*
- **Old releases.** Releases older than the oldest you keep are deleted, but only
  after checking that upstream has the newest one, so that a mistyped
  `release_number` does not remove everything. Removing an architecture from the
  list stops updating its directory but does not delete it.
- The `-u` option to `createrepo_c` records in the metadata the URL your
  clients will use. See the
  [createrepo_c documentation](https://github.com/rpm-software-management/createrepo_c)
  for the other options.
- The repositories you list must already be configured on the mirror host, and
  one that does not run Fedora needs Fedora's repository definitions added and
  `release_number` set. Drop `google-chrome` and `fedora-cisco-openh264` if you do
  not use them. Fedora documents the Cisco repository in its
  [OpenH264 guide](https://docs.fedoraproject.org/en-US/quick-docs/openh264/).

If you already have a mirror from the earlier version of this script, you can
point the new one at it. The first run rechecks the `fedora` repository of each
release without downloading it again, and a newly added architecture links its
noarch packages from the existing tree.

### Google Chrome on aarch64

Google publishes Chrome for aarch64 as well, but the `google-chrome` repository
definition that Fedora provides has x86_64 written into its URL. To mirror Chrome
for aarch64, leave `google-chrome` in that architecture's list and correct the
URL on the mirror host:

```sh
sudo dnf config-manager setopt google-chrome.baseurl='https://dl.google.com/linux/chrome/rpm/stable/$basearch'
```

### Local packages

To serve your own packages as well, set `local_packages` to a directory and put
the RPMs in it. The script publishes them as a repository named `local` next to
the Fedora ones:

- Each package goes to the architectures it was built for, and noarch packages go
  to all of them. The architecture is read from the package itself.
- Packages are published for every release you mirror. If a package is only for
  one release, as anything built against that release's libraries usually is, put
  it in a subdirectory named for the release, such as
  `/opt/mirror/local-packages/44/`.
- Other subdirectories are searched too, so the directory can have the layout that
  `rpmbuild` produces. Source packages are ignored.
- The directory stays yours: the script only reads it, and the user running the
  script needs permission to do so. Packages you add, replace or remove there are
  added, replaced or removed in the mirror on the next run. A package that is
  incomplete, perhaps because it is still being copied, is reported and skipped
  until a later run.

The packages are copied into the mirror rather than linked from your directory. A
hard link would share the original's permissions and SELinux label, and a package
built in a home directory has a label that nginx is not allowed to read. The
copies are then hard-linked between the mirror's own trees.

## Scheduling

Finally, update the file permissions and make a crontab for the user that will
be running the mirror.
```sh
sudo chown -R muser:muser /opt/mirror
sudo EDITOR=vi crontab -e -u muser
```

```sh
SHELL = /bin/bash

47 */3 * * * /home/muser/DNFLocalMirror/mirror.sh
```

That runs the script at 47 minutes past the hour, every three hours. The odd
minute avoids hitting upstream mirrors at the top of the hour.  Depending on
your needs, running it once a day or less may be appropriate.

## Using the mirror

[As of Fedora 45](https://discussion.fedoraproject.org/t/f45-change-proposal-relocate-rpm-repo-configs-to-usr-selfcontained/188916),
the default repositories are defined in `/usr/share/dnf5/repos.d/` and are no
longer in `/etc`.  Rather than modifying the default repository configurations
directly, it is better to use
[`config-manager`](https://dnf5.readthedocs.io/en/latest/dnf5_plugins/config-manager.8.html)
to change the location of the repositories.  Assuming the
repositories used are as in the example above, the following should be
run on each system that is intended to use the mirror. Each system fills in
`$basearch` and `$releasever` itself, so the commands are the same on every
architecture. Skip any repository you do not mirror for that system's
architecture.
```sh                                                                           
sudo dnf config-manager setopt updates.baseurl='https://dl.example.com/$basearch/$releasever/updates/'
sudo dnf config-manager setopt updates.metalink=                                
sudo dnf config-manager setopt fedora.baseurl='https://dl.example.com/$basearch/$releasever/fedora/'
sudo dnf config-manager setopt fedora.metalink=                                 
sudo dnf config-manager setopt fedora-cisco-openh264.baseurl='https://dl.example.com/$basearch/$releasever/fedora-cisco-openh264/'
sudo dnf config-manager setopt fedora-cisco-openh264.metalink=                  
sudo dnf config-manager setopt google-chrome.baseurl='https://dl.example.com/$basearch/$releasever/google-chrome/'
sudo dnf config-manager setopt google-chrome.metalink= 
```                                                                             

If you publish local packages, also add that repository to each system:
```sh
sudo dnf config-manager addrepo --id=local --set=name='Local packages' \
    --set=baseurl='https://dl.example.com/$basearch/$releasever/local/' \
    --set=gpgcheck=1 --set=gpgkey='https://dl.example.com/RPM-GPG-KEY-local'
```

That expects the packages to be signed, and your public key to be on the mirror.
If you do not already have a signing key, create one on the system where you
build the packages, and tell `rpmsign` to use it:
```sh
sudo dnf install rpm-sign gnupg2
gpg --quick-generate-key 'Local Packages <packages@example.com>' rsa4096 sign 2y
echo '%_gpg_name packages@example.com' >> ~/.rpmmacros
```

The `2y` makes the key expire after two years. Before then, extend it with
`gpg --quick-set-expire <fingerprint> 2y` and export the public key again as below;
systems that have already accepted the key will need the updated copy.

Save the public key where the mirror serves it as `/opt/mirror/RPM-GPG-KEY-local`:
```sh
gpg --export --armor packages@example.com > RPM-GPG-KEY-local
```

Then sign each package before putting it in the local package directory:
```sh
rpmsign --addsign mypackage-1.0-1.noarch.rpm
```

The first time a system installs one of the packages, dnf asks you to accept the
key. It refuses any package from that repository that is not signed. If you would
rather not sign your packages, use `--set=gpgcheck=0` and omit the `gpgkey`
setting; the systems will then trust whatever the mirror serves from that
repository.
