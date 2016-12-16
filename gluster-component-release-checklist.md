Overall:
    ---------------

 - Upgrade one server after the other from 3.{7,8} to 3.9
 - Allow self-healing to happen after a node is upgraded
 - Upgrade clients after all the servers are upgraded 

All of the above is manual

xlators:
--------

Automatic File Replication (AFR)

M: Pranith Karampuri <pkarampu@redhat.com>

S: Maintained

F: xlators/cluster/afr/

Manual
 - memory leak tests for shd
 - Perform upgrade tests with I/O in progress - Not automated

Automated:

 - Run https://github.com/avati/perf-test  and compare it with 3.7, 3.8 - Automated
 - Run automation we have for AFR

BitRot

M: Raghavendra Bhat <rabhat@redhat.com>

S: Maintained

F: xlators/features/bit-rot/

Changelog

M: Aravinda V K <avishwan@redhat.com>

S: Maintained

F: xlators/features/changelog/

Tests:
    Geo-rep tests cover Changelogs too.

Changetimerecorder
M: Dan Lambright <dlambrig@redhat.com>
S: Maintained
F: xlators/features/changetimerecorder/

Distributed Hashing Table (DHT)
M: Raghavendra Gowdappa <rgowdapp@redhat.com>
M: Shyamsundar Ranganathan <srangana@redhat.com>
S: Maintained
F: xlators/cluster/dht/

Erasure Coding
M: Pranith Karampuri <pkarampu@redhat.com>
M: Xavier Hernandez  <xhernandez@datalab.es>
S: Maintained
F: xlators/cluster/ec/

Manual:
1) memory leak tests for shd
2) Perform upgrade tests with I/O in progress - Not automated

Automated:
1) Run https://github.com/avati/perf-test  and compare it with 3.7, 3.8 - Automated

FUSE Bridge
M: Niels de Vos <ndevos@redhat.com>
M: Raghavendra Bhat <rabhat@redhat.com>
S: Maintained
F: xlators/mount/

Index
M: Pranith Karampuri <pkarampu@redhat.com>
S: Maintained
F: xlators/features/index/

Same as afr/ec


IO threads
M: Pranith Karampuri <pkarampu@redhat.com>
S: Maintained
F: xlators/performance/io-threads/

1) Run https://github.com/avati/perf-test  and compare it with 3.7, 3.8 - Automated


Locks
M: Pranith Karampuri <pkarampu@redhat.com>
S: Maintained
F: xlators/features/locks/

1) Same tests as afr/ec
2) posix-locks tests https://github.com/linux-test-project/ltp/tree/master/testcases/network/nfsv4/locks - Automated


Marker
M: Raghavendra Gowdappa <rgowdapp@redhat.com>
S: Maintained
F: xlators/features/marker/


---
NFS/
M: Niels de Vos <ndevos@redhat.com>
S: Maintained
F: xlators/nfs/server/

Manual:

    run cthon04

    install autofs on a client, start the automount service and use /net/<server>/<volume>/....

---

Performance
M: Raghavendra Gowdappa <rgowdapp@redhat.com>
S: Maintained
F: xlators/performance/

* Run https://github.com/avati/perf-test  and compare it with 3.7, 3.8 - Automated

Posix:
M: Pranith Karampuri <pkarampu@redhat.com>
M: Raghavendra Bhat <raghavendra@redhat.com>
S: Maintained
F: xlators/storage/posix/

Same tests as afr/ec

Quota
M: Raghavendra Gowdappa <rgowdapp@redhat.com>
S: Maintained
F: xlators/features/quota/

Tiering
M: Dan Lambright <dlambrig@redhat.com>
M: Nithya Balachandran <nbalacha@redhat.com>
S: Maintained
F: xlators/cluster/dht/src/tier.c
F: xlators/features/changetimerecorder
F: libglusterfs/src/gfdb
W: http://www.gluster.org/community/documentation/index.php/Features/data-classification

- attach/detach tier , 8 nodes , while I/O is running
- hi watermark tests, we do not run out of space on hot tier
- low watermark tests, promote in such cases
- promotion and demotion happen according to expected behaviors
- counters work as expected
- pass all t file tests
- various file ops (open fd, rename, append, dir creations, dir deletion, lookups) + attach tier
- various file ops (open fd, rename, append, dir creations, dir deletion, lookups) + detach tier
- No avalanche of promotion/demotion towards watermark levels
- EC and dist-rep cold tier

Negative cases:

 - Add,remove,replace brick doesn't work
 - failure of nodes, glusterd, bricks etc doesn't impact IO

Basic interop:

 - quota, snapshot features work as expected on tiered vol


Upcall
M: Niels de Vos <ndevos@redhat.com>
S: Maintained
F: xlators/features/upcall/

Manual:
    1) Test cache-invalidation feature using NFS-Ganesha HA setup and  latest md-cache/upcall integration.
    2) Verify the files created/deleted from one client are visible from another client.
    3) Verify if directory entries are also invalidated/updated appropriately.
    4) Also if it is just stat/lookup/read calls from multiple clients, there shouldn't be any upcall sent.
(Other md-cache related tests should be covered under md-cache xlator).

Other bits of code:
-------------------

Doc
M: Humble Chirammal <hchiramm@redhat.com>
M: Raghavendra Talur <rtalur@redhat.com>
M: Prashanth Pai <ppai@redhat.com>
S: Maintained
F: doc/

Geo Replication
M: Aravinda V K <avishwan@redhat.com>
S: Maintained
F: geo-replication/

Tests:
    Regression tests covers positive cases. But disabled in Upstream.  We can run rsync/tarssh regression tests

Glupy
S: Orphan
F: xlators/features/glupy/

---
libgfapi
M: Niels de Vos <ndevos@redhat.com>
M: Shyamsundar Ranganathan <srangana@redhat.com>
S: Maintained
F: api/

test known applications, run their test-suites:

    glusterfs-coreutils (has test suite in repo)

    libgfapi-python (has test suite in repo)

    nfs-ganesha (pynfs and cthon04 tests)

    Samba (test?)

    QEMU (run qemu binary and qemu-img with gluster:// URL, possibly/somehow run Advocado suite)

    Add-brick/replace-brick/remove-brick while I/O is in progress.


Check with objdump if there are no symbols in libgfapi.so that have a version higher than is being released.
---

libgfdb
M: Dan Lambright <dlambrig@redhat.com>
S: Maintained
F: libglusterfs/src/gfdb/

libglusterfs
M: Niels de Vos <ndevos@redhat.com>
M: Pranith Karampuri <pkarampu@redhat.com>
S: Maintained
F: libglusterfs/

same as afr/ec which tests good amount of the infra present in libglusterfs.

Management Daemon
M: Kaushal Madappa <kmadapp@redhat.com>
M: Atin Mukherjee <amukherj@redhat.com>
S: Maintained
F: cli/
F: xlators/mgmt/

    https://public.pad.fsfe.org/p/glusterd-release-checklist


Remote Procedure Call subsystem
M: Raghavendra Gowdappa <rgowdapp@redhat.com>
S: Maintained
F: rpc/

Snapshot
M: Rajesh Joseph <rjoseph@redhat.com>
S: Maintained
F: xlators/mgmt/glusterd/src/glusterd-snap*
F: extras/snap-scheduler.py

The following set of automated and manual tests need to pass       before doing a release for snapshot component:
      1. The entire snapshot regression suite present in the source       repository, which as of now consist of: 
      a. ./basic/volume-snapshot.t
        b. ./basic/volume-snapshot-clone.t
        c. ./basic/volume-snapshot-xml.t
        d. All tests present in ./bugs/snapshot
             2. Manual test of using snapshot scheduler.
      3. Till the eventing test framework is integrated with the       regression suite, manual test of all 28 snapshot events.

Events APIs
M: Aravinda VK <avishwan@redhat.com>
S: Maintained
F: events/
F: libglusterfs/src/events*
F: libglusterfs/src/eventtypes*
F: extras/systemd/glustereventsd*

Automated:
    Regression tests patch is under review. We can run eventsapi regression tests which covers all the events.

Distribution Specific:
----------------------
Build:
M: Kaleb Keithley <kkeithle@redhat.com>
M: Niels de Vos <ndevos@redhat.com>
S: Maintained

Debian Packaging
M: Patrick Matthäi <pmatthaei@debian.org>
M: Louis Zuckerman <me@louiszuckerman.com>
M: Kaleb S. KEITHLEY (kkeithle@redhat.com
S: Maintained
W: http://packages.qa.debian.org/g/glusterfs.html
T: https://github.com/gluster/glusterfs-debian

Fedora Packaging
M: glusterfs-owner@fedoraproject.org
M: Humble Chirammal <hchiramm@redhat.com>
M: Kaleb Keithley <kkeithle@redhat.com>
M: Niels de Vos <ndevos@redhat.com>
S: Maintained
W: https://apps.fedoraproject.org/packages/glusterfs
T: http://pkgs.fedoraproject.org/git/glusterfs.git

FreeBSD port
S: Orphan

MacOS X port
S: Orphan

NetBSD Packaging
M: Emmanuel Dreyfus <manu@netbsd.org>
S: Maintained
W: http://pkgsrc.se/filesystems/glusterfs

Ubuntu Packaging
M: Louis Zuckerman <me@louiszuckerman.com>
M: Kaleb S. KEITHLEY (kkeithle@redhat.com
S: Maintained
W: http://download.gluster.org/pub/gluster/glusterfs/LATEST/Ubuntu/Ubuntu.README
T: https://github.com/gluster/glusterfs-debian

SuSE Packaging
M: Kaleb S. KEITHLEY (kkeithle@redhat.com
S: Maintained
W: http://download.gluster.org/pub/gluster/glusterfs/LATEST/SuSE/SuSE.README
T: https://github.com/gluster/glusterfs-suse

Related projects
----------------
Gluster Openstack Swift
M: Thiago da Silva <tdasilva@redhat.com>
S: Maintained
T: https://github.com/gluster/gluster-swift.git

As per Prashanth Pai, we have unit/functoinal tests in gluster-swift. At the moment it will be manual test before release.


GlusterFS Hadoop HCFS plugin
M: Jay Vyas <jvyas@redhat.com>
S: Maintained
W: https://github.com/gluster/glusterfs-hadoop/wiki
T: https://github.com/gluster/glusterfs-hadoop.git

NFS-Ganesha FSAL plugin
M: Kaleb Keithley <kkeithle@redhat.com>
S: Maintained
T: git://github.com/nfs-ganesha/nfs-ganesha.git
F: src/nfs-ganesha~/src/FSAL/FSAL_GLUSTER/

Manual:
    1. Fresh install of NFS-Ganesha 2.4/2.3 against Gluster 3.9. Run cthon and pynfs tests.
    2. ATM there is known issue with upcall processing in ganesha. With cache-invalidation off, verify the HA setup, failover/failback.
    3. Check with ACL enabled
    4. Run https://github.com/avati/perf-test  and compare it with 3.7, 3.8 
    5. Ensure upgrade works with NFS-Ganesha installation.

QEMU integration
M: Bharata B Rao <bharata@linux.vnet.ibm.com>
S: Maintained
T: git://git.qemu.org/qemu.git
F: block/gluster.c

Samba VFS plugin
M: Raghavendra Talur <rtalur@redhat.com>
M: Jose Rivera <jrivera@redhat.com>
M: Ira Cooper <icooper@redhat.com>
S: Maintained
T: git://git.samba.org/samba.git
F: source3/modules/vfs_glusterfs.c

Manual:
    1. Clean install with Gluster 3.9 and Samba, mount should succeed with Windows client, cifs client , smbclient
    2. Test File creates, edit, ACL set/unset from windows clients
    3. Compare file create, file list, file read, file write times with Gluster 3.8 with default settings.
    4. Perform test 3 with samba cache option on in md-cache.
    5. Ensure upgrade works with Samba installation.
    6. Test for ping pong correctness for ctdb volume, compare lock rates with 3.8 version.
    7. Test for samba vfs_shadow_copy2 integration.
    8. Test for vfs_acl integration.
    9. async io tests


Wireshark dissectors
M: Niels de Vos <ndevos@redhat.com>
S: Maintained
W: https://forge.gluster.org/wireshark
T: http://code.wireshark.org/git/wireshark
F: epan/dissectors/packet-gluster*

