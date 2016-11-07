**Gluster community meetings**\

-   \

Location: \#gluster-meeting on irc.freenode.net\
Time: \
For meetings 30th March (2016) and later:\

-   17:30  IST (Bangalore, etc.)
-   14:00 CEST (Amsterdam, etc.) 
-   13:00 BST (UK)
-   12:00  **UTC**
-   8:00 AM US/Canada EDT
-   5:00 AM US/Canada PDT
-   or in your local shell/terminal: **date -d "12:00 UTC"**

\
**Instructions:**\

-   start with \#startmeeting Gluster community weekly meeting
-   use \#topic, \#action, \#info and \#agreed commands to make notes in
    the minutes
-   end the meeting with \#endmeeting
-   when done, paste the links to the logs in this etherpad
-   prepare the meeting agenda for next week, move the current page

     
\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\
\
\
**Wednesday, 2nd Nov 2016 1200UTC (chair: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-11-02/weekly_community_meeting_nov_2,_2016.2016-11-02-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-11-02/weekly_community_meeting_nov_2,_2016.2016-11-02-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-11-02/weekly_community_meeting_nov_2,_2016.2016-11-02-12.00.log.html>\
\
**---&gt; Topics for discssuion begin here (these are the only topics
that will be discussed during the meeting) &lt;--**\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting moderator: kshlm
-   kkeithley will host the Nov 16 meeting

\
**Open Floor**\

-   Recognising community contributors(Manikandan Selvaganesh)
    -   Are more stats (commits, bugs, mails) good?
    -   Bitergia exists with this info
        <http://projects.bitergia.com/redhat-glusterfs-dashboard/browser/>
    -   \[obnox\] Stats are not the best for recognition
        -   If it is required they should be thourough, fine-grained
    -   \[sankarshan\] Summary of discussions till now
        -   coverage of stats on bitergia is not complete or enough
        -   there are well identified additional ascpects to be
            considered for recognition
        -   a method of recognition will be useful
    -   Everyone agrees we need to find a better method for recognizing
    -   *Carried on from last week*
    -   <https://glusterfs.biterg.io/app/kibana#/dashboard/Overview>
    -   \[nigelb\] Are we clear on what is being asked for? What is the
        problem we are trying to solve
    -   People want to be rewarded for their contributions
    -   As a reward for their work make them maintainers
    -   Need to measure quality, not quantity.
        -   Super tough
    -   nigelb will be taking discussion to mailing list
-   Sending up EasyFix bugs(assigned with a owner) on mailing list so
    that new contributors can get started(May be?)
    (Manikandan Selvaganesh)
    -   Skipped again
-   Glusto Job on Centos CI
    -   <https://ci.centos.org/job/gluster_glusto>
    -   Job setup, needs tweaking to get it 100% functional.
    -   Leverage learaning from 3.9 test day into some tests.
-   (Big notice up top) FSFE pad service is about to be decomissioned.
    Need to find an alternative.
    -   <https://wiki.fsfe.org/Teams/System-Hackers/Decommissioning-Pad>
    -   Pads will turn read-only on Dec 1. And will be deleted Feb 1.
    -   Options
        -   beta.etherpad.org
        -   <https://pad.riseup.net/>
        -   <https://github.com/ether/etherpad-lite/wiki/Sites-that-run-Etherpad-Lite>
    -   Etherpad for live editing documents + Github wiki for
        permanent records.
    -   First find and preserve existing pads. Pick alternative later.

\
---&gt; Topics of discussion end here &lt;---\
\
**---&gt; Update topics begin here (these will not be discussed in the
meeting) &lt;---**\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   Updates
    -   **GD2 (kshlm)**
        -   Volgen-2.0 design and prototype started. More info at
            <https://www.gluster.org/pipermail/gluster-devel/2016-October/051297.html>
    -   Multiplexing
        -   <https://www.gluster.org/pipermail/gluster-devel/2016-November/051364.html>
-   \

**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
-   Info
    -   release-3.9 branched
    -   Release targetted for end of September
    -   Release now 19+ days overdue
-   Updates
    -   \

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.5
-   Next release: 3.8.6
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.6>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.6&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.6 
-   Updates
    -   &lt;add updates here&gt;

\
\
**GlusterFS 3.7**\

-   Current release: 3.7.16
-   Next release: 3.7.17
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.17>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.17&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.17: samikshan + kshlm
-   Updates
    -   Release planned for later today. Got delayed because of holidays
        in India.

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6          will be EOLed with 3.9's release in September (but
        is already      effectively EOL right now, only critical fixes
        and security      vulnerabilities

\
**Other initiatives and related projects**\

-   **Infrastructure**
    -   Updates related to Infrastructure
        -   Ongoing work on getting Glusto jobs on Centos CI
        -   Network issue between Centos CI and review.gluster.org
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
        -   ganesha 2.4.1 and (lib)ntirpc-1.4.3) were released. packages
            in Fedora Updates-Testing (soon Updates) and
            Ubuntu Launchpad. Other distributions soon.
        -   now working on 2.5, emphasis on performance and memory
            consum
-   **Samba**
    -   Updates related to Samba and GlusterFS
        -   Regression caused due to
            <https://review.gluster.org/#/c/15332/> is being tracked by
            upstream bug
            <https://bugzilla.samba.org/show_bug.cgi?id=12404> so that
            the fix from master gets backported to release branches.
-   **Heketi/Containers**
    -   Updates related to Heketi and GlusterFS
        -   We have a new repo under Gluster org in Github for anything
            and everything related to Gluster as storage in containers.
            Refer to <https://github.com/gluster/container-storage>
-   **Testing/Glusto**
    -   Updates related to the improvements being made to testing
        GlusterFS
        -   &lt;add updates here&gt;

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
-   atinm to poke 3.9 release mgrs to finish and release
-   obnox to starting discussion of Samba memory solutions
-   jdarcy to discuss dbench smoke test failures on email

\
**Other Updates:**\

-   amye sent out the monthly newsletter-
    <https://www.gluster.org/pipermail/gluster-users/2016-November/028920.html>
-   &lt;add any updates that don't belong in the topics above here&gt;

\
**---&gt; Update topics end here &lt;---**\
\
\
**Recurring Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Remember to add your updates to the next meetings agenda.

\
==========================================================================================================\
\
**Wednesday, 26th Oct 2016 1200UTC (chair: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-26/gluster_community_weekly_meeting_26-oct-2016.2016-10-26-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-26/gluster_community_weekly_meeting_26-oct-2016.2016-10-26-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-26/gluster_community_weekly_meeting_26-oct-2016.2016-10-26-12.00.log.html>\
\
**---&gt; Topics for discssuion begin here (these are the only topics
that will be discussed during the meeting) &lt;--**\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: kshlm\
\
**Open Floor**\

-   &lt; add any topic of discussion here, there will be no
    regular/standard topics of discussion &gt;
-   Recognising community contributors(Manikandan Selvaganesh)
    -   Are more stats (commits, bugs, mails) good?
    -   Bitergia exists with this info
        <http://projects.bitergia.com/redhat-glusterfs-dashboard/browser/>
    -   \[obnox\] Stats are not the best for recognition
        -   If it is required they should be thourough, fine-grained
    -   \[sankarshan\] Summary of discussions till now
        -   coverage of stats on bitergia is not complete or enough
        -   there are well identified additional ascpects to be
            considered for recognition
        -   a method of recognition will be useful
    -   Everyone agrees we need to find a better method for recognizing
    -   This topic will be discussed again next week.
-   Sending up EasyFix bugs(assigned with a owner) on mailing list so
    that new contributors can get started(May be?)
    (Manikandan Selvaganesh)
    -   Not discussed. Carrying forward to next week.
-   Memory management (memory pools, jemalloc, FUSE client leaks etc) //
    post-factum
    -   \[post-factum\] mempools hurt more than they help
    -   *I missed most of the rest of the discussion. Sorry. - kshlm*
    -   obnox will try to follow up on his AI about starting discussions
        around memory management solutions for Gluster+Samba
-   Glusto-Tests: Libs/Tests // shwethaHP
    -   <https://github.com/gluster/glusto-tests>
    -   Almnost all of the core libraries to manage volumes and IO have
        been added.
    -   We are now in a position to begin writing tests using Glusto.
    -   A CI job should be up for Glusto tests. Needs to be confirmed
        with loadtheacc and nigelb
    -   ShwethaHP will continue work on adding BVT tests to the
        community test suite.
-   Call For Papers for DevConf.cz and FOSDEM
    -   <https://devconf.cz>
    -   <https://fosdem.org/2017/news/2016-07-20-call-for-participation/>

\
---&gt; Topics of discussion end here &lt;---\
\
**---&gt; Update topics begin here (these will not be discussed in the
meeting) &lt;---**\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   Updates
    -   \[Shyam\] No progress to report on DHT2, IOW no work ongoing on
        this front at the moment
    -   \[kshlm\] GD2 -
        <https://www.gluster.org/pipermail/gluster-devel/2016-October/051274.html>
    -   \[jdarcy\] Multiplexing -
        <https://www.gluster.org/pipermail/gluster-devel/2016-October/051281.html>
-   \

**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
-   Info
    -   release-3.9 branched
    -   Release targetted for end of September
    -   Release now 19+ days overdue
-   Updates
    -   Aravinda has called for a test day to help speedup verification
        of 3.9
        -   <https://www.gluster.org/pipermail/gluster-devel/2016-October/051262.html>
    -   An RC2 release is planned before test day.

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.5
-   Next release: 3.8.6
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.6>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.6&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.6 
-   Updates
    -   &lt;add updates here&gt;

\
\
**GlusterFS 3.7**\

-   Current release: 3.7.16
-   Next release: 3.7.17
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.17>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.17&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.17: samikshan + kshlm
-   Updates (by kshlm)
    -   Sent out 1 week remaining reminder
        -   <https://www.gluster.org/pipermail/gluster-devel/2016-October/051254.html>
    -   Still on track for 30th.
    -   6 changes merged since 3.7.16
    -   2 changes still on review added since last release
        <https://review.gluster.org/#/q/project:glusterfs+branch:release-3.7+status:open>

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6          will be EOLed with 3.9's release in September (but
        is already      effectively EOL right now, only critical fixes
        and security      vulnerabilities

\
**Other initiatives and related projects**\

-   **Infrastructure**
    -   Updates related to Infrastructure
        -   &lt;add updates here&gt;
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
        -   \[jiffin\]
            <https://www.gluster.org/pipermail/gluster-devel/2016-October/051282.html>
-   **Samba**
    -   Updates related to Samba and GlusterFS
        -   \[Anoop\] Major regression was discovered with a recent
            change in libgfapi(<https://review.gluster.org/#/c/15332/)>
            Following that corresponding changes were made in VFS module
            for GlusterFS in

                 
Samba(<https://git.samba.org/?p=samba.git;a=commit;h=06281e8f1b912540a8cc2a79497b074dbe559d53)>
so as to allocate and free memory for resolved\_path in glfs\_realpath
API properly.\
                  gluster-devel ML thread:
<https://www.gluster.org/pipermail/gluster-devel/2016-October/051231.html>\

-   Almost all performance improvement md-cache patches have been
    merged upstream.
-   Samba new upstream stable versions available now for download:
    v4.5.1, v4.4.7
-   **Heketi/Containers**
-   Updates related to Heketi and GlusterFS
-   We are exploring deployment models for Gluster in Kubernetes.
    Currently leaning towards DaemonSets. See here:
    <http://kubernetes.io/docs/admin/daemons/>
-   **Testing/Glusto**
-   Updates related to the improvements being made to testing GlusterFS
-   &lt;add updates here&gt;

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
    -   In progress: Looked into this a little bit. We can acheive this
        by using kill by pid and child or by process group id. Will try
        to send a POC patch by end of this week.
-   kkeithley to discuss+document  RC tagging guidelines in release
    steps document
    -   (Some of ) This discussion is happening in the 3.9 test day
        mail-thread
        -   <https://www.gluster.org/pipermail/gluster-devel/2016-October/051264.html>
-   atinm to poke 3.9 release mgrs to finish and release
-   kshlm or samikshan will send 3.7.17 reminder
    -   Done.
        <https://www.gluster.org/pipermail/maintainers/2016-October/001588.html>
-   obnox to starting discussion of Samba memory solutions
-   jdarcy to discuss dbench smoke test failures on email
-   kshlm to send email about go bindings to gfapi
    -   Done.
        <https://www.gluster.org/pipermail/gluster-devel/2016-October/051226.html>

\
**Other Updates:**\

-   \[Shyam\] gbench project progressing slowly, attempting to get HW
    where we can run the tests regularly
    (<https://github.com/gluster/gbench> ), more news to the community
    as we settle around our first results from the same.
-   \[Shyam\] Outreachy proposal ended last week, we possibly have 2
    candidates selected one for each project instrumentation
    & documentation. Outreachy updates in progress, so no further news
    to share at the moment.
-   \[Shyam\] Sample project in github for planning and managing Gluster
    priorities and releases up, more news to the community as
    maintainers settle on the workflow for the same
    -   <https://github.com/gluster/test/projects>
    -   <https://github.com/gluster/test/labels>
-   atinm gave an update on work done in (legacy) Glusterd and TLS part
    of RPC
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-October/051273.html>
-   FOSDEM2017 Storage Devroom CFP is now open
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-October/051280.html>
-   &lt;add any updates that don't belong in the topics above here&gt;

\
**---&gt; Update topics end here &lt;---**\
\
\
**Recurring Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Remember to add your updates to the next meetings agenda.

\
==========================================================================================================\
\
\
\
\
**Wednesday, 19th Oct 2016 1200UTC (chair: kkeithley)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-19/gluster_community.2016-10-19-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-19/gluster_community.2016-10-19-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-19/gluster_community.2016-10-19-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: kshlm\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   Release targetted for end of September
    -   Release now 19+ days overdue

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.5
-   Next release: 3.8.6
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.6 

\
\
**GlusterFS 3.7**\

-   Current release: 3.7.16
-   Next release: 3.7.17
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.17>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.17&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.17: samikshan + kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6         will be EOLed with 3.9's release in September (but
        is already     effectively EOL right now, only critical fixes
        and security     vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Infrastructure
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS
-   **Heketi/Containers**
    -   Updates related to Heketi and GlusterFS

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
-   Unassigned
    -   document RC tagging guidelines in release steps document
    -   Discuss RC tagging guidelines on mailing lists

\
**Open Floor**\

-   dbench in smoke tests - lots of spurious failures, little/no info to
    debug
-   memory management - jemalloc and frame-preallocation had little
    effect, but mem-pool changes look
    promising<http://review.gluster.org/#/c/15645/>
    -   <http://review.gluster.org/#/c/15645/>
    -   <http://www.gluster.org/pipermail/gluster-devel/2016-October/051160.html>
-   Add new regular meeting topic for Heketi/Containers?
    -   Done. Thanks kkeithley!
-   gogfapi moved to the Gluster org!
    -   <https://github.com/gluster/gogfapi>

\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
==========================================================================================================\
\
\
\
**Wednesday, 12th Oct 2016 1200UTC (chair: kkeithley)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-12/gluster_community_meeting.2016-10-12-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-12/gluster_community_meeting.2016-10-12-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-10-12/gluster_community_meeting.2016-10-12-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator:\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   Release targetted for end of September
    -   Release now 12+ days overdue

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.4
-   Next release: 3.8.5
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.5  ndevos
    -   last heard it was on track, but it's now two days overdue (due
        to travel?)
    -   will release this week, possibly 13 October.

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.16>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.16&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.17: ???

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6        will be EOLed with 3.9's release in September (but is
        already    effectively EOL right now, only critical fixes and
        security    vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Infrastructure
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
-   Unassigned
    -   document RC tagging guidelines in release steps document
    -   Discuss RC tagging guidelines on mailing lists

\
**Open Floor**\

-   &lt;add stuff here&gt;

\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
==========================================================================================================\
\
**Wednesday, 5th Oct 2016 1200UTC (moderator: ankitraj\]**\
**Logs**\
&lt;add logs here&gt;\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: kkeithley\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   Release targetted for end of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.2
-   Next release: 3.8.3
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.3: ndevos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.16>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.16&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.16: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6       will be EOLed with 3.9's release in September (but is
        already   effectively EOL right now, only critical fixes and
        security   vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Infrastructure
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
-   Unassigned
    -   document RC tagging guidelines in release steps document
    -   Discuss RC tagging guidelines on mailing lists

\
**Open Floor**\

-   &lt;add stuff here&gt;

\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
**Wednesday, 28th Sep 2016 1200UTC (moderator: samikshan\]**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-09-28/weekly_community_meeting_28-sep-2016.2016-09-28-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-09-28/weekly_community_meeting_28-sep-2016.2016-09-28-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-09-28/weekly_community_meeting_28-sep-2016.2016-09-28-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: ankitraj\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
    -   GD2:
        -   dev-release of GlusterD-2.0 is available now:
            <https://github.com/gluster/glusterd2/releases/tag/v4.0dev-1>
        -   <http://www.gluster.org/pipermail/gluster-devel/2016-September/050988.html>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   RC1 tagging was done
    -   Release targetted for end of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.2
-   Next release: 3.8.3
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.3: ndevos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.16>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.16&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.16: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6      will be EOLed with 3.9's release in September (but is
        already  effectively EOL right now, only critical fixes and
        security  vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Moved  VM from 1 part of the DC to another part of the DC due to
        urgent unplanned requests
    -   looking at upgrading gerrit, nigel posted plan on github:
        <https://github.com/gluster/infra-docs/wiki/Gerrit>
    -   nigel might have more details on getting to manage the new
        builders working
    -   Ansible migration finished by misc
    -   misc will be at Gluster Summit if anyone has infra related
        queries

\

-   **NFS Ganesha**
    -   2.4.0 GA'd last week.  It's in Fedora 24, 25, 26
    -   packages are trickling out for others.  Debian Stretch on d.g.o
        already.  Ubuntu Xenial in Launchpad
    -   NFS Ganesha 2.4.1 expected around mid-October, near NFS
        Bake-a-thon, being held in Westford, MA to fix a few known
        issues
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
-   RC tagging to be done by this week for 3.9 by aravindavk/pranithk

\
**Open Floor**\

-   &lt;add stuff here&gt;

\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
\
**Wednesday,  21st Sep 2016 1200UTC (moderator: kshlm\]**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-09-21/weekly_community_meeting_21-sep-2016.2016-09-21-11.59.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-09-21/weekly_community_meeting_21-sep-2016.2016-09-21-11.59.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-09-21/weekly_community_meeting_21-sep-2016.2016-09-21-11.59.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: samikshan\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
    -   GD2
        -   Multi-node txn merged
        -   Testable build will be released soon
    -   Brick multiplexing
        -   <https://www.gluster.org/pipermail/gluster-devel/2016-September/050928.html>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   Release targetted for end of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.2
-   Next release: 3.8.3
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.3: ndevos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.16>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.16&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.16: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6      will be EOLed with 3.9's release in September (but is
        already  effectively EOL right now, only critical fixes and
        security  vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   First VM running in cage
        -   Test failures are being debugged
        -   Need more help
        -   Will ask for help on gluster-devel@
    -   Jenkins access cleaned up
    -   Keys and passwords rotated
    -   CI infra more secure!
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
        -   2.4 release will happen today
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts.
-   RC tagging to be done by this week for 3.9 by aravindavk.
-   jdarcy will bug amye regarding a public announcement for Gluster
    Summit talks

\
**Open Floor**\

-   Nigel: RHEL5 build issues
    -   Builds on EL5 failing because of events
    -   Community doesn't support EL5 from 3.8
    -   Will accept changes from downstream for more modularized builds.
-   Update on docs - rjoseph

\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
\
\
**Wednesday,  14th Sep 2016 1200UTC (moderator: samikshan\]**\
**Logs**\

-   Minutes:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-09-14/gluster_community_meeting.2016-09-14-12.00.html>
-   Minutes (text):
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-09-14/gluster_community_meeting.2016-09-14-12.00.txt>
-   Log:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-09-14/gluster_community_meeting.2016-09-14-12.00.log.html>

\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: kshlm\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   Release targetted for end of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.2
-   Next release: 3.8.3
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.3: ndevos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.16>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.16&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.16: &lt;need a volunteer&gt;
    (kshlm tentative)

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6      will be EOLed with 3.9's release in September (but is
        already  effectively EOL right now, only critical fixes and
        security  vulnerabilities

\
\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   aravindavk to update the lists with the target dates for the 3.9
    release
-   rastar\_afk/ndevos/jdarcy to improve cleanup to control the
    processes that test starts

\
**Open Floor**\

-   &lt;add your stuff here&gt;

\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
\
\
**Wednesday,  7th Sep 2016 1200UTC (moderator: kshlm\]**\
**Logs**\

-   Minutes:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-09-07/gluster-meeting.2016-09-07-17.30.html>
-   Minutes(text):
    <https://meetbot-raw.fedoraproject.org/gluster-meeting/2016-09-07/gluster-meeting.2016-09-07-17.30.txt>
-   Log:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-09-07/gluster-meeting.2016-09-07-17.30.log.html>

\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator:  samikshan\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   release-3.9 branched
    -   pranithk sent out request for help in creating a release
        checklist
    -   aravindavk will send out an update to the mailing list detailing
        target dates for release

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.2
-   Next release: 3.8.3
-   Target next release: 10th of each month, i.e. 10 September 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.3>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.3&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.3: 
    -   On track for being tagged and released late this week
    -   ndevos will update list about the release plans.
    -   Looks like it will be an airport release

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.16>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.16&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.16: kshlm
    -   3.7.15 was tagged and released on 1st September

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6      will be EOLed with 3.9's release in September (but is
        already  effectively EOL right now, only critical fixes and
        security  vulnerabilities

\
\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   improve cleanup to control the processes that test starts

\
**Open Floor**\

-   More review needed for
    <https://github.com/gluster/glusterdocs/pull/139>
-   please review nine remaining 'unused variable' patches, otherwise
    I'm bringing my laser eyes to BLR next week to glare at you.
    -   reviewers, you know who you are! (And so do I)
-   longevity cluster (36 days running)
    <https://download.gluster.org/pub/gluster/glusterfs/dynamic-analysis/longevity/>
    -   glusterd                         RSZ 22132 -&gt; 22132, VSZ 
        673160 -&gt;  673160 (small change in VSZ from last week)
    -    glusterfs (fuse client)  RSZ 59628 -&gt; 61460, VSZ  800044
        -&gt;  947508 (small change in RSZ, no change in VSZ  from
        last week)
    -   glusterfs (shd)              RSZ 58928 -&gt; 59388, VSZ  747476
        -&gt;  813012 (tiny change in RSZ, no change in VSZ from last
        week
    -    glusterfsd                      RSZ 47452 -&gt; 47832, VSZ 
        1319908 -&gt; 1584108 (small change in RSZ, no change in VSZ
        from last week)
-   (no, I haven't added state dumps yet. still running 3.8.1)

\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
\
**Wednesday, 31 Aug 2016 1200UTC (moderator: rastar, jiffin)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-31/weekly_community_meeting_31aug2015.2016-08-31-12.01.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-31/weekly_community_meeting_31aug2015.2016-08-31-12.01.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-31/weekly_community_meeting_31aug2015.2016-08-31-12.01.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator:  kshlm\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   The feature deadline is end of August / beginning of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 August 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 
    -   On track for being tagged later today

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.15>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.15&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.15: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6     will be EOLed with 3.9's release in September (but is
        already effectively EOL right now, only critical fixes and
        security vulnerabilities

\
\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   pranithk/aravindavk/dblack to send out a reminder about the feature
    deadline for 3.9

\
**Open Floor**\
(kkeithley) format string errors, adding smoke test, non-voting now,
voting after the errors get cleaned up\

-   or you can compile on 32-bit box

longevity cluster (29 days running)
<https://download.gluster.org/pub/gluster/glusterfs/dynamic-analysis/longevity/>\

-   glusterd                         RSZ 22132 -&gt; 22132, VSZ  607624
    -&gt;  673160 (no change from last week)
-   glusterfs (fuse client)  RSZ 59628 -&gt; 61396, VSZ  800044 -&gt; 
    947508 (no change from last week)
-   glusterfs (shd)              RSZ 58928 -&gt; 59384, VSZ  747476
    -&gt;  813012 (no change from last week)
-   glusterfsd                      RSZ 47452 -&gt; 47824, VSZ  1319908
    -&gt; 1584108 (up from 1517544)

(no, I haven't added state dumps yet. still running 3.8.1)\
Reminder: as discussed last week and agreed (IIRC) 3.7.x (starting with
3.7.15) RPMs for RHEL/CentOS are no longer on d.g.o. Instead get them
from CentOS Storage SIG. (There is a note about that in 3.7.15 folder on
d.g.o.)\
&lt;add your topics here&gt;\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
\
**Wednesday, 24 Aug 2016 1200UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-24/weekly_community_meeting_24aug2015.2016-08-24-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-24/weekly_community_meeting_24aug2015.2016-08-24-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-24/weekly_community_meeting_24aug2015.2016-08-24-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: rastar\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   The feature deadline is end of August / beginning of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 August 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 
    -   On track for being tagged later today

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.15>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.15&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.15: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6     will be EOLed with 3.9's release in September (but is
        already     effectively EOL right now, only critical fixes and
        security     vulnerabilities

\
\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm will send out a reminder for 3.7.15 time lines
-   kshlm to send reminder to go through the 3.6 buglist one last time
    (everyone should attend).
-   kkeithley will send more information to gluster ML's about changing
    the bugzilla versioning  to umbrella versioning
    -   <http://www.gluster.org/pipermail/gluster-devel/2016-August/050487.html>
-   pranithk/aravindavk/dblack to send out a reminder about the feature
    deadline for 3.9

\
**Open Floor**\
\* restructuring bugzilla components/subcomponents\
\* longevity cluster (22 days running)
<https://download.gluster.org/pub/gluster/glusterfs/dynamic-analysis/longevity/>\

-   glusterd                         RSZ 22132 -&gt; 22132, VSZ  607624
    -&gt;  673160
-   glusterfs (fuse client)  RSZ 59628 -&gt; 61576, VSZ  800044 -&gt; 
    947508
-   glusterfs (shd)              RSZ 58928 -&gt; 59368, VSZ  747476
    -&gt;  813012
-   glusterfsd                      RSZ 47452 -&gt; 47708, VSZ 1319908
    -&gt; 1517544

\$64M\[1\]  question: how much is memory leaking, how much is legit
(e.g. caching)?\
\[1\] <https://en.wikipedia.org/wiki/The_$64,000_Question>\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <http://www.gluster.org/events> (replaces
    <https://public.pad.fsfe.org/p/gluster-events)> 
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
\
\
\
**Gluster community meetings**\
\
Location: \#gluster-meeting on irc.freenode.net\
Time: \
For meetings 30th March (2016) and later:\

-   17:30  IST (Bangalore, etc.)
-   14:00 CEST (Amsterdam, etc.) 
-   13:00 BST (UK)
-   12:00  **UTC**
-   8:00 AM US/Canada EDT
-   5:00 AM US/Canada PDT
-   or in your local shell/terminal: **date -d "12:00 UTC"**

\
**Instructions:**\

-   start with \#startmeeting Gluster community weekly meeting
-   use \#topic, \#action, \#info and \#agreed commands to make notes in
    the minutes
-   end the meeting with \#endmeeting
-   when done, paste the links to the logs in this etherpad
-   prepare the meeting agenda for next week, move the current page

     
\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\^\
\
**Wednesday, 17 Aug 2016 1200UTC (moderator: rafi)**\
**Logs**\
\
Minutes :
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-17/weekly_community_meeting_17-aug-2016.2016-08-17-12.00.html>\
Minutes (Text)
:<https://meetbot-raw.fedoraproject.org/gluster-meeting/2016-08-17/weekly_community_meeting_17-aug-2016.2016-08-17-12.00.txt>\
log :
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-17/weekly_community_meeting_17-aug-2016.2016-08-17-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: &lt;kshlm&gt;\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   The feature deadline is end of August / beginning of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 August 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 
    -   On track for being tagged later today

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.15>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.15&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.15: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6    will be EOLed with 3.9's release in September (but is
        already    effectively EOL right now, only critical fixes and
        security    vulnerabilities

\
\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm to setup a time to go through the 3.6 buglist one last time
    (everyone should attend).
-   pranithk/aravindavk/dblack to send out a reminder about the feature
    deadline for 3.9

\
**Open Floor**\
\* umbrella versioning for glusterfs in bugzilla (i.e. 3.9, not 3.9.0,
3.9.1, etc.  starting with 3.9 release)\
&lt;add your topics here&gt;\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
      \
**Wednesday, 10 Aug 2016 1200UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-10/weekly_community_meeting_10aug2016.2016-08-10-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-10/weekly_community_meeting_10aug2016.2016-08-10-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-10/weekly_community_meeting_10aug2016.2016-08-10-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: rafi\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping
    -   The feature deadline is end of August / beginning of September

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 August 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 
    -   On track for being tagged later today

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.15>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.15&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.15: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6    will be EOLed with 3.9's release in September (but is
        already    effectively EOL right now, only critical fixes and
        security    vulnerabilities

\
\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm to setup a time to go through the 3.6 buglist one last time
    (everyone should attend).

\
**Open Floor**\

-   Glusto - libraries have been ported by the QE Automation Team and
    just need your +1s on Glusto to begin configuring upstream and
    make available.
-   Need some more reviews for
    <https://github.com/gluster/glusterdocs/pull/139>
    -   Also need replies to nigelb's suggestion
-   \

\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
\
\
\
**Wednesday, 03 Aug 2016 1200UTC (moderator: ankitraj)**\
**Logs**\
\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-03/weekly_community_meeting_03-aug-2016.2016-08-03-12.01.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-03/weekly_community_meeting_03-aug-2016.2016-08-03-12.01.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-08-03/weekly_community_meeting_03-aug-2016.2016-08-03-12.01.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator:kshlm\
\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 July 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.14>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.13&hide_resolved=1>
-   Next release target: 30th of each month
-   Maintainer: Vijay Bellur
-   Release manager for 3.7.14: kshlm?

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6   will be EOLed with 3.9's release in September (but is
        already   effectively EOL right now, only critical fixes and
        security   vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm, csim to chat with nigelb about setting up faux/pseudo user 
    email for gerrit, bugzilla, github
    -   Done, talked to nigelb and opened a infra bug.
-   kshlm to setup GD2 CI on centos-ci
    -   Done, CI is initialized, but is not yet reporting back to github
-   kshlm to send PR for release process document update
    -   Done, <https://github.com/gluster/glusterdocs/pull/139>

\
**Open Floor**\
Question: Use CentOS Storage SIG for 3.7 EL/EPEL instead of d.g.o?\
longevity cluster update!\
Glusto demo videos are available.\
Notice: plan to create/use a new pkg signing key starting with 3.9
release, and a new key for every release (3.10, 3.11, 4.0, etc.) there
after.  Affects only Fedora and Debian packages on d.g.o\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, 27 July 2016 1200UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-27/weekly_community_meeting_27jul2016.2016-07-27-12.02.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-27/weekly_community_meeting_27jul2016.2016-07-27-12.02.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-27/weekly_community_meeting_27jul2016.2016-07-27-12.02.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: ankitraj\
\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 July 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.14>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.13&hide_resolved=1>
-   Next release target: 30th of each month
-   Maintainer: Vijay Bellur
-   Release manager for 3.7.14: kshlm?

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6   will be EOLed with 3.9's release in September (but is
        already   effectively EOL right now, only critical fixes and
        security   vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm and ndevos to respond to 
    <http://www.gluster.org/pipermail/maintainers/2016-July/001063.html>
    -   Done
    -   ndevos has responded
        <https://www.gluster.org/pipermail/maintainers/2016-July/001113.html>
-   kshlm, csim to chat with nigelb about setting up faux/pseudo user 
    email for gerrit, bugzilla, github
-   kshlm will start a mailing list discussion on EOLing 3.6
    -   Done
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-July/050256.html>
-   kshlm to setup GD2 CI on centos-ci

\
**Open Floor**\
\
\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 20 July 2016 1200UTC (moderator: kkeithley )**\
**Logs**\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: kshlm\
\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.1
-   Next release: 3.8.2
-   Target next release: 10th of each month, i.e. 10 July 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.2>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.2: 

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.14>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.14&hide_resolved=1>
-   Next release target: 30th of each month
-   Maintainer: Vijay Bellur
-   Release manager for 3.7.14: Kaushal

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6  will be EOLed with 3.9's release in September (but is
        already  effectively EOL right now, only critical fixes and
        security  vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-    kshlm and ndevos to respond to
    <http://www.gluster.org/pipermail/maintainers/2016-July/001063.html>
-   kshlm, csim to chat with nigelb about setting up faux/pseudo user 
    email for gerrit, bugzilla, github
-   rastar to look at 3.6 builds failures on BSD
-   kshlm will start a mailing list discussion on EOLing 3.6
-   kshlm to setup GD2 CI on centos-ci

\
**Open Floor**\

-   Glusto/Distaf distributed testing framework- request for comments
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-July/050137.html>
    -   Jonathan/loadtheacc has asked for opinions from the community
-   \

**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 13 July 2016 1200UTC (moderator: kkeithley)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-13/community_meeting.2016-07-13-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-13/community_meeting.2016-07-13-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-13/community_meeting.2016-07-13-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting moderator: \
\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.0
-   Next release: 3.8.1
-   Target next release: 10th of each month, i.e. 10 July 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.1>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.1: 

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.13>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.13&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.12: hagarth, kshlm helping
    -   3.7.12 released
        <https://www.gluster.org/pipermail/gluster-devel/2016-June/049918.html>
-   Release manager for 3.7.13: hagarth, kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6 will be EOLed with 3.9's release in September (but is
        already effectively EOL right now, only critical fixes and
        security vulnerabilities

\
**Related projects**\

-   **Infrastructure**
    -   Updates related to Gerrit, Jenkins, and etc.
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,
    bugzilla, github
-   rastar to look at 3.6 builds failures on BSD
-   kshlm will start a mailing list discussion on EOLing 3.6
-   aravindavk will ping amye to link release-notes to 3.8 release
    announcement on blog
-   kkeithley Saravanakmr with nigelb will set up Coverity, clang, etc
    on public  facing machine and run it regularly
-   kshlm to setup GD2 CI on centos-ci

\
**Open Floor**\
&lt;add your topic here&gt;\

-   \

**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 06 July 2016 1200UTC (moderator: kshlm)**\
**Logs**\
(Meeting didn't follow because of low initial attendence)\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-06/weekly_community_meeting_06jul2016.2016-07-06-12.09.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-06/weekly_community_meeting_06jul2016.2016-07-06-12.09.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-07-06/weekly_community_meeting_06jul2016.2016-07-06-12.09.log.html>\
\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting host: \
    kkeithley\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Roadmap: <https://www.gluster.org/community/roadmap/3.9/>
-   Targeted for Sept 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.0>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1>
-   Maintainers: pranithk, aravindavk, and dblack helping

\
\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Current release: 3.8.0
-   Next release: 3.8.1
-   Target next release: 10th of each month, i.e. 10 July 2016
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.1>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.1&hide_resolved=1>
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.1: 

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.13>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.13&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.12: hagarth, kshlm helping
    -   3.7.12 released
        <https://www.gluster.org/pipermail/gluster-devel/2016-June/049918.html>
-   Release manager for 3.7.13: hagarth, kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6 will be EOLed with 3.9's release in September (but is
        already effectively EOL right now, only critical fixes and
        security vulnerabilities)

\
**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,
    bugzilla, github
-   rastar to look at 3.6 builds failures on BSD
-   kshlm will start a mailing list discussion on EOLing 3.6
-   aravindavk will ping amye to link release-notes to 3.8 release
    annoucement on blog
-   kkeithley Saravanakmr with nigelb will set up Coverity, clang, etc
    on public  facing machine and run it regularly
-   kshlm to setup GD2 CI on centos-ci

\
**Open Floor**\
&lt;add your topic here&gt;\

-   \

**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, 29 June 2016 1200UTC (moderator: kshlm)**\
\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-29/weekly_community_meeting_-_29jun2016.2016-06-29-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-29/weekly_community_meeting_-_29jun2016.2016-06-29-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-29/weekly_community_meeting_-_29jun2016.2016-06-29-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting host: kkeithley\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Targeted for Sept 2016
-   Maintainer: pranithk, aravindavk, and dblack helping
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-June/049923.html>

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   3.8.0 released
-   Target next release: 10th of each month, i.e. 10 July 2016
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
-   Release manager for 3.8.1: 

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.13>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.13&hide_resolved=1>
-   Next release target: 30th of each month
-   Release manager for 3.7.12: hagarth, kshlm helping
    -   3.7.12 released
        <https://www.gluster.org/pipermail/gluster-devel/2016-June/049918.html>
-   Release manager for 3.7.13: hagarth, kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: 20th of each month
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6 will be EOLed with 3.9's release in September (but is
        already effectively EOL right now, only critical fixes and
        security vulnerabilities)

\
**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,
    bugzilla, github
-   rastar to look at 3.6 builds failures on BSD
-   kshlm will start a mailing list discussion on EOLing 3.6
    -   Not done
-   jiffin will send 3.8.0 email announcement
    -   Done
-   aravindavk will ping amye to link release-notes to 3.8 release
    annoucement on blog
    -   Not sure
-   kkeithley Saravanakmr with nigelb will set up Coverity, clang, etc
    on public  facing machine and run it regularly

\
**Open Floor**\
&lt;add your topic here&gt;\

-   \

**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
\
**Wednesday, 22 June 2016 1200UTC (moderator: kshlm)**\
\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-22/weekly_community_meeting_-_22-jun-2016.2016-06-22-12.01.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-22/weekly_community_meeting_-_22-jun-2016.2016-06-22-12.01.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-22/weekly_community_meeting_-_22-jun-2016.2016-06-22-12.01.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting host: kshlm\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Targeted for Sept 2016
-   Maintainer: ?

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   3.8.0 tagged
-   3.8.1 targetted for early July 2016
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: hagarth

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6 will be EOLed with 3.9's release in September (but is
        already virtually EOLed right now)

\
**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,
    bugzilla, github
-   aravinda/amye to check on some blog posts being distorted on
    blog.gluster.org, josferna's post in particular
-   kshlm to check with reported of 3.6 leaks on backport need
-   rastar to look at 3.6 builds failures on BSD
-   ndevos will call for 3.9 release-maintainers on the maintainers list
    -   Done
    -   <https://www.gluster.org/pipermail/maintainers/2016-June/000950.html>
-   kshlm to start seperate thread for maintainer feedback on 3.7.12rc
    -   Done
    -   <https://www.gluster.org/pipermail/maintainers/2016-June/000924.html>
-   Start a mailing list discussion on EOLing 3.6
-   kkeithley Saravanakmr with nigelb will set up Coverity, clang, etc
    on public  facing machine and run it regularly

\
**Open Floor**\
&lt;add your topic here&gt;\

-   \

**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 15 June 2016 1200UTC (moderator: kshlm)**\
\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-15/weekly_community_meeting_15-jun-2016.2016-06-15-11.59.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-15/weekly_community_meeting_15-jun-2016.2016-06-15-11.59.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-15/weekly_community_meeting_15-jun-2016.2016-06-15-11.59.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting host: kshlm\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**GlusterFS 3.9**\

-   Targeted for Sept 2016
-   Maintainer: ?
    -   Need to find a maintainer soon.
    -   Expected release date is just 3 months away
    -   Call for maintainer will be sent to the mailing list by ndevos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targeted for May/Jun 2016
-   Tagged RC2
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos
    -   3.8 has been tagged
    -   Packages are being built
    -   Announcement (mailing list, blog) later today by amye

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: hagarth

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help
    -   3.6 will be EOLed with 3.9's release in September (but is
        already virtually EOLed right now)
    -   Will need a proper EOL plan
        -   Possibly lots of users still on 3.6

\
\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos
-   EOL effective immediately. Announcement?
    -   Mentioned in the 3.8 release annoucement, plus a possible
        seperate announcement later
    -   EOL notice to be added in the branch

\
**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Last weeks AIs**\

-   kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,
    bugzilla, github
    -   Not done
-   aravinda/amye to check on some blog posts being distorted on
    blog.gluster.org, josferna's post in particular
    -   No idea/ Carried forward
-   kshlm to check with reported of 3.6 leaks on backport need
    -   Not done
-   rastar to look at 3.6 builds failures on BSD
    -   Partially done, wil be completed by next week

\
\
**Open Floor**\

-   Bug self triage. When you open a bug for yourself, assign it
    (to yourself) and add the keyword "Triaged"
    -   If it's not for yourself, but you know who it does belong to,
        assign it to them and add the keyword "Triaged"
        -   If you submit a patch for a bug, set the bug state to POST.
            -   If your patch gets commited/merged, and the commiter
                forgets, set the bug state to MODIFIED

\
    \* kkeithley Saravanakmr will set up Coverity, clang, etc on public 
facing machine and run it regularly\

-    (This item was moved from bug triage meeting)
-   \

**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 08 June 2016 1200UTC (moderator: kshlm)**\
\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-08/weekly_community_meeting_8jun2016.2016-06-08-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-08/weekly_community_meeting_8jun2016.2016-06-08-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-08/weekly_community_meeting_8jun2016.2016-06-08-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\
Next weeks meeting host: kshlm\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
    -   DHT2 server side skelton code has been posted

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Tagged RC2
    -   Release by early next week
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
-   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
\
\
**Last weeks AIs**\

-   kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,
    bugzilla, github
-   aravinda/amye to check on some blog posts being distorted on
    blog.gluster.org, josferna's post in particular
-   kshlm to check with reported of 3.6 leaks on backport need
-   rastar to look at 3.6 builds failures on BSD
-   kshlm/atinm to ack 3.7.12 before the end of the week

\
**Open Floor**\

-   Shyam proposed having a virtual design summit every 

\
**Recurring topics (topics that need to be handled every meeting)**\
**Announcements / Reminders**\

-   If you're attending any event/conference please add the event and
    yourselves to Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Use the following etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 01 June 2016 1200UTC (moderator: rafi)**\
\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-01/weekly_community_meeting_01june2016.2016-06-01-12.00.html>\
Minutes (text) :
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-01/weekly_community_meeting_01june2016.2016-06-01-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-06-01/weekly_community_meeting_01june2016.2016-06-01-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host: hchirammal

\
Come back to AIs at last, try new order of agenda\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Tagged RC2
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\

-   **Related projects**
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>
    -   \

\
**This weeks AIs**\
\* kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,\
  bugzilla, github\
\* aravinda/amye to check on some blog posts being distorted on\
  blog.gluster.org, josferna's post in particular\
\* kshlm to check with reported of 3.6 leaks on backport need\
\* rastar to look at 3.6 builds failures on BSD\
\
\
**Open Floor**\
\* Shyam proposed having a virtual design summit every \
\
\
**Wednesday, 25 May 2016 1200UTC (moderator: rastar)**\
**Logs**\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host: rastar

\
Come back to AIs at last, try new order of agenda\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Tagged RC2
-   You can help by reviewing
    <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.8>
-   Maintainer: Niels de Vos

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\

-   **Related projects**
-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>
    -   \

\
**Last weeks AIs**\
\* kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,\
  bugzilla, github\
\* aravinda/amye to check on some blog posts being distorted on\
  blog.gluster.org, josferna's post in particular\
\* hagarth to announce release strategy after getting inputs from amye\
\* kshlm to check with reported of 3.6 leaks on backport need\
\* rastar to look at 3.6 builds failures on BSD\
\
\
**Open Floor**\
\* Shyam proposed having a virtual design summit every \
\
\
\
**Wednesday, 18 May 2016 1200UTC (moderator: rastar)**\
**Logs**\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host: Rastar

\
Come back to AIs at last, try new order of agenda\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Planned RC1 for later this week
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>
    -   \

\
**Last weeks AIs**\
\* kshlm/csim/nigelb to set up faux/pseudo user email for gerrit,\
  bugzilla, github\
\* aravinda/amye to check on some blog posts being distorted on\
  blog.gluster.org, josferna's post in particular\
\* hagarth to announce release strategy after getting inputs from amye\
\* kshlm to check with reported of 3.6 leaks on backport need\
\* Saravanakmr to add documentation on how to add blogs\
\
**Open Floor**\
&lt;add your topics here&gt;\
\
\
**Wednesday, 11 May 2016 1200UTC (moderator: rastar)**\
**Logs**\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?
    -   \

\
**Last weeks AIs**\

-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
-   amye to check on some blog posts being distorted on
    blog.gluster.org, josferna's post in particular
-   pranithk1     sends out a summary of release requirements, with some
    ideas
-   kshlm to check with reported of 3.6 leaks on backport need

**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat + rtalur to help

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Planned RC1 for later this week
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   \

**Related projects**\

-   **NFS Ganesha**
    -   Updates related to NFS Ganesha and GlusterFS
-   **Samba**
    -   Updates related to Samba and GlusterFS

\
**Open Floor**\
&lt;add your topics here&gt;\
\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
**Wednesday, 11 May 2016 1200UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-05-11/weekly_community_meeting_11may2016.2016-05-11-12.07.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-05-11/weekly_community_meeting_11may2016.2016-05-11-12.07.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-05-11/weekly_community_meeting_11may2016.2016-05-11-12.07.log.html>\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?
    -   rastar

\
**Last weeks AIs**\

-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Not done
-   jdarcy to provide a general Gluster-4.0 status update
    -   Done
    -   <http://www.gluster.org/pipermail/gluster-devel/2016-May/049367.html>
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-May/049375.html>
-   hagarth to take forward discussion on release and support strategies
    (onto mailing lists or another IRC meeting)
    -   Mail thread started by aravindavk
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-May/049402.html>
-   amye to check on some blog posts being distorted on
    blog.gluster.org, josferna's post in particular
    -   Not done
-   pranithk1     sends out a summary of release requirements, with some
    ideas
    -   Not done
-   hagarth will start a discussion on his release-management strategy
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-May/049455.html>
-   kshlm to check with reported of 3.6 leaks on backport need
    -   Not done

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Planned RC1 for later this week
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   Proposal: Add Samba and Ganesha as topics to the general meeting
    agenda - jdarcy
    -   Agreed
    -   +1 from kkeithley, kshlm, ndevos

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 4 May 2016 1200UTC (moderator: rastar)**\
**Logs**\
15:09 &lt; zodbot&gt; Meeting ended Wed May  4 13:09:20 2016 UTC.
Information about MeetBot at <http://wiki.debian.org/MeetBot> .\
15:09 &lt; zodbot&gt; Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-05-04/weekly_community_meeting_4th_may_2016.2016-05-04-12.01.html>\
15:09 &lt; zodbot&gt; Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-05-04/weekly_community_meeting_4th_may_2016.2016-05-04-12.01.txt>\
15:09 &lt; zodbot&gt; Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-05-04/weekly_community_meeting_4th_may_2016.2016-05-04-12.01.log.html>\
\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?
    -   rastar

\
**Last weeks AIs**\

-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
-   jdarcy to provide a general Gluster-4.0 status update
-   jdarcy will get more technical and community leads to participate in
    the weekly meeting
-   hagarth to take forward discussion on release and support strategies
    (onto mailing lists or another IRC meeting)
-   amye to check on some blog posts being distorted on
    blog.gluster.org, josferna's post in particular.
-   hagarth will start a discussion on his release-management strategy
-   kshlm to check with reported of 3.6 leaks on backport need

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Feature Freeze: April 30 2016
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   looking out for maintainers for changelog xlator - will mail devel
    list too (overclk)
-   Show and Tell session for Gluster 4.0 (atinm)

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
 **Wednesday, 27 April 2016 1200UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-04-27/weekly_community_meeting_27apr2016.2016-04-27-12.02.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-04-27/weekly_community_meeting_27apr2016.2016-04-27-12.02.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-04-27/weekly_community_meeting_27apr2016.2016-04-27-12.02.log.html>\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?
    -   rastar

\
**Last weeks AIs**\

-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Not done
-   jdarcy to provide a general Gluster-4.0 status update
    -   Not done
-   hagarth to take forward discussion on release and support strategies
    (onto mailing lists or another IRC meeting)
    -   Waiting on more responses to pranithk's mail on release
        strategies
-   jdarcy will get more technical and community leads to participate in
    the weekly meeting
    -   Will nag for one more week
-   amye to check on some blog posts being distorted on blog.gluster.org

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.12>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.12&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.12: 
    -   Need to pick a release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Feature Freeze: April 30 2016
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\
??? &lt;your topic here&gt;\
\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 20 April 2016 1200UTC (moderator: rastar)**\
**Logs**\

-   Minutes:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-04-20/gluster_community_meeting_20-apr-2016.2016-04-20-12.01.html>
-   Minutes (text):
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-04-20/gluster_community_meeting_20-apr-2016.2016-04-20-12.01.txt>
-   Log:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-04-20/gluster_community_meeting_20-apr-2016.2016-04-20-12.01.log.html>

\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?
    -   rastar

\
**Last weeks AIs**\

-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   moved to next week
-   jdarcy to provide a genral Gluster-4.0 status update
    -   moved to next week
-   hagarth to take forward discussion on release and support strategies
    (onto mailing lists or another IRC meeting)
    -   waiting on responses to pranith's mail on the same
-   jdarcy will get more technical and community leads to participate in
    the weekly meeting
    -   moved to next week
-   \

**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.11>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.10&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.11: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Feature Freeze: April 30 2016
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\
??? &lt;your topic here&gt;\
\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
**Wednesday, 13 April 2016 1200UTC (moderator: kshlm)**\
**Logs:**\

-   Minutes:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-04-13/gluster_community_meeting_13-apr-2016.2016-04-13-12.06.html>
-   Minutes (text):
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-04-13/gluster_community_meeting_13-apr-2016.2016-04-13-12.06.txt>
-   Log:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-04-13/gluster_community_meeting_13-apr-2016.2016-04-13-12.06.log.html>

\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?
    -   rastar

\
**Last weeks AIs**\

-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
-   jdarcy to share his notes from his Bangalore discussions with the
    community
    -   Will share a general update on 4.0 instead
-   jdarcy to follow up on 3.6-maintainer situation
    -   hagarth & rabhat feel 3.6 should move to low maintenance mode,
        with only severe & security fixes which doesn't need active
        maintainer
-   ndevos to send out 3.5.9 announcement
-   ndevos to update events page re: Incontro DevOps

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.11>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.10&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.11: kshlm

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.10: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Feature Freeze: April 30 2016
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 6th April 2016 1200UTC (moderator: kkeithley)**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-04-06/gluster_community_weekly_meeting.2016-04-06-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-04-06/gluster_community_weekly_meeting.2016-04-06-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-04-06/gluster_community_weekly_meeting.2016-04-06-12.00.log.html>\
\
**Host for next week (DON'T FORGET)**\

-   Next weeks meeting host?\\

\
**Last weeks AIs**\

-   kkeithley to send a mail about using sanity checker tools in the
    codebase
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
-   msvbhat to announce DiSTAF HOWTO on mailing lists\\
-   msvbhat to add links to DiSTAF on the dev workflow page.\\
-   jdarcy to share his notes from his Bangalore discussions with the
    community
-   jdarcy to follow up on 3.6-maintainer situation
-   ndevos to send out 3.5.9 announcement
-   ndevos to update events page re: Incontro DevOps

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.10>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.10&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.10: hagarth
    -   hagarth requested for a little more help
    -   still sorting out some RPC patches

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.9: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016
-   Maintainer: Niels de Vos

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
**Wednesday, 30th March 2016 1200UTC (moderator: jdarcy)**\

-   Minutes:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-03-30/gluster_community_weekly_meeting.2016-03-30-12.02.html>
-   Minutes (text):
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-03-30/gluster_community_weekly_meeting.2016-03-30-12.02.txt>
-   Log:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-03-30/gluster_community_weekly_meeting.2016-03-30-12.02.log.html>

\
**Host for next week (DONT FORGET)**\

-   Next weeks meeting host?
    -   kshlm

\
**Last weeks AIs**\

-   kkeithley to send a mail about using sanity checker tools in the
    codebase
    -   Next week
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Next week
-   msvbhat to announce DiSTAF HOWTO on mailing lists
    -   Forgot. Will do immediately
-   msvbhat to add links to DiSTAF on the dev workflow page.
    -   Next week
-   jdarcy to share his notes from his Bangalore discussions with the
    community
    -   Next week
-   ndevos to reach out to packagers about 3.5.9 packaging
    -   done
-   kshlm to update hagarth of 3.7.10 date
    -   done
-   kshlm to ask rabhat for an update on 3.6.10
    -   done

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.10>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.10&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.10: ~~hagarth~~ kshlm
    -   hagarth requested for a little more help
    -   still sorting out some RPC patches

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat (need backup here)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.9: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
-   txn framework submitted by kshlm

\
**Open Floor**\

-   Should we continue with rotating times?
-   Maintainer for 3.6, as rabhat has been occupied by other things
-   Why aren't more maintainers attending the meeting?
-   ??? &lt;your topic here&gt;
-   \

\
\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 23rd March 2016 1500UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-23/weekly_community_meeting.2016-03-23-15.01.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-23/weekly_community_meeting.2016-03-23-15.01.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-23/weekly_community_meeting.2016-03-23-15.01.log.html>\
\
**Host for next week (DONT FORGET)**\

-   Next weeks meeting host?

\
**Last weeks AIs**\

-   kkeithley to send a mail about using sanity checker tools in the
    codebase
    -   Not done
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Not done
-   msvbhat will add a HOWTO for DiSTAF for developers to write tests
    -   Done
    -   github.com/gluster/distaf for more details
-   overclk to share notes from DHT2 discussion with jdarcy
    -   Done
    -   <https://www.gluster.org/pipermail/gluster-devel/2016-March/048874.html>
-   jdarcy to share his notes from his Bangalore discussions with the
    community
    -   Will be done this week
-   kshlm to ping jdarcy to share his notes
    -   Done during the meeting
-   ndevos to reach out to packagers about 3.5.9 packaging
    -   Not done

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.9>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.9&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.9: hagarth

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.9: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;
-   ANNOUNCEMENT: Next weeks meeting 30/Mar/2016 will be held
    at 1200UTC.

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 16th March 2016 1200UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-16/gluster_community_meeting.2016-03-16-12.06.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-16/gluster_community_meeting.2016-03-16-12.06.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-16/gluster_community_meeting.2016-03-16-12.06.log.html>\
\
**Host for next week (DONT FORGET)**\

-   Next weeks meeting host?

\
\
**Last weeks AIs**\

-   kkeithley to send a mail about using sanity checker tools in the
    codebase
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
-   msvbhat will add a HOWTO for DiSTAF for developers to write tests
-   overclk to share notes from DHT2 discussion with jdarcy
-   jdarcy to share his notes from his Bangalore discussions with the
    community
-   kshlm to ping jdarcy to share his notes
-   kshlm/atinm to share notes on the GD2 discussions with jdarcy
    -   <http://thread.gmane.org/gmane.comp.file-systems.gluster.devel/14564>
-   rabhat to open a 3.6.10 tracker and close the .9 tracker, kshlm will
    ping him to do it.

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.9>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.9&hide_resolved=1> 
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.9: hagarth

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.10> 
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.10&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.10: rabhat

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.9: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   Targetted for May/Jun 2016

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;
-   ANNOUNCEMENT: Next weeks meeting 23/Mar/2016 will be held
    at 1500UTC.

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, 9th March 2016 1500UTC (moderator: kshlm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-09/weekly_gluster_community_meeting_09-mar-2016.2016-03-09-15.01.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-09/weekly_gluster_community_meeting_09-mar-2016.2016-03-09-15.01.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-03-09/weekly_gluster_community_meeting_09-mar-2016.2016-03-09-15.01.log.html>\
\
**Host for next week**\

-   Next weeks meeting host?

\
**Last weeks AIs**\

-   kkeithley to send a mail about using sanity checker tools in the
    codebase
    -   Not done. Carried forward.
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   New discussion started.
    -   Will continue to work on this
-   kshlm to ping amye to update website to point to correct release
    -   Done
    -   Need to check with amye as to what happened
-   ndevos will send out 3.5.8 announcement after the meeting
    -   Done
-   kshlm to ask hagarth to provide an update on 3.7.9
    -   Done
-   msvbhat will add a HOWTO for DiSTAF for developers to write tests
    -   Carried forward to next week
    -   Will be done with highest priority
-   msvbhat to mail gluster-devel soliciting opinions on location of
    DiSTAF tests.
    -   Done
-   overclk to share notes from DHT2 discussion with jdarcy
    -   Carried forward
-   jdarcy to share his notes from his Bangalore discussions with the
    community
    -   Carried forward
-   kshlm/atinm to share notes on the GD2 discussions with jdarcy
    -   kshlm will share notes after meeting
-   kshlm to start discussion on improving maintainer documentation
    <https://gluster.readthedocs.org/en/latest/Contributors-Guide/Guidelines-For-Maintainers/>
    -   Done, got few suggestions.
    -   Need to send PRs to update the doc
    -   overclk will send 1st PR

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.9>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.9&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.9: hagarth
    -   hagarth targetted for 8th March
    -   Could not be tagged as 2-3 crucial patches aren't merged yet
    -   New target is end of week (11th/12th March)

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.9&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.9: rabhat
    -   3.6.9 Release announcement done
    -   Bugzilla cleanup still to be done
    -   New tracker needs to be opened

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.9>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.9: Niels de Vos
    -   3.5.8 announced on 3rd March

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;
-   ANNOUNCEMENT: Next weeks meeting 16/Mar/2016 will be held
    at 1200UTC.

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, 2nd March 2016 (moderator: kshlm)**\
**Logs**\

-   Minutes:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-03-02/gluster_community_weekly_meeting_02-mar-2016.2016-03-02-12.00.html>
-   Minutes (text):
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-03-02/gluster_community_weekly_meeting_02-mar-2016.2016-03-02-12.00.txt>
-   Log:
    <https://meetbot.fedoraproject.org/gluster-meeting/2016-03-02/gluster_community_weekly_meeting_02-mar-2016.2016-03-02-12.00.log.html>

\
**Last weeks AIs**\

-   aravindavk to add Gluster Eventing & REST API support in 3.8 roadmap
    -   Done
    -   <http://www.gluster.org/community/roadmap/3.8/> &lt;- in here
-   kkeithley to send a mail about using sanity checker tools in the
    codebase
    -   Not done
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Not done
-   kshlm to update amye to update the website with latest release notes
    -   Done (private mail, sorry)
-   kshlm to follow up with rabhat about 3.6.9 updates
    -   Done
    -   3.6.9 tagged
-   raghug/kshlm to follow up on maintainers list for a replacement of
    3.7.9 release manager
    -   Done
    -   hagarth is new manager for 3.7.9 and 3.7.10
    -   <http://thread.gmane.org/gmane.comp.file-systems.gluster.maintainers/406>
    -   <http://thread.gmane.org/gmane.comp.file-systems.gluster.maintainers/412>
-   lpabon to review Eventing design
    -   Done
    -   <https://review.gluster.org/13115>
-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
    -   Done
    -   <http://thread.gmane.org/gmane.comp.file-systems.gluster.maintainers/437>
-   ndevos to announce 3.5.8 availability later this week
    -   Was waiting for DEBs. RPMs already built.
    -   \

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7> needs
    to be closed and one for 3.7.8 should be opened. &lt;- 3.7.9 now
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.7&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.9: hagarth
    -   Not tagged in time
    -   hagarth out sick

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.9&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.9: rabhat
    -   Release tagged
    -   Announcement pending packages

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos
    -   Announcement to be done
    -   No urgently required changes for 3.5.9 yet.

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;
-   overclk: MAINTAINER addition -
    <http://review.gluster.org/#/c/11171/>
    -   How frequently should we update MAINTAINERS?
-   ANNOUNCEMENT: Next weeks meeting (and the one on 25th) will be held
    at 1500UTC.

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Next weeks meeting host?
    -   kshlm
-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 24th February 2016 (moderator: atinm)**\
**Logs**\
Minutes:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-02-24/gluster_community_weekly_meeting.2016-02-24-12.00.html>\
Minutes (text):
<https://meetbot.fedoraproject.org/gluster-meeting/2016-02-24/gluster_community_weekly_meeting.2016-02-24-12.00.txt>\
Log:
<https://meetbot.fedoraproject.org/gluster-meeting/2016-02-24/gluster_community_weekly_meeting.2016-02-24-12.00.log.html>\
\
**Last weeks AIs**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Not done
-   kkeithley to send a mail about using sanity checker tools in the
    codebase in two weeks.
-   kshlm to update missing release-notes for 3.7
    -   <https://review.gluster.org/13509>
-   atinm hagarth kshlm to create a list of rotating volunteers for
    hosting community meetings.
    -   Not done yet
-   kshlm to open 3.7.9 tracker (and close 3.7.8 if still open)
    -   3.7.9 tracker opened
    -   3.7.8 didn't have a tracker bug. So nothing closed.
-   kshlm to ping rabhat for an update on 3.6.9
    -   Done

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7> needs
    to be closed and one for 3.7.8 should be opened. &lt;- 3.7.9 now
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.7&hide_resolved=1>
    &lt;- needs to be changed
-   Next release target: approx. 30th of each month
-   Release manager for 3.7.9: raghug

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.9&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.9: rabhat?

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>

\
**Open Floor**\

-   ??? &lt;your topic here&gt;

\
**Recurring topics (topics that need to be handled every meeting)**\

-   Next weeks meeting host? &lt;josferna&gt;
-   Announcements / Reminders
    -   If you're attending any event/conference please add the event
        and yourselves to Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   Put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Use the following etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 17th February 2016 (moderator: kshlm)**\
**Logs**\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-02-17/weekly_gluster_community_meeting_-_1722016.2016-02-17-12.00.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2016-02-17/weekly_gluster_community_meeting_-_1722016.2016-02-17-12.00.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-02-17/weekly_gluster_community_meeting_-_1722016.2016-02-17-12.00.log.html>\
\
**Last weeks AIs**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
    -   Not done.
    -   Next week
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Not done
    -   csim is away on vacation till end of month
-   rastar and msvbhat to consolidate and publish testing matrix on
    gluster.org in a weeks time, amye can help
    -   Done. PR sent. To be merged.
    -   <https://github.com/gluster/glusterweb/pull/38>
-   kkeithley to send a mail about using sanity checker tools in the
    codebase in two weeks.
    -   Kaleb is away
-   kshlm to announce 3.7.8
    -   Done
-   hagarth to send migration/downtime announcement to the
    mailing lists.
    -   Done
-   atinm hagarth kshlm to create a list of rotating volunteers for
    hosting community meetings.
    -   atinm will collaborate with hagarth to get this done

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7> needs
    to be closed and one for 3.7.8 should be opened.
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.7&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.8: pranithk
    -   3.7.7 was broken, so a quick 3.7.8 has been planned.
    -   pranithk will do the 3.7.8 release
        -   3.7.8 tagged
        -   Release announcement to be done, kshlm volunteered
-   raghug volunteered to release 3.7.9
    -   3.7.9 will be released on schedule, end of february.

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.9&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.9: rabhat?
    -   .9 was scheduled for this weekend
    -   kshlm will ping rabhat for an update

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos
-   3.5.8 was on track for 10th Feb, 2016
    -   3.5.8 has been tagged on 16th feb
    -   Announcement is pending debs being built

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
-   seek() support merged into master
    -   ndevos will update on the remaining todos

\
\
**GlusterFS 4.0**\
Tracker:
<https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>\

-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
    -   GD2
        -   Cluster's can be formed. Change under review
        -   kshlm is still writing up the discussion around volgen
    -   DHT2
        -   First change has landed for review on the master
            <https://review.gluster.org/13397>
        -   overclk will post changes for posix2 soon
        -   Other changes will follow the above
    -   NSR
        -   Lotsa changes merged into master - fdl, nsr client, nsr
            server
    -   Eventing
        -   aravindavk has updated the Eventing spec under review in
            gluster-specs

\
**Open Floor**\

-   ??? &lt;your topic here&gt;

\

-   Next weeks meeting host? 
    -   atinm - via unapposed after meeting votes. (2 FOR
        (kshlm, ndevos) 0 AGAINST)

\

-   Announcements
    -   Weekly reminder to announce Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   REMINDER to put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, 10th February 2016 (moderator: kshlm)**\
**Logs:**\

-   Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2016-02-10/weekly_gluster_community_meeting.2016-02-10-12.01.html>
-   Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2016-02-10/weekly_gluster_community_meeting.2016-02-10-12.01.txt>
-   Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2016-02-10/weekly_gluster_community_meeting.2016-02-10-12.01.log.html>

    \
**AIs from last meeting**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
    -   Next week
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   Next week
-   rastar and msvbhat to consolidate and publish testing matrix on
    gluster.org in two weeks time, amye can help
    -   Next week
-   kkeithley to send a mail about using sanity checker tools in the
    codebase in two weeks.
    -   Two weeks later
-   kshlm to add 3.6.8 release-notes 
    -   Change up for review, pending some regression issues
        <https://review.gluster.org/13349>
    -   Also closed any leftover unclosed bugs in the 3.6.x series.
-   pranithk to close 3.7.7 tracker and open a 3.7.8
    -   Not done yet.
    -   kshlm to announce 3.7.8 and open/close the tracker.
-   kshlm to close 3.6.8 tracker
    -   Done
    -   3.6.9 opened
-   kshlm to ping pranith for 3.7.8
    -   Done
-   amye to propose a rotating schedule for community
    -   Done
-   Humble to add a note to
    <https://gluster.readthedocs.org/en/latest/Contributors-Guide/GlusterFS-Release-process/>
    about adding release-notes to glusterdocs as well.
    -   Next week
-   amye to start killing various news on the gluster.org properties
    -   Will be an ongoing process
    -   PRs to gluster.org welcome to fix these issues
-   Humble will try to fix the search results on RTD
    -   Next week

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7> needs
    to be closed and one for 3.7.8 should be opened.
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.7&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.8: pranithk
    -   3.7.7 was broken, so a quick 3.7.8 has been planned.
    -   pranithk will do the 3.7.8 release
        -   3.7.8 tagged
        -   Release announcement to be done, kshlm volunteered

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.9>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.9&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.8: rabhat/kshlm

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos
-   3.5.8 was on track for 10th Feb, 2016

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>
    -   Seek() merged into master. ndevos will update about tasks still
        to be done

\
\
**GlusterFS 4.0**\
Tracker:
<https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>\

-   4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>
    -   \
-   \

\
**Open Floor**\

-   Gerrit/Jenkins migration on Friday 12th Feb, 2016 -
    <http://thread.gmane.org/gmane.comp.file-systems.gluster.infra/901>
-   ??? &lt;your topic here&gt;

\

-   Next weeks meeting host? 
-   Announcements
    -   Weekly reminder to announce Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   REMINDER to put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
**Wednesday, 3rd February 2016 (moderator:kshlm)**\
\
**Logs:**\
Minutes:
<https://meetbot-raw.fedoraproject.org/gluster-meeting/2016-02-03/gluster_community_weekly_meeting.2016-02-03-18.00.html>\
Minutes (text):
<https://meetbot-raw.fedoraproject.org/gluster-meeting/2016-02-03/gluster_community_weekly_meeting.2016-02-03-18.00.txt>\
Log:
<https://meetbot-raw.fedoraproject.org/gluster-meeting/2016-02-03/gluster_community_weekly_meeting.2016-02-03-18.00.log.html>\
\
**AIs from last meeting**\
\* ndevos to send out a reminder to the maintainers about more actively
enforcing backports of bugfixes\

-   - next week

\* kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
github\

-   - next week

\* rastar and msvbhat to consolidate and publish testing matrix on
gluster.org in two weeks time, amye can help\

-   - next week

\* kkeithley to send a mail about using sanity checker tools in the
codebase\

-   - two weeks from now

\* atinm to talk to kshlm on announcing 3.6.8 - Done\
\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: pranithk
-    \* 3.7.7. is held on NetBSD regressions for the patches that need
    to be
-       merged  (atinm, 12:17:11)
-     \* 3.7.7 will be release once all the blocker patches pass NetBSD
-       regression runs and are merged  (atinm, 12:18:32)

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.8: kshlm
-    \* 3.6.8 is been released, however the official announcement hasn't
-       happened yet I believe  (atinm, 12:20:03)
-     \* ACTION: kshlm to announce the availability of 3.6.8  (atinm,
-       12:20:26)
-     \* 3.6.9 is planned on 20th Jan 2016  (atinm, 12:21:30)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos
-   3.5.8 will be released by end of this week  (atinm, 12:24:24)

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\
Tracker:
<https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>\
  \* ACTION: atinm to move all the design docs of GD2 to
glusterfs-specs\
    (atinm, 12:37:01)\
  \* 4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>\
    (atinm, 12:38:34)\
**Open Floor**\

-   Why is the community meeting so silent?
-   Next weeks meeting host - kshlm

\

-   Announcements
    -   Weekly reminder to announce Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   REMINDER to put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
\
**Wednesday, 27th January 2016 (moderator:?)**\
\
**Logs:**\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-27/gluster_community_weekly_meeting.2016-01-27-12.00.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-27/gluster_community_weekly_meeting.2016-01-27-12.00.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-27/gluster_community_weekly_meeting.2016-01-27-12.00.log.html>\
\
**AIs from last meeting**\
\* ndevos to send out a reminder to the maintainers about more actively
enforcing backports of bugfixes (this year)\
\* kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla, 
github (after csim comes back on 4th Jan)\
\* rastar and msvbhat to consolidate and publish testing matrix on
gluster.org. amye can help post Jan 1\
\* kkeithley to send a mail about using sanity checker tools in the
codebase\
\* kshlm to write up a README for glusterfs-specs\
\* kshlm to announce the availability of 3.6.8\
\* atinm to move all the design docs of GD2 to glusterfs-specs\
\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: pranithk
-    \* 3.7.7. is held on NetBSD regressions for the patches that need
    to be
-       merged  (atinm, 12:17:11)
-     \* 3.7.7 will be release once all the blocker patches pass NetBSD
-       regression runs and are merged  (atinm, 12:18:32)

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.8: kshlm
-    \* 3.6.8 is been released, however the official announcement hasn't
-       happened yet I believe  (atinm, 12:20:03)
-     \* ACTION: kshlm to announce the availability of 3.6.8  (atinm,
-       12:20:26)
-     \* 3.6.9 is planned on 20th Jan 2016  (atinm, 12:21:30)

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos
-   3.5.8 will be released by end of this week  (atinm, 12:24:24)

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\
Tracker:
<https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>\
  \* ACTION: atinm to move all the design docs of GD2 to
glusterfs-specs\
    (atinm, 12:37:01)\
  \* 4.0 roadmap page :<https://www.gluster.org/community/roadmap/4.0/>\
    (atinm, 12:38:34)\
**Open Floor**\

-   (add your topic here)
-   Fedora 24 will ship with Python3 as default. GA is May. What is our
    prefered strategy for dealing with the switch?
    -   change all \#!/bin/python to \#!/bin/python2, etc.  (most
        distros are already shipping Python3 and have all the
        /bin/python2 symlinks to make this switch now.)
    -   write/rewrite version agnostic python now
    -   use a tool like six <https://pypi.python.org/pypi/six> for
        compatibility
    -   start writing/rewriting now for Python3 and use
        \#!/bin/python3, etc. (until Python3 is the default everywhere)
    -   do nothing now and deal with the carnage in May. ;-)
    -   something else?
-   Announcements
    -   Weekly reminder to announce Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   REMINDER to put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
\
**Wednesday, 13th January 2016 (moderator: atinm)**\
\
**Logs:**\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-13/gluster_community_weekly_meeting.2016-01-13-12.00.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-13/gluster_community_weekly_meeting.2016-01-13-12.00.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-13/gluster_community_weekly_meeting.2016-01-13-12.00.log.html>\
\
**AIs from last meeting**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes (this year) - carried forward
-   rastar and msvbhat to consolidate and publish testing matrix
    on gluster.org. amye can help post Jan 1. - carried forward
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github (after csim comes back on 4th Jan) - carried forward
-   kkeithley to send a mail about using sanity checker tools in the
    codebase - carried forward
-   rtalur/rastar will send a seperate email about the Gerrit patch
    merge strategies to the maintainers list - Done
-   kshlm to write up a README for glusterfs-specs.

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: pranithk

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.8: kshlm

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\
Tracker:
<https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>\
\
**Open Floor**\

-   (add your topic here)
-   Announcements
    -   Weekly reminder to announce Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   REMINDER to put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, ~~30th Decmber 2015~~ 6th January 2016 (moderator:
kshlm)**\
\
**Logs:**\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-06/weekly_gluster_community_meeting.2016-01-06-12.03.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-06/weekly_gluster_community_meeting.2016-01-06-12.03.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2016-01-06/weekly_gluster_community_meeting.2016-01-06-12.03.log.html>\
\
**AIs from last week**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes (next year)
    -   ndevos raised the "having holidays" card
    -   Carried forward
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.8
    -   Carried forward to 3.6.9
-   rastar and msvbhat to consolidate and publish testing matrix
    on gluster.org. amye can help post Jan 1.
    -   Carried forward. Neither rastar or msvbhat present
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github (after csim comes back on 4th Jan)
    -   Carried forward.
-   amye/hagarth to get on top of disucssion on long-term releases
    -   Long term AI. To be done close to 3.8 release.
-   amye/sankarshan to post Gluster Monthly News in January, preferrably
    by mid Jan.
    -   Not scheduled for this week.
    -   Carried forward
-   hagarth to create 3.6.8 for bugzilla version
    -   Done. Thanks kkeithley
-   kkeithley to send a mail about using sanity checker tools in the
    codebase
    -   Carried forward
-   rtalur/rastar will send a seperate email about the Gerrit patch
    merge strategies to the maintainers list
    -   Carried forward
-   atinm/hagarth to share details on the MVP plan for Gluster-4.0
    -   Done.
    -   More information would be helpful

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: pranithk

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month (26th this time)
-   Maintainer for 3.6.8: kshlm
    -   3.6.8 tagged on 6th Jan.
    -   Release announcement pending

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\
Tracker:
<https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>\
\
**Open Floor**\

-   (add your topic here)
-   Announcements
    -   Weekly reminder to announce Gluster attendance of events:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   REMINDER to put (even minor) interesting topics on
        <https://public.pad.fsfe.org/p/gluster-weekly-news>
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
\
**Wednesday, 23 December 2015 (moderator: kshlm):**\
\
**Logs:**\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-23/gluster_weekly_community_meeting_23-12-2015.2015-12-23-12.01.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-23/gluster_weekly_community_meeting_23-12-2015.2015-12-23-12.01.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-23/gluster_weekly_community_meeting_23-12-2015.2015-12-23-12.01.log.html>\
\
\
**AIs from last week**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
    -   will do it next year
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.8
    -   raghu not around, carried forward
-   msvbhat and rastar to follow up on the results of the "Gluster
    testing matrix" email
    -   rastar replied to the mail
    -   rastar and msvbhat will publish consolidated matrix on
        gluster.org
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
    -   csim out till Jan 4
    -   bugzilla still to be done
-   hagarth to decide on 3.7.7 release manager
    -   pranithk volunteered
-   amye to get on top of disucssion on long-term releases
    -   The discussion will resume/conclude closer to the 3.8 release
    -   hagarth will lead
-   amye/sankarshan to post Gluster Monthly News by the end of December
    -   To be done by mid Jan
-   hagarth to create 3.6.8 for bugzilla version
    -   Not done, carried forward
-   kkeithley to send a mail about using sanity checker tools in the
    codebase
    -   Not done, carried forward
-   rtalur/rastar will send a seperate email about the Gerrit patch
    merge strategies to the maintainers list
    -   Not done, carried forward

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?
    -   hagarth will volunteer someone if no one volunteers
        -   pranithk is the release-manager

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.8: volunteer requested (Raghavendra Bhat backup?)
    -   kshlm will manage 3.6.8
    -   3.6.8 has slipped schedule, and retargetted to 26th.

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>
-   CI in CentOS CI
    -   ndevos pulled together a group of volunteers to start working on
        using the CentOS CI infra for Gluster CI
    -   details will be available at
        <https://wiki.centos.org/SpecialInterestGroup/Storage/Gluster/CI>

\
\
=====================================================================================================================================  \
\
**Wednesday, 16th December 2015 (moderator: ndevos):**\
\
**Logs:**\
14:00 &lt; zodbot&gt; Meeting ended Wed Dec 16 13:00:23 2015 UTC.
Information about MeetBot at <http://wiki.debian.org/MeetBot> .\
14:00 &lt; zodbot&gt; Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-16/weekly_gluster_community_meeting.2015-12-16-12.01.html>\
14:00 &lt; zodbot&gt; Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-16/weekly_gluster_community_meeting.2015-12-16-12.01.txt>\
14:00 &lt; zodbot&gt; Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-16/weekly_gluster_community_meeting.2015-12-16-12.01.log.html>\
\
\
\
**AIs from last week**\

-   ndevos to send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.8
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github
-   hagarth to decide on 3.7.7 release manager
-   amye to get on top of disucssion on long-term releases
-   hagarth to post Gluster Monthly News this week
-   hagarth to create 3.6.8 for bugzilla version
-   community needs to find out 3.6.8 release manager
-   raghu to ask for volunteers for release manager for 3.6.8
-   kkeithley\_ to send a mail about using sanity checker tools in the
    codebase
-   rastar to continue the discussion on rebase+fast forward as an
    option to gerrit submit type

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?
    -   hagarth will volunteer someone if no one volunteers

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.8: Raghavendra Bhat
-   3.6.7 Release announcement will follow once packages have
    been built.

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.8>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.8: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

      \
      \
**Wednesday, 9th December 2015:**\
\
**Logs:**\
\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-09/gluster_community_weekly_meeting.2015-12-09-12.00.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-09/gluster_community_weekly_meeting.2015-12-09-12.00.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-12-09/gluster_community_weekly_meeting.2015-12-09-12.00.log.html>\
\
**AIs from last week**\

-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes 
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.8
-   rafi1 to setup a doodle poll for bug triage meeting
    -   Done
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
    -   initial matrix published
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047212.html>
    -   same will appear in gluster.org
    -   carrying forward the AI till completion
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla, 
    github
    -   alternate method found for github and currently is being tested
    -   more updates next week
-   Need to decide if fixing BSD testing for release-3.6 is worth it.
    -   regression on netbsd fail because regression framework changes
        haven't been backported.
    -   until the backport is done, the failures should be ignored
    -   hagarth and rastar volunteered to try backporting the regression
        framework changes
-   rastar Will call for volunteers for 3.7.7 release-manager
    -   Done. But no volunteers yet.
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047192.html>
-   amye to get on top of disucssion on long-term releases.
    -   Discussed with kshlm, will review. Involves legacy web content
        and reviewing for accuracy. (amye is referring to
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047192.html)>
    -   Discussion with board will take some more time to complete.
-    jdarcy to bug     amye about disucssion on long-term releases 
-   hagarth\_ to     start a thread on review backlog 
-   atinm, kshlm to review IPv6 patchset
-   hagarth to post Gluster Monthly News this week

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?
    -   hagarth will volunteer someone if no one volunteers

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.8: Raghavendra Bhat
-   3.6.7 Release announcement will follow once packages have
    been built.

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.7: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>
-   Any conclusion on
    <http://www.gluster.org/pipermail/gluster-devel/2015-November/thread.html#47125>
    ?

   \
   \
=====================================================================================================================================  \
**Wednesday, 2nd December 2015:**\
\
**Logs:**\
&lt;add the links here&gt;\
\
**AIs from last week**\

-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes 
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.8
-   rafi1 to setup a doodle poll for bug triage meeting
    -   the poll is to decide if a new time would allow more
        contributors to attend bug triages
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
    -   initial matrix published
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047212.html>
    -   same will appear in gluster.org
    -   carrying forward the AI till completion
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla, 
    github
    -   alternate method found for github and currently is being tested
    -   more updates next week
-   Need to decide if fixing BSD testing for release-3.6 is worth it.
    -   regression on netbsd fail because regression framework changes
        haven't been backported.
    -   until the backport is done, the failures should be ignored
    -   hagarth and rastar volunteered to try backporting the regression
        framework changes
-   rastar Will call for volunteers for 3.7.7 release-manager
    -   Done. But no volunteers yet.
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047192.html>
-   amye to get on top of disucssion on long-term releases.
    -   Discussed with kshlm, will review. Involves legacy web content
        and reviewing for accuracy. (amye is referring to
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047192.html)>
    -   Discussion with board will take some more time to complete.
-    jdarcy to bug     amye about disucssion on long-term releases 
-   hagarth\_ to     start a thread on review backlog 

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?
    -   hagarth will volunteer someone if no one volunteers

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.8>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.8&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.8: Raghavendra Bhat
-   3.6.7 Release announcement will follow once packages have
    been built.

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.7: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Etherpad for backport requests 
    <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
\
\
**Wednesday, 25 November 2015:**\
\
**Logs:**\
<https://meetbot-raw.fedoraproject.org/gluster-meeting/2015-11-25/gluster_community_weekly.2015-11-25-12.03.html>\
\
**AIs from last week**\

-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes 
    -   ndevos not around and doesn't seem to be done. Carrying
        this forward.
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.8
    -   raghu will carry this forward to the 3.6.8 release.
-   hagarth to post a tracking page on gluster.org for 3.8 by next
    week's meeting
    -   page setup at <https://www.gluster.org/community/roadmap/3.8/>
    -   can be updated by sending PRs to glusterweb
-   rafi1 to setup a doodle poll for bug triage meeting
    -   carried forward
    -   the poll is to decide if a new time would allow more
        contributors to attend bug triages
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
    -   initial matrix published
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047212.html>
    -   same will appear in gluster.org
    -   carrying forward the AI till completion
-   jdarcy to send monthly update for NSR
    -   Will do it later today,
-   samikshan to send status on Gluster Eventing
    -   samikshan not available due to medical issues
    -   carried forward
-   atinm/kshlm to put up the GlusterD 2.0 design doc by end of next
    week
    -   will put up by the end of this week
    -   nearly ready
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla, 
    github
    -   alternate method found for github and currently is being tested
    -   more updates next week
-   Need to decide if fixing BSD testing for release-3.6 is worth it.
    -   regression on netbsd fail because regression framework changes
        haven't been backported.
    -   until the backport is done, the failures should be ignored
    -   hagarth and rastar volunteered to try backporting the regression
        framework changes
-   rastar to close the glusterfs-3.7.6 tracker
    -   Done.
-   rastar Will call for volunteers for 3.7.7 release-manager
    -   Done. But no volunteers yet.
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047192.html>
-   amye to get on top of disucssion on long-term releases.
    -   Discussed with kshlm, will review. Involves legacy web content
        and reviewing for accuracy. (amye is referring to
        <https://www.gluster.org/pipermail/gluster-devel/2015-November/047192.html)>
    -   Discussion with board will take some more time to complete.
-   Need to discuss how we do review-triages
    -   Not done
    -   Someone had to start this. But no one stepped forward.
    -   hagarth says
        -   Enforce aging for patches in gerrit
        -   All of us ensure that we review patches for which we get
            added as reviewers - this should encourage contributors to
            pull in the right reviewers for their patches.
    -   jdarcy says
        -   we arbitrarily designate a weekly top five (or top
            ten, whatever) patches for the "senior staff" to review.
    -   hagarth will start this discsussion

\
\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?
    -   hagarth will volunteer someone if no one volunteers

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.7: Raghavendra Bhat
-   3.6.7 tagged today!
-   Release announcement will follow once packages have been built.

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.7: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   somewhat  related to the above, with all the new work going on
    for 4.0. We need  to make it a requirement that all new code get
    clean Coverity, cppcheck,  clang analyse, and valgrind runs
    before merging.
    -   developers  should feel empowered to run those tools routinely
        during their  development process so that they don't have a
        giant list of problems to  resolve at the last minute.
    -   are there any other tools we could be using?
    -   Need help getting access to Coverity? Or Clang? Just ask!
-   Find an accountable way to ask for backports
    -   Etherpad for backport requests 
        <https://public.pad.fsfe.org/p/gluster-backport-requests>

\
**Wedneday, 18 November 2015:**\
\
**Logs:**\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-11-18/gluster-meeting.2015-11-18-12.01.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-11-18/gluster-meeting.2015-11-18-12.01.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-11-18/gluster-meeting.2015-11-18-12.01.log.html>\
\
**AIs from last week:**\

-   kshlm to check back with misc on the new jenkins slaves - started 
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes - not done - carrying forward
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.7 - carrying forward
-   hagarth to post a tracking page on gluster.org for 3.8 by next
    week's meeting - carry forward
-   rafi to setup a doodle poll for bug triage meeting - carry forward
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org - rastar is preparingthe doc. carrying
    forward to next week
-   jdarcy to send monthly update for NSR - jdarcy will send it out
    after this meeting. Carrying forward to next week.
-   samikshan to send status on Gluster Eventing - carry forward
-   atinm to put up the GlusterD 2.0 design doc by end of next week -
    holidays didn't help with this. Carrying forward.
-   more eyes needed on <http://review.gluster.org/#/c/12321/> - has
    had reviews. Should be okay to merge now. Done.
-   kshlm & csim to set up faux/pseudo user email for gerrit, bugzilla,
    github - Not done. The mailing list discussion just fizzled off.
-   atinm to send a mail to Manu asking his help on 3.6 BSD smoke
    failures - Done. BSD tests should be ignored for 3.6.
-   raghu to send a note in ML to ignore BSD failures - Done
    <https://www.gluster.org/pipermail/gluster-devel/2015-November/047082.html>

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.7: Raghavendra Gowdappa

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.7: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Should  we have an LTS release? There is a community user who is
    currently  running 3.6 in production. They plan to use it long past
    its expected  EOL. They would like to see a LTS release, along the
    lines of, e.g., Ubuntu LTS.
-   Gartner is reporting that Gluster doesn't have a very active
    community, e.g. compared to Ceph.
    -   Maybe one reason is we seem to ignore bug fixes from
        the community. This is not good. - We could do review-triages on
        the lines of bug-triages. The details on how we do this need to
        be ironed out.
    -   orthogonal  to that, anyone who might — despite the risk of
        being ignored — be  looking to contribute and is looking for
        easy bugs to fix can check out
        <http://download.gluster.org/pub/gluster/glusterfs/static-analysis/>
        -   lots real bugs found by Coverity, cppcheck, and Clang.
            -   Coverity  reports should be working again after updating
                to latest version. I  don't know why old versions just
                stop working (and nobody told me, which  probably should
                tell us all something.) - Ran out of time. Carrying this
                to next week.
-   somewhat  related to the above, with all the new work going on
    for 4.0. We need  to make it a requirement that all new code get
    clean Coverity, cppcheck,  clang analyse, and valgrind runs
    before merging.
    -   developers  should feel empowered to run those tools routinely
        during their  development process so that they don't have a
        giant list of problems to  resolve at the last minute.
    -   are there any other tools we could be using?
    -   Need help getting access to Coverity? Or Clang? Just ask!
-   Find an accountable way to ask for backports - Ran out of time.
    Carrying this to next week.

\
\
**Wedneday, 4 November 2015:**\
\
**Logs:**\
14:19 \#gluster-meeting: &lt; zodbot&gt; Meeting ended Wed Nov  4
13:19:55 2015 UTC. Information about MeetBot at
<http://wiki.debian.org/MeetBot> .\
14:19 \#gluster-meeting: &lt; zodbot&gt; Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-11-04/gluster-meeting.2015-11-04-12.11.html>\
14:19 \#gluster-meeting: &lt; zodbot&gt; Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-11-04/gluster-meeting.2015-11-04-12.11.txt>\
14:19 \#gluster-meeting: &lt; zodbot&gt; Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-11-04/gluster-meeting.2015-11-04-12.11.log.html>\
\
\
**AIs from last week:**\

-   kshlm to check back with misc on the new jenkins slaves
-   krishnan\_p and atinmu will remind developers to not work in
    personal repositories, but request one for github.com/gluster
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
-   skoduri, poornimag and obnox\_ to post SDC trip report on
    gluster-devel
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.7
-   hagarth to post a tracking page on gluster.org for 3.8 by next
    week's meeting
-   rafi to setup a doodle poll for bug triage meeting
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
-   hagarth to finish review <http://review.gluster.org/#/c/12210/>
-   atinm to send a monthly update for 4.0 initiative.
-   rastar will open a BZ for 3.7.5 upgrade issue with glusterd
    commands - done
-   atinm will also put up the GlusterD 2.0 design document for review
    in a week or two
-   overclk to review <http://review.gluster.org/#/c/12321/>
-   set up faux/pseudo user email for gerrit, bugzilla, github

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.7>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.7: ?

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.7: Raghavendra Gowdappa

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.7: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Should we promote/watch
    <http://serverfault.com/questions/tagged/glusterfs> ?
-   Should we have an LTS release? There is a community user who is
    currently running 3.6 in production. They plan to use it long past
    our expected EOL. They would like to see a LTS release, along the
    lines of, e.g. Ubuntu LTS.
-   Gartner is reporting that Gluster doesn't have a very active
    community, e.g. compared to Ceph.
    -   Maybe one reason is we seem to ignore bug fixes from
        the community. This is not good.
    -   orthogonal to that, anyone who might — despite the risk of being
        ignored — be looking to contribute and is looking for easy bugs
        to fix can check out
        <http://download.gluster.org/pub/gluster/glusterfs/static-analysis/>
        -   lots real bugs found by Coverity, cppcheck, and Clang.
            -   Coverity reports should be working again after updating
                to latest version. I don't know why old versions just
                stop working (and nobody told me, which probably should
                tell us all something.)
-   somewhat related to the above, with all the new work going on
    for 4.0. We need to make it a requirement that all new code get
    clean Coverity, cppcheck, clang analyse, and valgrind runs
    before merging.
    -   developers should feel empowered to run those tools routinely
        during their development process so that they don't have a giant
        list of problems to resolve at the last minute.
    -   are there any other tools we could be using?
    -   Need help getting access to Coverity? Just ask!

\
\
**Wednesday, 28th October 2015 :**\
\
**Logs:**\
\
(09:19:13 AM) zodbot: Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-10-28/gluster-meeting.2015-10-28-12.00.html>\
(09:19:13 AM) zodbot: Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-10-28/gluster-meeting.2015-10-28-12.00.txt>\
(09:19:13 AM) zodbot: Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-10-28/gluster-meeting.2015-10-28-12.00.log.html>\
\
**AIs from last week:**\

-   kshlm to check back with misc on the new jenkins slaves
-   krishnan\_p and atinmu will remind developers to not work in
    personal repositories, but request one for github.com/gluster
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
-   skoduri, poornimag and obnox\_ to post SDC trip report on
    gluster-devel
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.7
-   kshlm to clean up 3.7.4 tracker bug - ~~not done, next week for
    sure~~ DONE!!!
-   hagarth to post a tracking page on gluster.org for 3.8 by next
    week's meeting - In progress
-   rafi to setup a doodle poll for bug triage meeting
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
-   hagarth to review <http://review.gluster.org/#/c/12210/> - review
    partially done
-   atinm to send a monthly update for 4.0 initiative.

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.6>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Manager for 3.7.6: Raghavendra Talur

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month
-   Maintainer for 3.6.7: Raghavendra Gowdappa

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month
-   Maintainer for 3.5.7: Niels de Vos

\
**GlusterFS 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   How to manage a bot user for our Github organization
    <https://www.gluster.org/pipermail/gluster-infra/2015-October/001459.html>

      \
**Wednesday, 21st October 2015 :**\
\
**Logs:**\
\
\
**AIs from last week:**\

-   kshlm to check back with misc on the new jenkins slaves
-   krishnan\_p and atinmu will remind developers to not work in
    personal repositories, but request one for github.com/gluster
-   overclk will send another patch to enhance latest dht-scalability
    design doc in glusterfs-specs - DONE
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
-   skoduri, poornimag and obnox\_ to post SDC trip report on
    gluster-devel
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.7
-   kshlm to clean up 3.7.4 tracker bug
-   hagarth to post a tracking page on gluster.org for 3.8 by next
    week's meeting
-   rafi to setup a doodle poll for bug triage meeting
-   rastar and msvbhat to publish a test exit criterion for major/minor
    releases on gluster.org
-   kkeithley to post details of the plan on closing bugs filed against
    mainline and pre-release

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.6>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Engineer for 3.7.6: Raghavendra Talur

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month

\
**Glusterfs 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   \

\
\
\
=================================================\
\
\
**Wednesday, 14th October 2015 :**\
\
**Logs:**\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-10-14/gluster-meeting.2015-10-14-12.01.html>
-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-10-14/gluster-meeting.2015-10-14-12.01.txt>
-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-10-14/gluster-meeting.2015-10-14-12.01.log.html>

\
**AIs from last week:**\

-   kshlm to check back with misc on the new jenkins slaves
-   krishnan\_p will add information about GlusterD-2.0 to the weekly
    news
-   krishnan\_p and atinmu will remind developers to not work in
    personal repositories, but request one for github.com/gluster
-   krishnan\_p will send an email to the -devel list about merging the
    glusterd-2.0 work into the main glusterfs repo - DONE
-   kkeithley will close all the EOL'd bugs with a note - DONE
-   overclk will send another patch to enhance latest dht-scalability
    design doc in glusterfs-specs
-   jdarcy and avra  will post version of the NSR spec "pretty soon" -
    DONE
-   kshlm to clean up 3.7.4 tracker bug
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
-   poornimag and skoduri will write a trip report for SDC
-   obnox to write up a report on his trip to SDC.
-   pranithk will send out a mail to the community on 3.7.5 release and
    updates - DONE
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.7
-   All the leads to update community on the outcomes of the design
    discussions - DONE

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.5>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Engineer for 3.7.6: Pranith

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month

\
**Glusterfs 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   change the time for the bug triage meeting (now each Tuesday at
    12:00 UTC)
-   Release testing strategy &lt;-- let us discuss this next week
    -   How do we make our pre-release testing more deterministic?
        -   Identify a list of tests to be run for every minor and major
            release?
-   close bugs filed against mainline and pre-release that are &gt;1
    year old? (except for RFEs?)
    -   (selectively) update mainline and pre-release bugs to 3.X.0
        version after 3.X release
        -   is there any semantic difference between mainline and
            pre-release any more?
-   What's our position on the syscall wrappers? Are we supposed to be
    using them?

\
\
\
=================================================\
\
\
**Wednesday, 7th October 2015 (moderated by rafi):**\
\
**Logs:**\

-   Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-10-07/gluster-meeting.2015-10-07-12.02.html>
-   Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-10-07/gluster-meeting.2015-10-07-12.02.txt>
-   Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-10-07/gluster-meeting.2015-10-07-12.02.log.html>

\
**AIs from last week:**\

-   kshlm to check back with misc on the new jenkins slaves 
    -   moved to the next week
-   krishnan\_p will add information about GlusterD-2.0 to the weekly
    news
    -   moved to the next week
-   krishnan\_p and atinmu will remind developers to not work in
    personal repositories, but request one for github.com/gluster
    -   moved to the next week
-   krishnan\_p will send an email to the -devel list about merging the
    glusterd-2.0 work into the main glusterfs repo
    -   moved to the next week
-   kkeithley will close EOL bugs
    -   almost done, some pending jobs remaining
-   overclk will get the dht-scalability doc in glusterfs-specs update
    to the latest design
    -   almost done, some pending jobs remaining
-   jdarcy (and/or others) will post version of the NSR spec "pretty
    soon"
    -   moved to the next week
-   kshlm to clean up 3.7.4 tracker bug
    -   moved to the next week
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
    -   moved to the next week
-   poornimag and skoduri will write a trip report for SDC
    -   moved to the next week
-   obnox to write up a report on his trip to SDC.
    -   moved to the next week
-   pranithk will update the community on 3.7.5 release plans.
    -   moved to the next week
-   raghu to call for volunteers and help from maintainers for doing
    backports listed by rwareing to 3.6.7
    -   moved to the next week
-   All the leads to update community on the outcomes of the
    design discussions.
    -   moved to the next week
-   msvbhat to send out an update on DiSTAF once he pushes all his new
    changes and creates repo under github.com/gluster
    -   done

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.5>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Engineer for 3.7.5: Pranith

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month

\
**Glusterfs 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   change the time for the bug triage meeting (now each Tuesday at
    12:00 UTC)
-   Release testing strategy &lt;-- let us discuss this next week
    -   How do we make our pre-release testing more deterministic?
        -   Identify a list of tests to be run for every minor and major
            release?

\
\
=================================================\
**Wednesday, 30th September 2015 (moderated by kshlm):**\
\
Logs:\

-   Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-30/gluster-meeting.2015-09-30-12.02.html>
-   Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-30/gluster-meeting.2015-09-30-12.02.txt>
-   Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-30/gluster-meeting.2015-09-30-12.02.log.html>

\
**Action items from last week**\

-   kshlm to check back with misc on the new jenkins slaves
    -   Moved to next week
-   krishnan\_p will add information about GlusterD-2.0 to the weekly
    news
    -   Moved to next week
-   krishnan\_p and atinmu will remind developers to not work in
    personal repositories, but request one for github.com/gluster
    -   Moved to next week
-   krishnan\_p will send an email to the -devel list about merging the
    glusterd-2.0 work into the main glusterfs repo
    -   Moved to next week
-   poornimag to send a mail on gluster-devel asking for volunteers to
    backport glfs\_fini patches to release-3.5
    -   Done
-   kkeithley will reply to his previous email, confirming that
    End-Of-Life bugs will be closed
    -   Done
-   kkeithley will close all the EOL'd bugs with a note
    -   Moved to next week
-   overclk will get the dht-scalability doc in glusterfs-specs update
    to the latest design
    -   Moved to next week
-   jdarcy (and/or others) will post version of the NSR spec "pretty
    soon"
    -   Moved to next week
-   kshlm to clean up 3.7.4 tracker bug
    -   Moved to next week
-   ndevos send out a reminder to the maintainers about more actively
    enforcing backports of bugfixes
    -   Moved to next week
-   hagarth will add a topic to the agenda for next weeks meeting about
    release testing - DONE
-   amye will post
    <http://blog.gluster.org/2015/08/welcome-to-the-new-gluster-community-lead/>
    to the mailing lists and provide a general intro - DONE

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.5>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Engineer for 3.7.5: Pranith

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month

\
**Glusterfs 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   change the time for the bug triage meeting (now each Tuesday at
    12:00 UTC)
-   Release testing strategy
    -   How do we make our pre-release testing more deterministic?
        -   Identify a list of tests to be run for every minor and major
            release?

\
\
**================================================================================================================================**\
**Wednesday, 23rd September 2015:**\
Logs:\

-   ...
-   15:04 &lt; zodbot&gt; Meeting ended Wed Sep 23 13:04:45 2015 UTC.
    Information about MeetBot at <http://wiki.debian.org/MeetBot> .
-   15:04 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-23/gluster-meeting.2015-09-23-12.01.html>
-   15:04 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-23/gluster-meeting.2015-09-23-12.01.txt>
-   15:04 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-23/gluster-meeting.2015-09-23-12.01.log.html>

\
**Action items from last week**\

-   kshlm to check back with misc on the new jenkins slaves
-   krishnan\_p to update Gluster News about Gluster.next progress
-   poornimag to send a mail on gluster-devel asking for volunteers to
    backport glfs\_fini patches to release-3.5
-   kkeithley will send an email to the list to get opinions on how to
    close/move EOL'd bugs
-   overclk will get the dht-scalability doc in glusterfs-specs update
    to the latest design
-   jdarcy (and/or others) will post version of the NSR spec "pretty
    soon"

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.5>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.5&hide_resolved=1>
-   Next release target: approx. 30th of each month
-   Release Engineer for 3.7.5: Pranith

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>
-   Target next release: approx. 20th of each month

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: approx. 10th of each month

\
**Glusterfs 3.8**\

-   <https://public.pad.fsfe.org/p/gluster-3.8-features>

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Testing for various releases
-   posting
    <http://blog.gluster.org/2015/08/welcome-to-the-new-gluster-community-lead/>
    to the mailing lists and general introduction for Amye
-   Moderator for the next meeting(s)
-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   ... add your own topic here

\
\
**================================================================================================================================**\
**Wednesday, 16th September 2015:**\
Logs:\

-   ...
-   15:03 &lt; zodbot&gt; Meeting ended Wed Sep 16 13:03:11 2015 UTC.
    Information about MeetBot at <http://wiki.debian.org/MeetBot> .
-   15:03 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-16/gluster-meeting.2015-09-16-12.01.html>
-   15:03 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-16/gluster-meeting.2015-09-16-12.01.txt>
-   15:03 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-16/gluster-meeting.2015-09-16-12.01.log.html>
-   \

\
**Action items from last week**\

-   kshlm to check back with misc on the new jenkins slaves
-   krishnan\_p to update Gluster News about Gluster.next progress
-   hagarth to post a note on gluster-devel asking for volunteers for
    the role of release maintainer for 3.7.5
-   poornimag to send a mail on gluster-devel asking for volunteers to
    backport glfs\_fini patches to release-3.5
-   rastar  to initiate discussion on exploring the different
    approaches  towards  doing GlusterFS release management and
    announcements
-   closing old bugs on unsupported versions and removing unsupported
    versions from bugzilla

\
**GlusterFS 3.7**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of September

\
**GlusterFS 3.6**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.6&hide_resolved=1>

\
**GlusterFS 3.5**\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.7>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.7>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
**Glusterfs 3.8**\

-   ...

\
**GlusterFS 4.0**\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
**Open Floor**\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   ... add your own topic here

\
**================================================================================================================================**\
\
\
**Wednesday, 9th September 2015:**\
Logs:\

-   &lt;zodbot&gt; Meeting ended Wed Sep  9 13:05:58 2015 UTC.
    Information about MeetBot at <http://wiki.debian.org/MeetBot>
-   &lt;zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-09/gluster-meeting.2015-09-09-12.00.html>
-   &lt;zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-09/gluster-meeting.2015-09-09-12.00.txt>
-   &lt;zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-09-09/gluster-meeting.2015-09-09-12.00.log.html>

Action items from last week:\
\
   \* msvbhat/rastar to send update mailing list with a DiSTAF how-to
and start discussion on enhancements to DiSTAF\
   \* kshlm to check back with misc on the new jenkins slaves.\
   \* krishnan\_p to update Gluster News about Gluster.next progress\
   \* hagarth to post a note on gluster-devel asking for volunteers for
the role of release maintainer for 3.7.5\
   \* poornimag to send a mail on gluster-devel asking for volunteers to
backport glfs\_fini patches to release-3.5\
   \* rastar to initiate discussion on exploring the different
approaches towards doing GlusterFS release management and announcements\
\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of September

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5\
      Tracker:
<https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>\

-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Glusterfs 3.8\

-   Discussion:
    <http://www.gluster.org/pipermail/gluster-users/2015-July/022722.html>

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor'\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   ~~What happened to the Weekly Gluster News blog thing?  Seems to
    have stopped a few weeks ago. :(~~
-   favicon.ico for the Gluster website seems wrong.  Or do we have a
    new logo?
-   Seems like a lot of non-Gluster content on Planet Gluster. 
    Technosophos?
-   "Community Reminder" daemon/scheduler useful?.  Put in email
    address, when to send reminder, and the task.  Useful for
    fire-and-forget reminders for eg "Gluster News" author, people with
    action items from the meeting, etc. ;)
-   Should we consider passing Jepsen
    (<https://github.com/aphyr/jepsen)> as a gating factor for GlusterFS
    4.0?
    -   This will be added to the list of things to consider
    -   Email to Kyle (Jepsen author) sent.  Cc-d jdarcy and kshlm.

\
**================================================================================================================================**\
\
**Previous Gluster Community Meetings**\
\
**Wednesday, 2nd September 2015:**\
Logs:\
15:01 &lt; zodbot&gt; Meeting ended Wed Sep  2 13:01:08 2015 UTC.
Information about MeetBot at <http://wiki.debian.org/MeetBot> .\
15:01 &lt; zodbot&gt; Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-09-02/gluster-meeting.2015-09-02-12.00.html>\
15:01 &lt; zodbot&gt; Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-09-02/gluster-meeting.2015-09-02-12.00.txt>\
15:01 &lt; zodbot&gt; Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-09-02/gluster-meeting.2015-09-02-12.00.log.html>\
\
\
Action items from last week:\
    \* raghu to fill in the contents for release schedule and ask tigert
to\
       push the page in gluster.org - done
(<http://www.gluster.org/community/release-schedule/)> \
   \* msvbhat/rtalur to send update mailing list with a DiSTAF how-to
and\
   \*  start discussion on enhancements to DiSTAF\
   \* kshlm to checkback with misc on the new jenkins slaves.\
   \* kslm to send  out an announcement regarding the approaching
deadline for Gluster 3.7 next week. - done\
   \* hchiramm\_ to improve release documentation - not done -
superseded by another AI on rastar\
   \* raghu to announce 3.6.5 on mailing lists - done
(<http://www.gluster.org/pipermail/gluster-devel/2015-August/046570.html)>\
   \* krishnan\_p to update Gluster News about Gluster.next progress\
    \* krishnan\_p to send an email about nanomsg.org to gluster-dev -
done\
\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of August

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5\
      \
      poornimag needs help to backport glfs\_fini patches to 3.5  \
      Tracker:
<https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>\

-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Glusterfs 3.8\

-   Discussion:
    <http://www.gluster.org/pipermail/gluster-users/2015-July/022722.html>

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor'\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>

\
===============================================================================\
\
**Gluster community meetings**\
\
**Wednesday, 26th August 2015:**\
Logs:\
    Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-26/gluster-meeting.2015-08-26-12.00.html>\
   Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-26/gluster-meeting.2015-08-26-12.00.txt>\

-    Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-08-26/gluster-meeting.2015-08-26-12.00.log.html>

    \
\
Action items from last week:\
    \* raghu to fill in the contents for release schedule and ask tigert
to\
       push the page in gluster.org\
   \* msvbhat to  do 3.7.3 announcement on the gluster blog and social
media\
   \* msvbhat/rtalur to send update mailing list with a DiSTAF how-to
and\
   \*  start discussion on enhancements to DiSTAF.\
   \* kshlm to checkback with misc on the new jenkins slaves.\
   \* poornimag needs help to backport glfs\_fini patches to 3.5  \
   \* kslm to send  out an announcement regarding the approaching
deadline\
   \*  for Gluster 3.7 next week.\
   \* raghu to make 3.6.5 this Friday.\
   \* hchiramm\_ to improve release documentation\
   \* on Saravana\_ to send out a mail to gluster-infra\
\
\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of August

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Glusterfs 3.8\

-   Discussion:
    <http://www.gluster.org/pipermail/gluster-users/2015-July/022722.html>

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor'\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Per release documentation. Users are landing on 3.2 documentation
    from google itseems. How can we make this better
-   Spurious failures - status
-   Can we add a FAQ page in the HOME page here:
    <http://www.gluster.org/mailman/listinfo/gluster-users>

        This should be something similar to :
<https://www.redhat.com/mailman/listinfo/libguestfs> -&gt; FAQ\

-   FAQ should contain: 
-   1\. getting gluster version and giving the same while raising a question.
-   2\. faqs for commonly observed issues.
-   3\. log locations and how to post logs.
-   4\. getting gluster volume info.
-   5\. gluster processes running info.
-   and etc.,
-   FAQ should aid user and raise question with most required info.    

===============================================================================\
\
\
**Wednesday, 19th August 2015:**\
Logs:\
Minutes :
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-19/gluster-meeting.2015-08-19-12.01.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-19/gluster-meeting.2015-08-19-12.01.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-19/gluster-meeting.2015-08-19-12.01.log.html>\
\
    \
\
Action items from last week:\
\* tigert to send a reminder mail to ask for feedback for gluster\
  calendar integration done\
\* raghu to fill in the contents for release schedule and ask tigert to\
  push the page in gluster.org\
\* rtalur to setup a new project gerrit specs in review.gluster.org
done\
\* msvbhat to  do 3.7.3 announcement on the gluster blog and social
media\
\* pranithk to write up a post announcing EC's production readiness\
\* msvbhat/rtalur to send update mailing list with a DiSTAF how-to and\
  start discussion on enhancements to DiSTAF.\
\* kshlm  to test the new jenkins slave in ci.gluster.org\
\* poornimag to backport one of the libgfapi related changes into 3.5\
\* Instead of maintaining a public pad, integrate the gluster event\
  details in gluster.org, tigert / hchiramm to work on it done\
\* kkeithley to drop a follow up mail about spurious failure fixes done\
\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of August

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Glusterfs 3.8\

-   Discussion:
    <http://www.gluster.org/pipermail/gluster-users/2015-July/022722.html>

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor'\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Per release documentation. Users are landing on 3.2 documentation
    from google itseems. How can we make this better
-   Spurious failures - status
-   Can we add a FAQ page in the HOME page here:
    <http://www.gluster.org/mailman/listinfo/gluster-users>

        This should be something similar to :
<https://www.redhat.com/mailman/listinfo/libguestfs> -&gt; FAQ\

-   FAQ should contain: 
-   1\. getting gluster version and giving the same while raising a question.
-   2\. faqs for commonly observed issues.
-   3\. log locations and how to post logs.
-   4\. getting gluster volume info.
-   5\. gluster processes running info.
-   and etc.,
-   FAQ should aid user and raise question with most required info.    

\
==================================================================================================\
Location: \#gluster-meeting on irc.freenode.net\
Time: (need to sanity check times with the zone changes)\

-   17:30  IST (Bangalore, etc.)
-   12:00  **UTC**
-   12:00 GMT/WET (UK)
-   14:00 CEST (Amsterdam, etc.)
-   8:00 AM US/Canada EDT
-   5:00 AM US/Canada PDT
-   or in your local shell/terminal: **date -d "12:00 UTC"**

\
\
Instructions:\

-   start with \#startmeeting
-   use \#topic, \#action, \#info and \#agreed commands to make notes in
    the minutes
-   end the meeting with \#endmeeting
-   when done, paste the links to the logs in this etherpad
-   prepare the meeting agenda for next week, move the current age

\
**Wednesday, 12th August 2015:**\
Logs:\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-12/gluster-meeting.2015-08-12-11.59.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-12/gluster-meeting.2015-08-12-11.59.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-12/gluster-meeting.2015-08-12-11.59.log.html>\
\
Action items from last week:\

-    tigert  summarize options for integrating a calendar on the
    website, call for feedback done
-   based on the feed back from the mail sent by raghu , gluster.org
    need to be updated
-   rtalur setup a new project gerrit specs in review.gluster.org done
-   hagarth and kshlmto do 3.7.3 announcement on the gluster blog and
    social media. 
-   pranithk to write up a post announcing EC's production readiness.
-   rtalur to send update mailing list with a DiSTAF how-to and start
    discussion on enhancements to DiSTAF.
-   kshlm  to test the new jenkins slave in ci.gluster.org - did some
    tests, but  misc did most of the testing. I'll continue this week.
-   shyam will announce DHT2 related work efforts and repository for
    Gl4.0 this week &lt;done&gt;
-   rafi need to add a new topic for GlusterFS 3.8 &lt;done&gt;

\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of August

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Glusterfs 3.8\

-   Discussion:
    <http://www.gluster.org/pipermail/gluster-users/2015-July/022722.html>

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor'\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Per release documentation. Users are landing on 3.2 documentation
    from google itseems. How can we make this better
-   Spurious failures - status

\
\
======================================================================================================================================================\
**Gluster community meetings**\
\
Location: \#gluster-meeting on irc.freenode.net\
Time: (need to sanity check times with the zone changes)\

-   17:30  IST (Bangalore, etc.)
-   12:00  **UTC**
-   12:00 GMT/WET (UK)
-   14:00 CEST (Amsterdam, etc.)
-   8:00 AM US/Canada EDT
-   5:00 AM US/Canada PDT
-   or in your local shell/terminal: **date -d "12:00 UTC"**

\
\
Instructions:\

-   start with \#startmeeting
-   use \#topic, \#action, \#info and \#agreed commands to make notes in
    the minutes
-   end the meeting with \#endmeeting
-   when done, paste the links to the logs in this etherpad
-   prepare the meeting agenda for next week, move the current age

\
**Wednesday, 5th August 2015:**\
Logs:\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-05/gluster-meeting.2015-08-05-12.00.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-05/gluster-meeting.2015-08-05-12.00.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-08-05/gluster-meeting.2015-08-05-12.00.log.html>\
\
Action items from last week:\

-   tigert summarize options for integrating a calendar on the website,
    call for feedback
-   hagarth and raghu to prepare release-schedule \[done\]
-   overclk to create a feature page about lockdep in couple of week's
    time \[done\]
-   hagarth to do 3.7.3 announcement on the gluster blog and
    social media.
-   ndevos to help kshlm close bugs - &lt;done&gt;
-   pranithk to write up a post announcing EC's production readiness.
-   rtalur to send update mailing list with a DiSTAF how-to and start
    discussion on enhancements to DiSTAF.
-   kshlm to test the new jenkins slave in ci.gluster.org - did some
    tests, but misc did most of the testing. I'll continue this week.

\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.4>
-   Open BZs:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.4&hide_resolved=1>
-   Next release target: Last week of August

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor'\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   Per release documentation. Users are landing on 3.2 documentation
    from google itseems. How can we make this better
-   ...your topic here?

\
\
**Wednesday, 29th July 2015:**\
Logs:\

-   Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-29/gluster-meeting.2015-07-29-12.01.html>
-   Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-29/gluster-meeting.2015-07-29-12.01.txt>
-   Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-29/gluster-meeting.2015-07-29-12.01.log.html>

\
Action Items from Last week:\

-   \* kshlm to send update on gluster-office-hours spreadsheet - done
-   \* hchiramm to update about packaging emails  - Deferred ( Aug
    2nd week)
-   \* tigert summarize options for integrating a calendar on the
    website,
-     call for feedback
-   \* hagarth will publish 4.0 roadmap this week
    -   TBD, will do so by Aug 5th
-   \* kshlm to release 3.7.3 by this week - done
-   \* raghu to reassess timeline for next 3.6 release
-   \* overclk to create a feature page about lockdep in couple of
    week's time

\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   3.7.3 released
-   Target next release: TBD

\
GlusterFS 3.6:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
GlusterFS 4.0:\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring your own topic:\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   regression test failures

\
**Wednesday, 22nd July 2015:**\
Logs:\
   \
 Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-07-22/gluster-meeting.2015-07-22-12.02.html>\
 Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-07-22/gluster-meeting.2015-07-22-12.02.txt>\
 Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-07-22/gluster-meeting.2015-07-22-12.02.log.html>\
\
Action Items from Last week:\

-   hchiramm to update about packaging emails  \#Deferred ( Aug
    2nd week)
-   tigert summarize options for integrating a calendar on the website,
    call for feedback - Moved to next week
-   hagarth should have published the 4.0 roadmap to gluster.org last
    week
-   hchiramm will send an update on WIP documentation issue - done
-   kshlm to add himself to the gluster-office-hours schedule. - done
-   &lt;someone&gt; to Send a request to mailing list requesting for
    volunteers to be release-manager for 3.7.3 - kshlm has volunteered
-   Get hagarth to clear up the speculations about "release-manager' -
    done
-   hagarth will publish 4.0 roadmap this week - moved to next week
-   overclk should have created a feature page about lockdep - Moved to
    2 weeks

\
GlusterFS 3.7:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   Target release for 3.7.3: the week of 15th of July

\
GlusterFS 3.6:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>

\
GlusterFS 3.5:\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
GlusterFS 4.0:\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring your own topic:\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   REMINDER to put (even minor) interesting topics on
    <https://public.pad.fsfe.org/p/gluster-weekly-news>
-   ...your topic here?

\
\
**Wednesday, 15th July 2015:**\
\
Logs\

-   \[Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-15/gluster-meeting.2015-07-15-12.01.html>
-   Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-15/gluster-meeting.2015-07-15-12.01.txt>
-   Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-15/gluster-meeting.2015-07-15-12.01.log.html>

\
Action Items\

-   spot will ask about a potential Justin replacement
-   hchiramm to update about packaging emails :TBD
-   tigert summarize options for integrating a calendar on the website,
    call for feedback
-   hagarth shoudl have completed the roadmap planning for the next
    gluster releases
-   hagarth should have published the 4.0 roadmap to gluster.org last
    week
-   csim/misc to pickup the requesting of public IPs and those kind of
    things for our new servers (or VPN)
-   overclk should have created a feature page about lockdep
-   hchiramm should have come up with suggestions on how/where to post
    work-in-progress documentation
    -   includes summary of the discussion we had during the last
        meeting
-   atinm will start a schedule for office hours in \#gluster
-   *HELP*: maintainers can volunteer to become release manager for
    3.7.3
-   *HELP*: &lt;someone&gt; propose a roster/schedule for hosting the
    weekly meeting (all     maintainers should participate)

\
GlusterFS 3.7\

-   Atin released and announced glusterfs-3.7.2 the end of last week
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   Target release for 3.7.3: the week of 15th of July

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release: ASAP, blocked on NetBSD compile fixes

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   ...your topic here?

\
\
\
**Wednesday, 8th July 2015:**\
\
Logs\

-   ...paste zodbot output here
-   15:10 &lt; zodbot&gt; Meeting ended Wed Jul  8 13:10:26 2015 UTC.
    Information about MeetBot at <http://wiki.debian.org/MeetBot> .
-   15:10 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-08/gluster-meeting.2015-07-08-12.01.html>
-   15:10 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-08/gluster-meeting.2015-07-08-12.01.txt>
-   15:10 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-07-08/gluster-meeting.2015-07-08-12.01.log.html>
-   \

\
Action Items\

-   kkeithley to check on new Forge hand-off from JustinClift
-   hchiramm to updpate about packaging emails
-   tigert summarize options for integrating a calendar on the website,
    call for feedback
-   hagarth will start with planned roadmaps for all gluster.next
    releases
-   csim/misc to pickup the requesting of public IPs and those kind of
    things for our new servers
-   hagarth to push 4.0 roadmap on the site
-   overclk to put up feature page for lockdep
-   krishnan\_p to send out email on devel list about improving our
    epoll solution

\
GlusterFS 3.7\

-   Atin released and announced glusterfs-3.7.2 the end of last week
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   Target release for 3.7.3: TBD

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 was targetted for Wednesday last week
        (June 6)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.6>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.6>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   Gluster 3.8 plans
-   IRC office hours
-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   &lt;someone&gt; propose a roster/schedule for hosting the weekly
    meeting (all maintainers should participate)
-   ...your topic here?

\
\
\
**Wednesday, 1st July 2015:**\
\
Logs\

-   <http://meetbot-raw.fedoraproject.org/teams/gluster-meeting/gluster-meeting.2015-07-01-12.05.html>
-   <http://meetbot.fedoraproject.org/teams/gluster-meeting/gluster-meeting.2015-07-01-12.05.log.html>

\
Action Items\

-   JustinClift to demo the new Forge this week
-   hchiramm to updpate about packaging emails
-   tigert summarize options for integrating a calendar on the website,
    call for feedback.
-   hagarth will start with planned roadmaps for all gluster.next
    releases \[TBD - will do so by next week\]
-   csim/misc to pickup the requesting of public IPs and those kind of
    things for our new servers
-   hagarth should remove the meeting invite request - Done
-   raghu to announce 3.6.4beta2 in the mailing list (post RPM build)
-   ndevos to release 3.5.5 before end of June
-   hagarth to push 4.0 roadmap on the site - \[TBD, will do so by next
    week\]
-   overclk to put up feature page for lockdep
-   krishnan\_p to send out email on devel list about improving our
    epoll solution

\
GlusterFS 3.7\

-   Atin released and announced glusterfs-3.7.2 the end of last week
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   Target release for 3.7.3: TBD

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 was targetted for Wednesday last week
        (June 6)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.5>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.5>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: before the end of June

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   &lt;someone&gt; propose a roster/schedule for hosting the weekly
    meeting (all maintainers should participate)
-   ...your topic here?

\
\
**Wednesday, 24th June 2015:**\
\
Logs\

-   Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-24/gluster-meeting.2015-06-24-12.02.html>
-   Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-24/gluster-meeting.2015-06-24-12.02.txt>
-   Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-24/gluster-meeting.2015-06-24-12.02.log.html>

\
Action Items\

-   JustinClift to demo the new Forge next week
-   hchiramm to udpate about packaging emails
-   tigert summarize options for integrating a calendar on the website,
    call for feedback.
-   hagarth will start with planned roadmaps for all gluster.next
    releases
-   csim/misc to pickup the requesting of public IPs and those kind of
    things for our new servers
-   hagarth should remove the meeting invite request
-   raghu to announce 3.6.4beta2 in the mailing list (post RPM build)
-   ndevos to release 3.5.5 before end of June
-   hagarth to push 4.0 roadmap on the site.
-   overclk to put up feature page for lockdep
-   krishnan\_p to send out email on devel list about improving our
    epoll solution

\
GlusterFS 3.7\

-   Atin released and announced glusterfs-3.7.2 the end of last week
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   Target release for 3.7.3: TBD

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 was targetted for Wednesday last week
        (June 6)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.5>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.5>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: before the end of June

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\
\
**Wednesday, 17 June 2015:**\
\
Logs:\

-   ... paste zodbot URLs here

\
Action Items from last week:\

-   JustinClift will demo the new Forge next week (week of 22 June)
-   hchiramm\_ will send out a call (email and blog?) for volunteers for
    helping with the packaging
-   tigert summarize options for integrating a calendar on the website,
    call for feedback
-   hagarth will start with planned roadmaps for all gluster.next
    releases
-   csim/misc to pickup the requesting of public IPs and those kind of
    things for our new servers
-   EVERYONE Announce participation and times of Gluster related
    presentations on the community lists
-   hagarth should remove the meeting invite request

\
GlusterFS 3.7\

-   Atin released and announced glusterfs-3.7.2 the end of last week
-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.3&hide_resolved=1>
-   Target release for 3.7.3: TBD

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 was targetted for Wednesday last week
        (June 6)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.5>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.5>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: before the end of June

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   ...your topic here?

\
\
**Previous meetings**\
\
**Wednesday, 17 June 2015:**\
\
Logs:\

-   ... paste zodbot URLs here
-   15:14 \#gluster-meeting: &lt; zodbot&gt; Meeting ended Wed Jun 17
    13:14:51 2015 UTC. Information about MeetBot at
    <http://wiki.debian.org/MeetBot> .
-   15:14 \#gluster-meeting: &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-17/gluster-meeting.2015-06-17-12.00.html>
-   15:14 \#gluster-meeting: &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-17/gluster-meeting.2015-06-17-12.00.txt>
-   15:14 \#gluster-meeting: &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-17/gluster-meeting.2015-06-17-12.00.log.html>

\
\
Action Items from last week:\

-   JustinClift will have something to say about the Gluster Forge v2 on
    the June 10 meeting (try again on the 17th)
-   hchiramm\_ will send out a call (email and blog?) for volunteers for
    helping with the packaging
-   tigert summarize options for integrating a calendar on the website,
    call for feedback
-   msvbhat to start a discussion about more featured automated testing
    (distaf + jenkins?)
-   hagarth will start with planned roadmaps for all gluster.next
    releases
-   csim/misc will send an email about the idea to migrate to
    Gerrithub.io, and collect questions for relaying
-   csim/misc to pickup the requesting of public IPs and those kind of
    things for our new servershi
-   EVERYONE Announce participation and times of Gluster related
    presentations on the community lists
-   \[for next week, 24 June\] hagarth should remove the meeting invite
    request

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.2>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.2&hide_resolved=1>
-   Target release for 3.7.2: week of June 15

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 was targetted for Wednesday last week
        (June 6)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.5>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.5>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: before the end of June

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   maintainers@gluster.org is live, component maintainers have been
    subscribed
-   Changes to review workflow wrt regression
    <http://thread.gmane.org/gmane.comp.file-systems.gluster.devel/11486>
-   NetBSD regression improvements
-   ...your topic here?

\
\
\
**Wednesday, 10 June 2015:**\
\
Logs:\

-   15:09 &lt; zodbot&gt; Meeting ended Wed Jun 10 13:09:17 2015 UTC.
    Information about MeetBot at <http://wiki.debian.org/MeetBot> .
-   15:09 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-10/gluster-meeting.2015-06-10-12.01.html>
-   15:09 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-10/gluster-meeting.2015-06-10-12.01.txt>
-   15:09 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-10/gluster-meeting.2015-06-10-12.01.log.html>

\
Action Items from last week:\

-   JustinClift will have something to say about the Gluster Forge v2 on
    the June 10 meeting
-   hchiramm\_ will send out a call (email and blog?) for volunteers for
    helping with the packaging  \[TBD\]
-   tigert summarize options for integrating a calendar on the website,
    call for feedback
    -   (I  am unable to attend this week, so summarizing here: I have
        not had time  to look into this in depth yet. However, we do
        have the Red Hat events  calendar that is pulling data from yml
        files in community.redhat.com:
        <http://community.redhat.com/events/> and the event files are in
        <https://github.com/OSAS/rh-events> - maybe we could do
        something based on this? 
    -   Information about local events needs to be collected for this to
        work at all, this is the other half of the task!
-   EVERYONE Announce participation and times of Gluster related
    presentations on the community lists

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.2>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.2&hide_resolved=1>
-   Target release for 3.7.2: week of June 15

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 is targetted for the end of this week
        (June 5)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.5>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.5>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   Weekly reminder to announce Gluster attendance of events:
    <https://public.pad.fsfe.org/p/gluster-events>
-   Infra issues
    -   Gerrit terribly slow
    -   NetBSD regression problematic still
-   Board

\
\
**Wednesday, 3 June 2015:**\
\
Logs:\

-   14:50 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-03/gluster-meeting.2015-06-03-12.01.html>
-   14:50 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-03/gluster-meeting.2015-06-03-12.01.txt>
-   14:50 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-06-03/gluster-meeting.2015-06-03-12.01.log.html>

\
Action Items from last week:\

-   JustinClift will have something to say about the Gluster Forge v2 on
    the June 10 meeting
-   tigert to announce new Gluster website layout demo to the mailing
    lists (or drop from the agenda)
-   hchiramm\_ will send an email about the new documentation workflow
    to the lists TODAY (May 27) - Done
-   hchiramm\_ will also include a note about the status and feature of
    the wiki - Done
-   atinmu will think about an automated regression test for bug 1223213
-   ndevos moves all glusterfs-3.7.1 blockers to 3.7.2 so that the
    intended bugs for 3.7.2 are still on track - Done
-   tigert will send an email to the lists on how to contribute to the
    new gluster.org site - to be dropped
-   hchiramm\_ will send out a call (email and blog?) for volunteers for
    helping with the packaging

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.2>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.2&hide_resolved=1>
-   Target release for 3.7.2: week of June 10

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.4&hide_resolved=1>
-   Target next release:
    -   glusterfs-3.6.4beta2 is targetted for the end of next week
        (June 5)

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.5>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.5>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Target next release: TBD

\
Gluster 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Open Floor / Bring Your Own Topic\

-   ... add your topic here

\
\
2015-05-27\
\
Logs:\

-   15:04 &lt; zodbot&gt; Meeting ended Wed May 27 13:04:56 2015 UTC.
    Information about MeetBot at <http://wiki.debian.org/MeetBot> .
-   15:04 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-05-27/gluster-meeting.2015-05-27-12.01.html>
-   15:04 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-05-27/gluster-meeting.2015-05-27-12.01.txt>
-   15:04 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-05-27/gluster-meeting.2015-05-27-12.01.log.html>

\
Action items from last meeting:\

-   raghu to release 3.6.4beta1 by the end of next week
    -   In progress
-   JustinClift to have basic forge v2 operational before he leaves
    -   In progress.  Slowly.
-   tigert to announce new Gluster website layout demo to the mailing
    lists
-   tigert will announce planet.gluster.org and include the rss urls too
-   hchiramm\_\_ to provide an update on new documentation workflow in
    the mailing lists

\
\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.1>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.1&hide_resolved=1>
-   Target release: TBD

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   3.6.3 is released
    -   Next Release - 3.6.4

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   waiting for RPMs before announcing 3.5.4beta1
    -   3.5.4beta1 is almost available.  ETA for beginning of next week
-   3.5.4 will be included in Fedora 20+21

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   jdarcy will post a GlusterFS 4.0 update to the list(s)

\
Other Topics\

-   <https://glusternew-tigert.rhcloud.com>
    -   To be discussed on-list
-   Testing - can we include quick tests that stress Gluster by using
    multiple threads, clients, doing simple things?
-   need a replacement person to build release RPMs.
    (replacing Lalatendu)
-   any status on CentOS Storage SIG? And RPMs and repos therein?
-   any status on 3.6.3 and 3.7.0 in Ubuntu Launchpad PPA?
-   clarify which Linux distros and architectures have packages
    available:
    -   In Fedora, via dnf or yum
        -   Fedora Rawhide (f23), 3.7.x, all supported
            architectures (i.e. x86\_64, i686, armv7hl)
        -   Fedora 22, 3.6.x, all supported architectures
        -   Fedora 20, 21, 3.5.x, all supported architectures
    -   In RHEL, CentOS, via yum
        -   RHS client-side
    -   In EPEL
        -   nothing
    -   On download.gluster.org (many are built as time permits)
        -   Fedora, f20-f23, 3.5.x, 3.6.x, 3.7.x, all Fedora supported
            architectures
        -   EL5 (RHEL, CentOS, etc.), 3.5.x, 3.6.x, all Fedora supported
            architectures
        -   EL6, EL7, 3.5.x, 3.6.x, 3.7.x, all Fedora supported
            architectures
        -   Debian 7 (Wheezy), 3.5.x, 3.6.x;  x86\_64
        -   Debian 8 (Jessie), 3.5.x, 3.6.x, 3.7.x; x86\_64
        -   Debian 9 (Stretch), 3.7.x; x86\_64
        -   Ubuntu, see Ubuntu Launchpad PPA
        -   SLES11sp3, 3.5.x, 3.6.x; x86\_64. As time permits
        -   OpenSuSE13.2, 3.5.x, 3.6.x, 3.7.x; x86\_64, As time permits
        -   SLES12, WIP
        -   Pidora 20, 3.6.x, As time permits. Should be EOL, Pidora
            seems to be dead.
        -   Raspbian 7 (Wheezy), 3.5.x, 3.6.x. N.B. is EOL, no more
            Raspbian 7 packages.
        -   Raspbian 8 (Jessie), As time permits
    -   Ubuntu Launchpad PPA
        -   ???
    -   CentOS Storage SIG
        -   ???

\
\
2015-05-20\
\
Logs:\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-05-20/gluster-meeting.2015-05-20-12.04.html>

\
Action items from last meeting:\

-   raghu to create new 3.6.4 tracker bug today
    -   Done
-   raghu to release 3.6.4beta1 by the end of next week
    -   In progress
-   ndevos to do release announcement for 3.5.4beta1 when the packages
    are ready
    -   Done
-   JustinClift to have basic forge v2 operational by Gluster Summit
-   JustinClift to prod the alternate weekly meeting times discussion
    back to life
-   tigert to announce new Gluster website layout demo to the mailing
    lists
-   tigert will announce planet.gluster.org and include the rss urls too

\
\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.1>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.1&hide_resolved=1>
-   Target release: TBD

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   3.6.3 is released
    -   Next Release - 3.6.4

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   waiting for RPMs before announcing 3.5.4beta1
    -   3.5.4beta1 is almost available.  ETA for beginning of next week
-   3.5.4 will be included in Fedora 20+21

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   jdarcy will post a GlusterFS 4.0 update to the list(s)

\
Other Topics\

-   <https://glusternew-tigert.rhcloud.com>
    -   To be discussed on-list
-   Testing - can we include quick tests that stress Gluster by using
    multiple threads, clients, doing simple things?

\
2015-05-06\
\
Logs:\

-   <https://meetbot.fedoraproject.org/gluster-meeting/2015-05-06/gluster-meeting.2015-05-06-12.01.html>

\
Action items from last meeting:\

-   hagarth to release 3.7.0beta1 this week
    -   We should announce a test day for it right after that
    -   Done
-   raghu to create new 3.6.4 tracker bug today
    -   In progress
-   raghu to release 3.6.4beta1 by the end of next week
    -   In progress
-   ndevos to do release announcement for 3.5.4beta1 when the packages
    are ready
    -   Still pending on the readiness of the packages
-   overclk will review the Overlay feature page by next meeting or
    Gluster Summit
-   JustinClift to have basic forge v2 operational by Gluster Summit
-   JustinClift to prod the alternate weekly meeting times discussion
    back to life
-   JustinClift to reach out to likely testers when 3.7.0beta1 RPMs are
    available
-   jdarcy will post a GlusterFS 4.0 update to the list(s)
-   tigert to announce new Gluster website layout demo to the mailing
    lists
-   spot to bring up the Branding? question for it in response

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.0>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.0&hide_resolved=1>
-   Planning page:
    <https://www.gluster.org/community/documentation/index.php/Planning37>
-   Target release: ? 7th May
    -   v3.7.0beta1 tarball announced last week
    -   RPM's released for beta1
    -   Release Notes WIP
    -   Blog posts?
    -   Spurious failure list:
        <https://public.pad.fsfe.org/p/gluster-spurious-failures>

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   3.6.3 is released
    -   Next Release - 3.6.4
    -   raghu will create a 3.6.4 tracker bug today, and will generate a
        3.6.4beta1 by the end of next week

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   waiting for RPMs before announcing 3.5.4beta1
    -   3.5.4beta1 is almost available.  ETA for beginning of next week
-   3.5.4 will be included in Fedora 20+21

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   jdarcy will post a GlusterFS 4.0 update to the list(s)

\
Other Topics\

-   Infra issues (gerrit etc.)
-   Doc update
-   Summit agenda
-   vdsm-3.6 and glusterfs-3.7
    -   vdsm team needs (wants) 3.7 sooner rather than later; should we
        put 3.7.0beta1 in rawhide now?
    -   what about Fedora 22, which is (still) only in beta?
-   <https://glusternew-tigert.rhcloud.com>
    -   To be discussed on-list
-   Testing - can we include quick tests that stress Gluster by using
    multiple threads, clients, doing simple things?

\
\
2015-04-29\
\
Logs:\

-   <https://meetbot.fedoraproject.org/gluster-meeting/2015-04-29/gluster-meeting.2015-04-29-12.01.html>

\
Action items from last meeting:\

-   overclk will review the Overlay feature page by next meeting :)
    -   In progress
-   jdarcy to backport <http://review.gluster.org/#/c/10322/> to
    release-3.7 branch
    -   Done: <http://review.gluster.org/#/c/10351/>
-   jdarcy will nag people for reviews on his backports
    -   In progress
-   atinmu to raise the 2nd failures on NetBSD not helping much, on
    gluster-devel mailing list
    -   Done
-   JustinClift to get basic forge v2 operational by next meeting
    -   Working on it.  Still not close. :(
-   hagarth to release 3.7.0beta1 this week
    -   We should announce a test day for it right after that
    -   Done
-   raghu to create new 3.6.4 tracker bug today
    -   In progress
-   raghu to release 3.6.4beta1 by the end of next week
    -   In progress
-   ndevos to do release announcement for 3.5.4beta1 when the packages
    are ready
    -   Still pending on the readiness of the packages
-   JustinClift to email gluster-users/devel/board with proposal for
    alternating meeting times
    -   Done:
        <https://www.gluster.org/pipermail/gluster-devel/2015-April/044635.html>

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.0>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.0&hide_resolved=1>
-   Planning page:
    <https://www.gluster.org/community/documentation/index.php/Planning37>
-   Target release: ? 6th May
    -   v3.7.0beta1 tarball announced today
    -   RPM's expected ?
    -   Spurious failure list:
        <https://public.pad.fsfe.org/p/gluster-spurious-failures>
-   We haven't had a test day yet have we?
    -   Let's get one done on (say) 29th April?

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   3.6.3 is released
    -   Next Release - 3.6.4
    -   raghu will create a 3.6.4 tracker bug today, and will generate a
        3.6.4beta1 by the end of next week

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   waiting for RPMs before announcing 3.5.4beta1
    -   3.5.4beta1 is almost available.  ETA for beginning of next week
-   3.5.4 will be included in Fedora 20+21

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   jdarcy will post a GlusterFS 4.0 update to the list(s)

\
Other Topics\

-   vdsm-3.6 and glusterfs-3.7
    -   vdsm team needs (wants) 3.7 sooner rather than later; should we
        put 3.7.0beta1 in rawhide now?
    -   what about Fedora 22, which is (still) only in beta?
-   <https://glusternew-tigert.rhcloud.com>
    -   To be discussed on-list

\
\
2015-04-22\
\
Logs:\

-   <https://meetbot.fedoraproject.org/gluster-meeting/2015-04-22/gluster-meeting.2015-04-22-12.01.html>

\
Action items from last meeting:\

-   jdarcy should probably still write the segfault identifier
    -   JustinClift has seen jdarcy writing patches for segfaults, so
        guesses this was done?
    -   Nope.  Not sure we need it any more, so dropping this AI
        for now.
-   overclk will get details of the overlay xlator from hagarth
    -   <https://www.gluster.org/community/documentation/index.php/Features/Overlay>
-   jdarcy to backport <http://review.gluster.org/#/c/10157/> to
    release-3.7
    -   Created here: <http://review.gluster.org/#/c/10255/>
    -   Needs code reviewers
-   hagarth to help raghu with merging fixes for build failures
    -   Done
-   jdarcy to hold meeting on 17 April
    -   Done:
        <https://meetbot.fedoraproject.org/gluster-meeting/2015-04-17/gluster-meeting.2015-04-17-12.05.html>
-   spot to announce summit
    -   Unofficially done.  Official announcement will be \~end of this
        month
-   JustinClift to get basic forge v2 operational by 15 April
    -   Missed that target by a bit.  Will get it happening after Gerrit
        is working ok again.
    -   Hopefully this means by next meeting. :)

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.0>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.0&hide_resolved=1>
-   Planning page:
    <https://www.gluster.org/community/documentation/index.php/Planning37>
-   Target release: ? 6th May
    -   Spurious failure list:
        <https://public.pad.fsfe.org/p/gluster-spurious-failures>
-   We haven't had a test day yet have we?
    -   Let's get one done on (say) 29th April?

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.3
    -   Schedule: release 3.6.3 is likely today or by end of day
        tomorrow
    -   raghu will create a 3.6.4 tracker bug today, and will generate a
        3.6.4beta1 by the end of next week

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   More patches merged, plan for a beta later this week
-   waiting for RPMs before announcing 3.5.4beta1

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   \#action meeting on 17 April

\
Other agenda items:\
\

-   Consider alternating time zones
    -   There are members of the other hemisphere that would like to be
        active in the community but cannot attend meetings at this hour.
        I propose alternating meetings by 12 hours, 0:00 and 12:00
        **UTC**.
        -   Decent idea.  Who's the suggestion author? :)
            -   We'll raise this on the mailing lists and see what the
                general response to the concept is like and decide from
                there

\
\
15th April 2015\
\
Logs\

-   <https://meetbot.fedoraproject.org/gluster-meeting/2015-04-15/gluster-meeting.2015-04-15-12.01.html>

\
Action items from last meeting\

-   Pranith should report progress on the oVirt Hyperconvergence feature
    page
    -   No progress info for several weeks.  Lets drop this.
-   ~~JustinClift will send telmich an email (or find the one he sent)~~
    -   Done.  No response. :(
-   hagarth should pass more details about the overlay xlator on to
    someone attending the meeting
    -   overclk is interested in this
    -   \#action overclk will get info about the overlay xlator from
        hagarth
    -   jdarcy will briefly look into writing a script to match the
        known segfault issue
    -   Is this: <http://review.gluster.org/#/c/10157/> ?
    -   no, that's what he did instead \#action jdarcy to write the real
        thing
-   jdarcy will create the glusterfs-4.0.0 tracker bug and sets the
    Alias field to glusterfs-4.0.0
    -   Partially done
        -   <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
            is there
        -   <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0.0>
            is not
    -   \#action jdarcy to finish this up

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.0>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.0&hide_resolved=1>
-   Target release: ?
    -   Spurious failure list:
        <https://public.pad.fsfe.org/p/gluster-spurious-failures>
-   \#action jdarcy to backport  <http://review.gluster.org/#/c/10157/>
    to release-3.7
-    <http://review.gluster.org/#/c/10157/> merged on master

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.3
    -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
        Jenkins regression test issues and el5 distro breakage
    -   beta2 released 04/01
-   build failures are impeding progress on 3.6.3GA.  \#action hagarth
    to help out
-   \#info 3.6.3 GA on 16 April

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   More patches merged, plan for a beta later this week
-   waiting for RPMs before announcing 3.5.3beta1

\
GlusterFS 4.0\

-   Tracker:
    <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>
-   \#action meeting on 17 April

\
\
Other items\

-   Gluster Summit:
    <http://www.gluster.org/community/documentation/index.php/GlusterSummit2015>
    -   \#action spot to announce
-   Gluster Forge v2 - Code being worked on here:
    <https://github.com/gluster/forge>
    -   JustinClift is working on it
    -   \#action JustinClift to get forge v2 operational by 15 April
        (Gloogle OpenID expires on 20 April)
-   Planet Gluster - Code being worked on here:
    <https://github.com/gluster/planet-gluster>
    -   demo at <http://209.132.178.43/>
    -   kudos to tigert
-   Gerrit update status - JustinClift has been trying out various
    versios of Gerrit.
    -   Latest release version (2.10.2) isn't good enough, as the devs
        found bugs post release.  No longer considered stable.
    -   Trying 2.11-rc2 atm.  Seems better. ;)
        -   Still haven't gotten it happy with our main glusterfs repo
            though.  Working on it still.
    -   JustinClift still needs to get the GitHub integration plugin
        working
    -   JustinClift would like to get the Google OAuth plugin working
        soon too.  Google's OpenID support ceases in 5 days after all.

\
\
8th April 2015\
\
Action items from last meeting\

-   tigert to continue investigating the blog post duplication
    -   \
-   hchiramm will share the o**utc**ome of the non-mailinglist packagng
    discussions on the mailinglist (including the Board)
    -   TBD
-   Pranith will complete the feature page for (k)vm hyperconvergence
    -   <http://www.gluster.org/community/documentation/index.php/Features/Ovirt_Hyperconvergence>
    -   from the oVirt side:
        <http://www.ovirt.org/Features/GlusterFS-Hyperconvergence>
-   spot to reach out to community about website messaging (slogan)
    -   \
-   hagarth to carry forward discussion on automated builds for various
    platforms in gluster-infra ML
    -   \
-   telmich will send an email to the gluster-users list about Gluster
    support in QEMU on Debian/Ubuntu
    -   \
-   hagarth will post more details about an overlay xlator
    (container targetted) when he has a bit more clarity (and post
    his hacks)
    -   \
-   firemanxbr to submit a patch for 3.6.3, change IP addr.
    -   \
-   jdarcy to schedule a 4.0 catch up meeting next week
    -   \
-   kshlm to propose gluster winter of code ideas on blog/mailing lists.
    -   \

\
GlusterFS 3.7\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.0>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.0&hide_resolved=1>
-   Target release: ?
    -   Spurious failure list:
        <https://public.pad.fsfe.org/p/gluster-spurious-failures>

\
GlusterFS 3.6\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
-   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.3
    -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
        Jenkins regression test issues and el5 distro breakage
    -   beta2 released 04/01

\
GlusterFS 3.5\

-   Tracker:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
-   Open BZ's:
    <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
-   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
-   Schedule: 3.5 beta/update somewhere next week ~~(week of 20 Feb)~~ -
    delayed due to Jenkins issues and el5 distro breakage
-   More patches merged, plan for a beta later this week

\
GlusterFS 3.4\

-   3.4.7 released today:
    <https://www.gluster.org/pipermail/gluster-users/2015-April/021433.html>

\
GlusterFS 4.0\

-   Tracker needs creating:
    <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-4.0.0>
    -   Who's able to do that
        -   jdarcy:
            <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0>

\
Other items\

-   \

\
Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-04-08/gluster-meeting.2015-04-08-12.01.html>\
Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-04-08/gluster-meeting.2015-04-08-12.01.txt>\
Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-04-08/gluster-meeting.2015-04-08-12.01.log.html>\
\
\
1 April 2015\
\
Meeting Agenda\

-   logs: <http://meetbot.fedoraproject.org/gluster-meeting/2015-04-01>

\

-   Roll call
    -   hagarth

\
\
Action items from the last meeting(s)\

-   tigert to continue investigating the blog post duplication
    -   not resolved, uncertain as to cause
    -   could look into replacing the wordpress plugin with a new setup
-   hchiramm will share the outcome of the non-mailinglist packagng
    discussions on the mailinglist (including the Board)
    -   TBD
-   hagarth will complete the feature page for (k)vm hyperconvergence
    -   <http://www.gluster.org/community/documentation/index.php/Features/Ovirt_Hyperconvergence>
    -   Task given to PranithK instead, no update
-   spot to reach out to community about website messaging
-   hagarth to carry forward discussion on automated builds for various
    platforms in gluster-infra ML
    -   TBD, still TBD, still TBD
-   telmich will send an email to the gluster-users list about Gluster
    support in QEMU on Debian/Ubuntu
    -   Hasn't happened, and JustinClift doesn't know contact details
        for telmich.  Dropping this item for now
    -   <http://www.nico.schottelius.org/about/> &lt; this is the guy
        apparently
-   hagarth will post more details about an overlay xlator
    (container targetted) when he has a bit more clarity (and post
    his hacks)
    -   Moving to next week, no status
-   firemanxbr to submit a patch for 3.6.3, change IP addr.
    -   Still in progress, delayed due to Jenkins regression test issues
        and el5 distro breakage
-    jimjag will continue engaging with the board
    -   Being worked on. need email list, planning to org a f2f before
        the May timeframe
        -   Email list has been given
-   ndevos to poll the community about continued el5 support
    -   Done
-   hchiramm to send out a note on gluster-devel about features still
    needing documentation in 3.7.
    -   Done
-   jdarcy to schedule a 4.0 catch up meeting next week
-   hagarth and JustinClift to send a list of spurious failures
    to gluster-devel.
    -   Done
-   kshlm to propose gluster winter of code ideas on blog/mailing lists.

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
            Jenkins regression test issues and el5 distro breakage
        -   beta2 released 04/01
    -   Other?
        -   \

\

-   Gluster 3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week ~~(week of
        20 Feb)~~ - delayed due to Jenkins issues and el5 distro
        breakage
    -   More patches merged, plan for a beta later this week

\

-   Gluster 3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule:
        -   3.4.7beta2 is released. beta1 did not build with gcc-5
            (fedora 22 has gcc-5)
        -   RPMs available at
            <http://download.gluster.org/pub/gluster/glusterfs/qa-releases/3.4.7beta2/>
        -   testing?
        -   GA? Before March 31?

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>
        -   results of the meeting from 26 Feb?

\

-   Other Agenda items
    -   docs
    -   Awesum Web Presence
    -   Gluster Summit Barcelona, second week in May
    -   Gluster ~~Summer~~  Winter of Code
    -   Static Analysis results

\
\
25 March 2015\
\
Meeting Agenda\

-   logs: <http://meetbot.fedoraproject.org/gluster-meeting/2015-03-25/>

\

-   Roll call
    -   hagarth
    -   kkeithley
    -   tigert

\
\
Action items from the last meeting(s)\

-   tigert to continue investigating the blog post duplication
    -   not resolved, uncertain as to cause
    -   could look into replacing the wordpress plugin with a new setup
-   hchiramm will share the o**utc**ome of the non-mailinglist packagng
    discussions on the mailinglist (including the Board)
    -   Still working on this
-   hagarth will complete the feature page for (k)vm hyperconvergence
    -   <http://www.gluster.org/community/documentation/index.php/Features/Ovirt_Hyperconvergence>
    -   Task given to PranithK instead, no update
-   spot to reach out to community about website messaging
    -   jimjag will follow up with spot
    -   spot traveling, no update, meeting with JustinClift later today
-   hagarth to carry forward discussion on automated builds for various
    platforms in gluster-infra ML
    -   TBD, still TBD
-   ndevos should send out a reminder about Maintainer responsibilities
    to the -devel list
    -   <http://thread.gmane.org/gmane.comp.file-systems.gluster.devel/9971>
-   telmich will send an email to the gluster-users list about Gluster
    support in QEMU on Debian/Ubuntu
    -   Hasn't happened, and JustinClift doesn't know contact details
        for telmich.  Dropping this item for now
    -   <http://www.nico.schottelius.org/about/> &lt; this is the guy
        apparently
-   JustinClift to get JimJag the info he needs for progressing the
    board engagement
    -   JohnMark stepped up to do this.
    -   Being worked on. need email list, planning to org a f2f before
        the May timeframe
-   hagarth will post more details about an overlay xlator
    (container targetted) when he has a bit more clarity (and post
    his hacks)
    -   Moving to next week, no status
-   firemanxbr to submit a patch for 3.6.3, change IP addr.
    -   Still in progress, delayed due to Jenkins regression test issues
        and el5 distro breakage
-   tigert will share practical plans for ReVamping the AweSUM next
    GlusterFS Web Presence
    -   Today, need more input, feedback
-   dlambrig to contact other devs about the spurious failures
    -   JustinClift to follow up with dlambrig about this, no status

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
            Jenkins regression test issues and el5 distro breakage
        -   beta2 by EOW
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week ~~(week of
        20 Feb)~~ - delayed due to Jenkins issues and el5 distro
        breakage
    -   More patches merged, plan for a beta later this week

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule:
        -   3.4.7beta2 is released. beta1 did not build with gcc-5
            (fedora 22 has gcc-5)
        -   RPMs available at
            <http://download.gluster.org/pub/gluster/glusterfs/qa-releases/3.4.7beta2/>
        -   testing?
        -   GA? Before March 31?

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>
        -   results of the meeting from 26 Feb?

\

-   Other Agenda items
    -   Fix regression tests with spurious failures
    -   docs
    -   Awesum Web Presence
    -   Gluster Summit Barcelona, second week in May
    -   Gluster ~~Summer~~  Winter of Code

\
\
\
\
18 March 2015\
\
Meeting Agenda\
\

-   Roll call

\
\
Action items from the last meeting(s)\

-   tigert to continue investigating the blog post duplication
    -   not resolved, uncertain as to cause
-   hchiramm will share the outcome of the non-mailinglist packagng
    discussions on the mailinglist (including the Board)
    -   Still working on this
-   hagarth will complete the feature page for (k)vm hyperconvergence
    -   <http://www.gluster.org/community/documentation/index.php/Features/Ovirt_Hyperconvergence>
    -   Task given to PranithK instead, no update
-   spot to reach out to community about website messaging
    -   jimjag will follow up with spot
    -   spot traveling, no update, meeting with JustinClift later today
-   hagarth to carry forward discussion on automated builds for various
    platforms in gluster-infra ML
    -   TBD, still TBD
-   ndevos should send out a reminder about Maintainer responsibilities
    to the -devel list
    -   hchiramm will do this instead - TBD - or ndevos later today
-   telmich will send an email to the gluster-users list about Gluster
    support in QEMU on Debian/Ubuntu
    -   Hasn't happened, and JustinClift doesn't know contact details
        for telmich.  Dropping this item for now
    -   <http://www.nico.schottelius.org/about/> &lt; this is the guy
        apparently
-   JustinClift to get JimJag the info he needs for progressing the
    board engagement
    -   JohnMark stepped up to do this.
    -   Being worked on. need email list, planning to org a f2f before
        the May timeframe
-   hagarth will post more details about an overlay xlator
    (container targetted) when he has a bit more clarity (and post
    his hacks)
    -   Moving to next week, no status
-   firemanxbr to submit a patch for 3.6.3, change IP addr.
    -   Still in progress, delayed due to Jenkins regression test issues
        and el5 distro breakage
-   jdarcy to write blog post today about initial server-side-AFR
    results - including Digital Ocean stuff
    -   Completed:
        <http://pl.atyp.us/2015-03-life-on-the-server-side.html>
    -   and posted the patch
-   tigert will share practical plans for ReVamping the Mutha F\*\*kn
    Stonkin AweSUM next GlusterFS Web Presence
    -   Today, need more input, feedback
-   dlambrig to contact other devs about the spurious failures
    -   JustinClift to follow up with dlambrig about this, no status

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
            Jenkins regression test issues and el5 distro breakage
        -   beta2 by EOW
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week ~~(week of
        20 Feb)~~ - delayed due to Jenkins issues and el5 distro
        breakage
    -   More patches merged, plan for a beta later this week

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule:
        -   3.4.7beta2 is released. beta1 did not build with gcc-5
            (fedora 22 has gcc-5)
        -   RPMs available at
            <http://download.gluster.org/pub/gluster/glusterfs/qa-releases/3.4.7beta2/>
        -   testing?
        -   GA? Before March 31?

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>
        -   results of the meeting from 26 Feb?

\

-   Other Agenda items
    -   Fix regression tests with spurious failures
    -   docs
    -   Awesum Web Presence
    -   Gluster Summit Barcelone, second week in May

\
\
\
\
\
11 March 2015\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-03-11/gluster-meeting.2015-03-11-12.01.html>

\
Meeting Agenda\
\

-   Roll call

\
\
Action items from the last meeting(s)\

-   tigert to continue investigating the blog post duplication
    -   Still working on this
-   hchiramm will share the o**utc**ome of the non-mailinglist packagng
    discussions on the mailinglist (including the Board)
    -   Still working on this
-   hagarth will complete the feature page for (k)vm hyperconvergence
    -   <http://www.gluster.org/community/documentation/index.php/Features/Ovirt_Hyperconvergence>
    -   Task given to PranithK instead
-   spot to reach out to community about website messaging
    -   jimjag will follow up with spot
-   hagarth to carry forward discussion on automated builds for various
    platforms in gluster-infra ML
    -   TBD
-   ndevos should send out a reminder about Maintainer responsibilities
    to the -devel list
    -   hchiramm will do this instead
-   telmich will send an email to the gluster-users list about Gluster
    support in QEMU on Debian/Ubuntu
    -   Hasn't happened, and JustinClift doesn't know contact details
        for telmich.  Dropping this item for now
    -   <http://www.nico.schottelius.org/about/> &lt; this is the guy
        apparently
-   JustinClift to get JimJag the info he needs for progressing the
    board engagement
    -   JohnMark stepped up to do this.
    -   Being worked on.
-   hagarth will post more details about an overlay xlator
    (container targetted) when he has a bit more clarity (and post
    his hacks)
    -   Moving to next week
-   firemanxbr to submit a patch for 3.6.3
    -   Still in progress
-   jdarcy to write blog post today about initial server-side-AFR
    results - including Digital Ocean stuff
    -   Completed:
        <http://pl.atyp.us/2015-03-life-on-the-server-side.html>
-   tigert will share practical plans for ReVamping the Mutha F\*\*kn
    Stonkin AweSUM next GlusterFS Web Presence
    -   Today
-   dlambrig to contact other devs about the spurious failures
    -   JustinClift to follow up with dlambrig about this

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
            Jenkins regression test issues and el5 distro breakage
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week ~~(week of
        20 Feb)~~ - delayed due to Jenkins issues and el5 distro
        breakage
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule:
        -   3.4.7beta1 is released
        -   Lala is firing scratch builds

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>
        -   results of the meeting from 26 Feb?

\

-   Other Agenda items
    -   \

\
\
\
**4 March 2015**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-03-04/gluster-meeting.2015-03-04-12.00.html>
-   ...paste zodbot \#endmeeting links here and post them to
    gluster-users@, gluster-devel@ and board@

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name

\

-   Action Items from the last meeting(s)
    -   hchiramm and spot will check the blog duplication backend
        -   tigert is looking into it
    -   hchiramm will share the outcome of the non-mailinglist packagng
        discussions on the mailinglist (including the Board)
        -   In progress.  Waiting for downstream RH result first...
    -   hagarth will update the feature page for (k)vm hyperconvergence
        -   include a link to Fredericos slides from
            <https://fosdem.org/2015/schedule/event/hyperconvergence/>
            in the feature page
        -   WIP:
            <http://www.gluster.org/community/documentation/index.php/Features/Ovirt_Hyperconvergence>
        -   In progress
    -   spot to reach out to community about website messaging
        -   TBD
    -   hagarth to carry forward discussion on automated builds for
        various platforms in gluster-infra ML
        -   TBD
    -   ndevos should send out a reminder about Maintainer
        responsibilities to the -devel list
        -   Still TBD
    -   telmich will send an email to the gluster-users list about
        Gluster support in QEMU on Debian/Ubuntu
        -   TBD
    -   ~~jimjag~~ JustinClift to engage the board, asking for their
        direction and input for both 3.7, and 4.0 releases
        -   After discussion with JimJag and Spot, JimJag is already
            progressing this
    -   hagarth will post more details about an overlay xlator
        (container targetted) when he has a bit more clarity (and post
        his hacks)
        -   TBD

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
            Jenkins regression test issues and el5 distro breakage
        -   raghu suggests we wait another week to see how things go,
            and decide on eta at next meeting
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week ~~(week of
        20 Feb)~~ - delayed due to Jenkins issues and el5 distro
        breakage
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule: 

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
        -   keep support for el5, or drop it? kshlm might maintain
            userspace-rcu for EPEL-5, status?
        -   **Spurious failure report for master branch -       
            2015-03-03**
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>
        -   results of the meeting from 26 Feb?

\

-   Other Agenda items
    -   Upcoming talks at conferences:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   GSOC 2015
        -   Update?
        -   <http://www.gluster.org/pipermail/gluster-devel/2015-January/043608.html>
            <http://www.gluster.org/pipermail/gluster-devel/2015-February/043727.html>

\

-   Website practical plans
    -   tigert will share an update about this

\

-   ... \[add your additional items here\]

\
\
\
**25 February 2015**\
\
Meeting Log\

-   ...paste zodbot \#endmeeting links here and post them to
    gluster-users@, gluster-devel@ and board@
-   14:05 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-02-25/gluster-meeting.2015-02-25-12.01.html>
-   14:05 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-02-25/gluster-meeting.2015-02-25-12.01.txt>
-   14:05 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-02-25/gluster-meeting.2015-02-25-12.01.log.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name

\

-   Action  Items
    -   Last meeting
        -   **\[done\]** ndevos should publish an article on his blog
            -   <http://blog.nixpanic.net/2015/02/add-to-agenda-bitrot-hangout.html>
        -   hchiramm will try to fix the duplicate syndication of posts
            from ndevos
        -   hchiramm will share the o**utc**ome of the non-mailinglist
            packagng discussions on the mailinglist (including
            the Board)
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   include a link to Fredericos slides from
                <https://fosdem.org/2015/schedule/event/hyperconvergence/>
                in the feature page
        -   **\[done\]** ndevos will contact spot about open standing
            action items on the weekly agenda
        -   spot to reach out to community about website messaging
        -   hagarth to carry forward discussion on automated builds for
            various platforms in gluster-infra ML
        -   ndevos should send out a reminder about Maintainer
            responsibilities to the -devel list
        -   telmich will send an email to the gluster-users list about
            Gluster support in QEMU on Debian/Ubuntu
        -   jimjag to engage the board, asking for their direction and
            input for both 3.7, and 4.0 releases

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 ~~before Feb 20~~ - delayed due to
            Jenkins regression test issues
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week ~~(week of
        20 Feb)~~ - delayed due to Jenkins issues
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule: 

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
        -   keep support for el5, or drop it?
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>
        -   Meeting tomorrow 11:00 UTC:
            <http://www.gluster.org/pipermail/gluster-devel/2015-February/043960.html>

\

-   Other Agenda items
    -   Upcoming talks at conferences:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   GSOC 2015

\

-   Update?
-   <http://www.gluster.org/pipermail/gluster-devel/2015-January/043608.html>
    <http://www.gluster.org/pipermail/gluster-devel/2015-February/043727.html>

\

-   Website practical plans \[tigert\]
    -   Mail thread for reference:
        <http://www.gluster.org/pipermail/gluster-infra/2015-February/000772.html>
-   ... \[add your additional items here\]

\
\
**18 February 2015**\
\
Meeting Log\

-   14:07 &lt; zodbot&gt; Minutes:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-02-18/gluster-meeting.2015-02-18-12.03.html>
-   14:07 &lt; zodbot&gt; Minutes (text):
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-02-18/gluster-meeting.2015-02-18-12.03.txt>
-   14:07 &lt; zodbot&gt; Log:
    <http://meetbot.fedoraproject.org/gluster-meeting/2015-02-18/gluster-meeting.2015-02-18-12.03.log.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name

\

-   Action  Items
    -   Last meeting
        -   ndevos should publish an article on his blog
        -   hchiramm will try to fix the duplicate syndication of posts
            from ndevos
            -   TBD (waiting on post rom ndevos)
        -   hchiramm will share the outcome of the non-mailinglist
            packagng discussions on the mailinglist (including
            the Board)
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   include a link to Fredericos slides from
                <https://fosdem.org/2015/schedule/event/hyperconvergence/>
                in the feature page
        -   spot to reach out to community about website messaging
        -   hagarth to carry forward discussion on automated builds for
            various platforms in gluster-infra ML
        -   ndevos should send out a reminder about Maintainer
            responsibilities to the -devel list
        -   telmich will send an email to the gluster-users list about
            Gluster support in QEMU on Debian/Ubuntu
        -   jimjag to engage the board, asking for their direction and
            input for both 3.7, and 4.0 releases

\
\

-   Gluster 3.6
    -   AI: raghu\` will send a notification about 3.6.3beta1 to the
        mailinglists
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: release 3.6.3 before Feb 20
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 3.5 beta/update somewhere next week (week of 20 Feb)
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule: 

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>

\

-   Other Agenda items
    -   Upcoming talks at conferences:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   GSOC 2015
        -   Update?
        -   <http://www.gluster.org/pipermail/gluster-devel/2015-January/043608.html>
            <http://www.gluster.org/pipermail/gluster-devel/2015-February/043727.html>
    -   ... \[add your additional items here\]

\
\
**11 February 2015**\
\
Meeting Log\

-   Paste from fedorabot
-   email them to gluster-users@gluster.org, gluster-devel@gluster.org
    and board@gluster.org

14:14 &lt; zodbot&gt; Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-02-11/gluster-meeting.2015-02-11-12.01.html>\
14:14 &lt; zodbot&gt; Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-02-11/gluster-meeting.2015-02-11-12.01.txt>\
14:14 &lt; zodbot&gt; Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-02-11/gluster-meeting.2015-02-11-12.01.log.html>\
\
\
\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name

\

-   Action  Items
    -   Last meeting
        -   ndevos should publish an article on his blog
            -   TBD
        -   hchiramm will try to fix the duplicate syndication of posts
            from ndevos
            -   TBD (waiting on post rom ndevos)
        -   hchiramm will start a discussion on the mailinglist about
            the RHEL/Community packaging issues and solutions \[In
            progress\]
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   include a link to Fredericos slides from
                <https://fosdem.org/2015/schedule/event/hyperconvergence/>
                in the feature page
        -   spot to investigate repetitive posts on social networking
            sites
        -   spot to reach out to community about website messaging
        -   hagarth to carry forward discussion on automated builds for
            various platforms in gluster-infra ML.

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.6.3&hide_resolved=1>
    -   Target next release ("Early and often" Mantra)
        -   Next Release - 3.6.3
        -   Schedule: 
    -   Other?
        -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule: 
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Schedule: 
    -   in another meeting, still working the memory leak. Otherwise
        no change.

\

-   Gluster next
    -   3.7:
        <http://www.gluster.org/community/documentation/index.php/Planning37>
    -   4.0:
        <http://www.gluster.org/community/documentation/index.php/Planning40>

\

-   Other Agenda items
    -   Maintainer responsibilities
    -   Upcoming talks at conferences:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   GSOC 2015
        -   Update?
        -   <http://www.gluster.org/pipermail/gluster-devel/2015-January/043608.html>
            <http://www.gluster.org/pipermail/gluster-devel/2015-February/043727.html>
    -   Qemu / Clusterfs integration
        -   support exists for a while
        -   most distros do \*NOT\* ship qemu with glusterfs enabled
            (ubuntu, debian tested in current versions)
        -   Plus/Related: Recommendation of version for hosting
            companies
    -   ... \[add your addirional items here\]
    -   The gluster board's input and direction on our features for
        3.7/4.0 would be cool.  Can JimJag engage them for this?

\
\
\
**4 February 2015**\
\
Meeting Log\

-   Paste from fedorabot

14:02 &lt; zodbot&gt; Meeting ended Wed Feb  4 13:02:32 2015 UTC.
Information about MeetBot at <http://wiki.debian.org/MeetBot> .\
14:02 &lt; zodbot&gt; Minutes:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-02-04/gluster-meeting.2015-02-04-12.00.html>\
14:02 &lt; zodbot&gt; Minutes (text):
<http://meetbot.fedoraproject.org/gluster-meeting/2015-02-04/gluster-meeting.2015-02-04-12.00.txt>\
14:02 &lt; zodbot&gt; Log:
<http://meetbot.fedoraproject.org/gluster-meeting/2015-02-04/gluster-meeting.2015-02-04-12.00.log.html>\
\
\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name

\

-   Action  Items
    -   Last meeting
        -   hchiramm will try to fix the duplicate syndication of posts
            from ndevos
            -   TBD
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
            -   No update this week. TBD
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   TBD
        -   spot to investigate repetitive posts on social networking
            sites
        -   spot will send out an email with upcoming Gluster events and
            meetups
        -   spot to reach out to community about website messaging
        -   hagarth to carry forward discussion on automated builds for
            various platforms in gluster-infra ML.
            -   TBD

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.3>
    -   Open BZ's: 
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.3
    -   Schedule - TBD
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD
    -   in another meeting, still working the memory leak. Otherwise
        no change.

\

-   Gluster next
    -   3.7
    -   4.0

\

-   Other Agenda items
    -   Upcoming talks at conferences:
        <https://public.pad.fsfe.org/p/gluster-events>
    -   GSOC 2015 -
        <http://www.gluster.org/pipermail/gluster-devel/2015-January/043608.html>
        <http://www.gluster.org/pipermail/gluster-devel/2015-February/043727.html>
    -   Small file performance
    -   liburcu installation on jenkins slaves

\
\
**28 January 2015**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-01-28/gluster-meeting.2015-01-28-12.02.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   hagarth - Vijay
        -   kkeithley - Kaleb (but on another call, so 10%)
        -   JustinClift - arrived late
        -   purpleidea

\

-   Action  Items
    -   Last meeting
        -   hchiramm will try to fix the duplicate syndication of posts
            from t
            -   TBD
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
            -   No update this week. TBD
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   TBD
        -   hagarth to share results of community survey and solicit
            feature proposals from the community
            -   DONE
        -   spot to investigate repetitive posts on social networking
            sites
        -   spot will send out an email with upcoming Gluster events and
            meetups
        -   raghu to open a 3.6.3 tracker and move dependent bugs from
            the 3.6.2 tracker to that.
            -   <https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-3.6.3&hide_resolved=1>
        -   spot to reach out to community about website messaging
        -   JustinClift to help spot and jdarcy with wp-admin
            -   Admin given to jdarcy.  spot doesn't seem to have an
                account on wp-admin?
        -   hagarth to carry forward discussion on automated builds for
            various platforms in gluster-infra ML.
        -   hagarth to do a sanity check on status of features for 3.7
            in gluster-devel
            -   DONE

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=gluhttp://blog.gluster.org/blog/sterfs-3.6.3>
    -   Open BZ's: 
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.3
    -   Schedule - TBD
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD
    -   in another meeting, still working the memory leak. Otherwise
        no change.

\

-   Gluster next
    -   3.7
    -   4.0

\

-   Other Agenda items
    -   Upcoming talks at conferences
    -   GSOC 2015 -
        <http://www.gluster.org/pipermail/gluster-devel/2015-January/043608.html>
    -   Small file performance

\
**21 January 2015**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2015-01-21/gluster-meeting.2015-01-21-12.01.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   hagarth - Vijay
        -   kkeithley - Kaleb (but on another call, so 10%)

\

-   Agenda  Items
    -   Last meeting
        -   hchiramm will try to fix the duplicate syndication of posts
            from blog.nixpanic.net
            -   TBD
        -   Debloper to write  a blog post about complete website revamp
            -   ETA: next week
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
            -   No update this week. TBD
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   TBD
        -   hagarth to share results of community survey and solicit
            feature proposals from the community
            -   TBD
        -   spot to investigate repetitive posts on social networking
            sites
        -   spot will send out an email with upcoming Gluster events and
            meetups
        -   raghu to open a 3.6.3 tracker and move dependent bugs from
            the 3.6.2 tracker to that.
        -   carry forward discussion on automated builds for various
            platforms in gluster-infra ML.
        -   ndevos to create a feature page for more portable POSIX ACLs
            -   started, still WIP:
                <http://www.gluster.org/community/documentation/index.php/Features/Improved_POSIX_ACLs>

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.2>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.2>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.2
    -   Schedule - GA, week of 1/19
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD
    -   in another meeting, still working the memory leak. Otherwise
        no change.

\

-   Gluster next
    -   3.7
    -   4.0

\

-   Other Agenda items
    -   Unit test / cmockery
    -   Upcoming talks at conferences

\
\
\
\
**14 January 2015**\
\
Meeting Log\

-   ...paste zodbot output from \#endmeeting

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   hagarth - Vijay
        -   ndevos - Niels

\

-   Agenda  Items
    -   Last meeting
        -   hagarth needs to send a cleanup patch for the MAINTAINERS
            file to remove inactive maintainers (add a allumni section?)
            -   DONE
        -   hchiramm will try to fix the duplicate syndication of posts
            from blog.nixpanic.net
            -   TBD
        -   Debloper to write  a blog post about complete website revamp
            -   ETA: next week
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
            -   No update this week. TBD
        -   Working with Tuomas K (IRC: tigert) to create a stopgap
            landing page
            -   Wiring needs to start for temp fix page
        -   tigert to respond to Soumya Deb on gluster-infra
            about website.
            -   DONE
        -   hagarth to contact Rikki Endsley about fixing the twitter
            glusterfs domain squatter problem
            -   DONE
        -   hchiramm\_ to send an email on gluster-infra about gerrit
            upgrade
            -   DONE
        -   ndevos will send an email about bugs that need patches
            (or reviews) for 3.5.x
            -   DONE
        -   ndevos will send out an announcment about the NFS with
            exports+netgroups feature (and lobby for reviews)
            -   DONE
        -   hagarth to open a feature page for (k)vm hyperconvergence
            -   TBD
        -   hagarth to share results of community survey and solicit
            feature proposals from the community
            -   TBD
        -   hagarth to carry forward discussion around backporting
            patches on gluster-devel
            -   DONE
        -   spot to investigate repetitive posts on social networking
            sites
        -   spot will send out an email with upcoming Gluster events and
            meetups

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.2>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.2>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.2
    -   Schedule - GA TBD, most likely in the week of 01/12
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD

\

-   Gluster next
    -   3.7
    -   4.0
    -   Small file performance

\

-   Other Agenda items
    -   Upcoming talks at conferences
    -   \

\
\
\
**7 January 2015**\
\
Meeting Log\

-   ...paste zodbot output from \#endmeeting

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   \

\

-   Agenda  Items
    -   Last meeting
        -   hagarth needs to send a cleanup patch for the MAINTAINERS
            file to remove inactive maintainers (add a allumni section?)
        -   hchiramm will try to fix the duplicate syndication of posts
            from blog.nixpanic.net
        -   Debloper to write  a blog post about complete website revamp
            -   ETA: next week
        -   atinmu will look for someone that can fix the spurious
            fop-sanity test
            -   Not being seen of late, to be dropped from AIs.
        -   JustinClift and misc should post an update or plan about
            upgrading Gerrit
            -   The upgrade itself shouldn't be hard.  We just don't
                have a full backup plan in place yet first, prior to
                doing it.
                -   Backing  up the data dirs and gerrit .jar should do
                    the trick tho, then update  the .jar and restart. 
                    In theory, that should be all that's needed. ;)
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
            -   No update this week. TBD
        -   davemc to add pointer to wiki from site
            -   Working with Tuomas K (IRC: tigert) to create a stopgap
                landing page
                -   Wiring needs to start for temp fix page
        -   hagarth to merge MAINTAINERS file this week
            -   DONE
        -   misc and tigert to fix the "wiki" link on gluster.org to
            redirect to the wiki and not to the blog
        -   jdarcy to schedule small file performance meeting for Dec
            22nd
            -   DONE
        -   kshlm to review into the mgmt\_v3 regression test patch
            -   DONE
        -   JustinClift to update the regression.sh script and capture
            /var/log/messages too
            -   DONE
        -   tigert to respond to Soumya Deb on gluster-infra
            about website.
        -   raghu to send out a mail to communicate 3.6.2 schedule and
            patch deadlines.
            -   DONE
        -   hagarth to contact Rikki Endsley about fixing the twitter
            glusterfs domain squatter problem

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.2>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.2>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.2
    -   Schedule - GA TBD, most likely in the week of 01/12
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD

\

-   Gluster next
    -   3.7
    -   4.0
    -   Small file performance

\

-   Other Agenda items
    -   Patches to release branches.
    -   Duplication of posts on Facebook?
    -   Announcing events: FOSDEM, devconf.cz, ...

\
\
**17 December 2014**\
\
Meeting Log\

-   ...paste zodbot output from \#endmeeting

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   \

\

-   Agenda  Items
    -   Last meeting
        -   hchiramm sends a patch that adds the new
            maintainers/components to the MAINTAINERS file
            -   Done. <http://review.gluster.org/#/c/9266/>
        -   hagarth needs to send a cleanup patch for the MAINTAINERS
            file to remove inactive maintainers (add a allumni section?)
        -   JustinClift to create initial GlusterFS Release Checklist
            page on the wiki
            -   Done
        -   JustinClift fix the "wiki" link on gluster.org to redirect
            to the wiki and not to the blog
            -   tigert and misc are the right people to fix this. 
                Justin is on leave after today.
        -   hchiramm will try to fix the duplicate syndication of posts
            from blog.nixpanic.net
            -   TBD.
        -   Debloper to write  a blog post about complete revamp
            -   hagarth to remind
        -   jdarcy schedules a "small file performance" meeting
        -   davemc to chat semiosis on ubuntu release
            -   done, passed on to kkeithley and partner
        -   kkeithley and partner will keep an eye on getting debian and
            ubuntu packages updated
        -   atinmu continues looking into the mgmt\_v3 regression test
            issue
            -   Done, patch to be merged.
        -   atinmu will look for someone that can fix the spurious
            fop-sanity test
        -   atinmu will contact JustinClift to update the regression.sh
            script and capture /var/log/messages too
            -   Is this still needed?  My impression of the mailing list
                conversation was that it was canned.
        -   raghu\` creates a 3.6.2 beta today (10 december) or
            tomorrow, release follows later this week or early next week
        -   JustinClift and misc should post an update or plan about
            upgrading Gerrit
            -   The upgrade itself shouldn't be hard.  We just don't
                have a full backup plan in place yet first, prior to
                doing it.
                -   Backing up the data dirs and gerrit .jar should do
                    the trick tho, then update the .jar and restart.  In
                    theory, that should be all that's needed. ;)
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
            -   No update this week. TBD
        -   davemc to add pointer to wiki from site
            -   Working with Tuomas K (IRC: tigert) to create a stopgap
                landing page
                -   Wiring needs to start for temp fix page
        -   JustinClift to respond to Soumya Deb on gluster-infra about
            website
            -   This should be tigert instead probably.  Bother of them
                are invested in the GlusterFS website, so
                should co-ordinate.
        -   Discuss stabiity issues and directions

\
\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.2>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.2>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.2
    -   Schedule - GA TBD
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD

\

-   Gluster next
    -   3.7
    -   4.0
    -   Small file performance

\

-   Other Agenda items
    -   Ubuntu issue?
    -   Gerrit upgrade
    -   Duplication of posts on Facebook?
    -   We need someone else to be mailing list admin through to
        mid-jan, as Justin's on leave after today (and will remove
        himself from list-admin in the meantime too :&gt;)
        -   Humble volunteered
    -   Made it easy to add operating-version patches
        to puppet-gluster... When we bump the version, please send me a
        3 line yaml patch, or poke me and I can do it :)
    -   Eg:
        <https://github.com/purpleidea/puppet-gluster/commit/9b5f690da9f6c000325682f5b8e0b8003eeb5219#diff-7cb3f60a533975d869ffd4a772d66cfeR1>
        -   (Will merge to master soon, after some brief testing)

\
\
\
**10 December 2014**\
\
Meeting Log\

-   ...paste zodbot output from \#endmeeting

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   \

\

-   Agenda  Items
    -   Last meeting
        -   davemc to run     a "what should it say?" through users ML 
        -   davemc     Announcement about GlusterFS releases and its
            EOL 
        -   hagarth to update maintainers file
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
        -   JustinClift to create initial GlusterFS Release Checklist
            page on the wiki
            -   <http://www.gluster.org/community/documentation/index.php/GlusterFS_Release_Process>
        -   davemc to add pointer to wiki from site
            -   Working with Tuomas K (IRC: tigert) to create a stopgap
                landing page
                -   Wiring needs to start for temp fix page
        -   JustinClift to respond to Soumya Deb on gluster-infra about
            website
        -   Discuss stabiity issues and directions
        -   hagarth to set up small file performance meeting
        -   davemc to chat semiosis on ubuntu release
        -   follow up on Rackspace regressions

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.2>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.2>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.2
    -   Schedule - GA on 10th December
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   Schedule  - TBD

\

-   Gluster next
    -   BitRot hangout done yesterday
    -   Features for 3.7
    -   Small file performance

\

-   Other Agenda items
    -   Ubuntu issue?
    -   Gerrit upgrade

\
\
**3rd December 2014**\
\
Meeting Log\

-   \

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   davemc
        -   Vijay
        -   Deb

\

-   Agenda  Items
    -   Last meeting
        -    davemc to run     a "what should it say?" through users ML 
            -   TBD
        -   davemc     Announcement about GlusterFS releases and its
            EOL 
            -   Not done:  Mentioned on upcoming GHO brodcast.
        -    hagarth to update maintainers file
            -   TBD
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
        -   JustinClift to create initial GlusterFS Release Checklist
            page on the wiki
            -   Still needs to be done
        -   davemc to add pointer to wiki from site
            -   Working with Tuomas K (IRC: tigert) to create a stopgap
                landing page
                -   Wiring needs to start for temp fix page
        -   JustinClift to respond to Soumya Deb on gluster-infra about
            website
            -   Still needs to be done
        -   Discuss stabiity issues and directions
        -   reschedule bitrot session
        -   hagarth to set up small file performance meeting
        -   davemc to chat semiosis on ubuntu release
        -   follow up on Rackspace regressions

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.2>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.2>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Target next release ("Early and often" Mantra)
    -   Next Release - 3.6.2
    -   Schedule - GA on 10th December
    -   Other?
    -   \

\

-   3.5.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.4>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.4>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Schedule - TBD
    -   \

\

-   3.4.7
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.7>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   **3.4.6 announced 18-Nov**
    -   Schedule  - TBD

\

-   Gluster next
    -   BitRot hangout done yesterday
    -   Features for 3.7
    -   Small file performance

\

-   Other Agenda items
    -   Ubuntu issue?
    -   Gerrit upgrade
    -   Application list that supports Gluster:
        <http://www.gluster.org/community/documentation/index.php/Native_Gluster_support_in_Applications>

\
**26th November 2014**\
\
Meeting Log\

-   \

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   davemc
        -   Vijay
        -   Deb

\

-   Agenda  Items
    -   Last meeting
        -   Debloper to send email on web revamp 
            -   Done-ish
        -    davemc to run     a "what should it say?" through users ML 
            -   TBD
        -   davemc     Announcement about GlusterFS releases and its
            EOL 
            -   Not done:  Mentioned on upcoming GHO brodcast.
        -    hagarth to update maintainers file
            -   TBD
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
        -   JustinClift to create initial GlusterFS Release Checklist
            page on the wiki
            -   Still needs to be done
        -   davemc to add pointer to wiki from site
            -   Working with Tuomas K (IRC: tigert) to create a stopgap
                landing page
                -   Wiring needs to start for temp fix page
        -   JustinClift to respond to Soumya Deb on gluster-infra about
            website
            -   Still needs to be done

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Issues from release
    -   Glusterfs packaging in CentOS
    -   Target next release ("Early and often" Mantra)
    -   Other?
    -   \

\

-   3.5.3
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   **3.5.3 announced 18-Nov**

\

-   3.4.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   **3.4.6 announced 18-Nov**
    -   \

\

-   Gluster next
    -   Fail on first future feature release:
    -   Small file performance

\

-   Other Agenda items
    -   Ubuntu issue?
    -   Gerrit upgrade

\
**19th November 2014**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-11-19/gluster-meeting.2014-11-19-12.04.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
        -   davemc
        -   Debloper - Soumya Deb
        -   hchiramm -  Humble
        -   JustinClift (last few minutes)

\

-   Agenda  Items
    -   Last meeting
        -    hagarth to update maintainers file
            -   TBD
        -   \
        -   *ACTION*: hagarth to send an email about release maintainer
            for 3.6 
            -    Done
        -   Humble create a maintainer wiki page
            -   <http://www.gluster.org/community/documentation/index.php/Maintainers>
            -   waiting  for hagarth's patch on MAINTAINERS file. 
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL
        -   JustinClift to create initial GlusterFS Release Checklist
            page on the wiki
            -   Still needs to be done
        -   davemc to add pointer to wiki from site
            -   Working with Tuomas K (IRC: tigert) to create a stopgap
                landing page
                -   Example: <http://glustermm-tigert.rhcloud.com/>
        -   JustinClift to respond to Soumya Deb on gluster-infra about
            website
            -   Still needs to be done

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Issues from release
    -   Glusterfs packaging in CentOS
    -   Target next release ("Early and often" Mantra)
    -   Other?
    -   \

\

-   3.5.3
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   **3.5.3 nnounced 18-Nov**

\

-   3.4.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   **3.4.6 announced 18-Nov**
    -   Query: how long do we support 3.4 futures?

\

-   Gluster next
    -    jdarcy to convene a meeting to discuss improvements in small
        file performance
        -   \
    -   other targets?
        -    Features beyond 3.6.0 from
            <http://www.gluster.org/community/doFeatures?>
        -   Active call to community?
        -    GlusterFS-next planning page using 4.0 google page as 
            seed 
            -   Latest thinking is at
                <https://docs.google.com/document/d/1BRO_wv8xomPJ2NGFF9DvxXGiKkJzhZqb6wSqpSW_uDI/edit?usp=sharing>
            -   Some items need to be turned into feature pages (others
                already exist as such)

\

-   Other Agenda items
-   Getting GlusterFS into Ubuntu is blocked on hagarth's review of the
    cppcheck patches
    -   Master branch (**most important first**) -
        <http://review.gluster.org/8064>
        -   Can we get this fixed this week?  Please. :D
    -   3.6 -- <http://review.gluster.org/8351>;
    -   3.5 -- <http://review.gluster.org/7605>

\

-   We   would like to ask for folks who would like to hold a 10 minute
    GHO   (Gluster Hangout) video recording on any topic. 
    -   We need volunteers! contact davemc

\
\
\
\
12th November 2014\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-11-12/gluster-meeting.2014-11-12-12.03.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
    -   Also, if we could set up an IRC-IRL translation key?
    -   IRC - IRL
    -   Davemc - Dave McAllister
    -   hagarth - Vijay Bellur
    -   JustinClift
    -   Kaleb - kkeithley
    -   ndevos - Niels de Vos

\
\

-   Agenda  Items
    -   Last meeting
        -    hagarth to update maintainers file
            -   TBD
        -   ndevos to send email about the solution for rhel6.6
            glusterfs version issue with upstream
            -   Done
        -   *ACTION*: hagarth to send an email about release maintainer
            for 3.6 
            -    
        -   Humble create a maintainer wiki page
        -   TBD  ndevos, lalatenduM, kkeithley and Humble to propose a
            long term solution to the packaging problem in CentOS/RHEL

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Issues from release
    -   Glusterfs packaging in CentOS
        -   *ACTION*: ndevos, lalatenduM, kkeithley and Humble to
            propose a long term solution to the packaging problem in
            CentOS/RHEL
    -   Other?
    -   \~300 3.6.0 downloads though 9-Nov-2014

\

-   3.5.3
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   **3.5.3 Targeted release date?**
        -   libgfapi symbol versions? IOW beta3, or ?
        -   \#agreed, libgfapi symbol versions will be in 3.5.4

\

-   3.4.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   **3.4.6 Targeted Release date?**
        -    kkeithley to add a blog entry on 3.4.6 after packages are
            available in d.g.o (done, for 3.4.6beta2 anyway)
        -   libgfapi symbol versions? IOW beta3, or ?
        -   \#agreed libgfapi symbol versions will be in 3.4.7

\

-   Gluster next
    -    jdarcy to convene a meeting to discuss improvements in small
        file performance
        -   \
    -   other targets?
        -    Features beyond 3.6.0 from
            <http://www.gluster.org/community/doFeatures?>
        -   Active call to community?
        -   davemc to  create a GlusterFS-next planning page using 4.0
            google page as  seed 
            -   Latest thinking is at
                <https://docs.google.com/document/d/1BRO_wv8xomPJ2NGFF9DvxXGiKkJzhZqb6wSqpSW_uDI/edit?usp=sharing>
            -   Some items need to be turned into feature pages (others
                already exist as such)

\

-   Other Agenda items
    -   We  would like to ask for folks who would like to hold a 10
        minute GHO  (Gluster Hangout) video recording on any topic.
        These are pre recodrded  and released, so not on the spot
        questions. 
        -   Some obvious ones
            -   Performance
            -   NFS
            -   Openstack
            -   Swift
            -   Cinder
            -   Gluster.next
            -   Others
        -   We need volunteers! contact davemc

\
\
6th November 2014\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-10-29/gluster-meeting.2014-10-29-12.02.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name
    -    

\
\

-   Agenda  Items
    -   Last meeting
        -   davemc to contact Craig Butler 
            -   Couple of quick exchanges. Invited to the gluster
                meeting
        -    hagarth to update maintainers file
            -   TBD
        -   ndevos to send email about the solution for rhel6.6
            glusterfs version issue with upstream
            -     
        -   ndevos to send out email detailing solution to the RHEL-6.6
            issue
            -    
        -   review Humbles suggestion for moving to 3.6.1 quickly
            -    

\

-   Gluster 3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   Issues from release
    -   Several pepole have pointed out that a Friday relese is less
        than optimal for awareness issues
        -   Should we stabilize release for a specific day from now on?
            -   Tuesday?
    -   Glusterfs packaging in CentOS
    -   Social media onslaught went well
    -   Long term solution for packaging
    -   Other?

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   **Targeted release date?**

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   *AGREED*: release a 3.4.6beta with the DHT, do 3.4.7 when we get
        a fix for the memleak 
        -   now waiting for Pranith's associated AFR patch(es) and
            review
            -   There's a patch, it fails regresssion atm
            -   Update?
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
    -   **Targeted Release date?**

\

-   Gluster next
    -   get wider review of small file ideas for doable and practical
        -   Updates?
            -   So  far this is the top item called out in the survey as
                asked-for  features. It is also the only item listed as
                why people stopped using  glusterFS
    -   other targets?
        -    Features beyond 3.6.0 from
            <http://www.gluster.org/community/doFeatures?>
        -   Active call to community?
        -   davemc to  create a GlusterFS-next planning page using 4.0
            google page as  seed 
            -   Latest thinking is at
                <https://docs.google.com/document/d/1BRO_wv8xomPJ2NGFF9DvxXGiKkJzhZqb6wSqpSW_uDI/edit?usp=sharing>
            -   Some items need to be turned into feature pages (others
                already exist as such)
    -    
-   Other Agneda items
    -   We would like to ask for folks who would like to hold a 10
        minute GHO (Gluster Hangout) video recording on any topic. These
        are pre recodrded and released, so not on the spot questions. 
        -   Some obvious ones
            -   Performance
            -   NFS
            -   Openstack
            -   Gluster.next
            -   Others
        -   We need volunteers! contact davemc

\
**29th October 2014**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-10-29/gluster-meeting.2014-10-29-12.02.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name 

\

-   Agenda Items
    -   FreeBSD Maintainer
        -   Done
    -   JustinClift to setup new slave vm in Rackspace for btrfs
        testing, and pass it across to overclk + itisravi for btrfs
        setup
        -    Justin to be pinged for update

\

-   davemc to get the GlusterFS Consultants and Support Company's page
    online
    -   Page and nav bar changes are submitted into git
        -   <https://forge.gluster.org/gluster-site/gluster-site>
    -   Action: improve website process documents
        -   Several  people are looking into the build issues
        -   The organization of the site needs to be revisited and
            discussed
            -   Updates?

\

-   3.6
    -   Release readiness check (Hagarth?)
        -   <http://www.gluster.org/community/documentation/index.php/Planning36>
        -   Tracker:
            <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
        -   Open BZ's:
            <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
        -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
        -   Blockers for release?
            -   <https://bugzilla.redhat.com/show_bugusers/.cgi?id=1155489>

\

-    update  on RHEL-6.6 issue (ndevos, kkeithley?)
    -    

\

-   POODLE security issue
    -   patch <http://review.gluster.org/#/c/8962/> (reviewers needed)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1155328>
    -    davemc to draft advisory text from
        <http://review.gluster.org/#/c/8962>

\

-   GlusterFS and POODLE

\

-   This is related to CVE-2014-3566 a.k.a. POODLE. See 
    <http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2014-3566>

\

-   Since POODLE is specific to CBC cipher modes in  SSLv3,there is no
    way to prevent SSLv3 fallback on a system with an unpatched version
    of OpenSSL.  Users of such systems can only be protected by
    disallowing CBC modes. Users can still set their own cipher modes if
    they wish.  for this reason, we have changed the default cipher-mode
    specifications in the GlusterFS code.

\

-   The ssl-authz.t test script provides an example of how to combine
    the CBC exclusion with other criteria in a script. Ssl-authz.t can
    be found at
    <https://github.com/gluster/glusterfs/blob/master/tests/features/ssl-authz.t>

\
\

-   Other 3.6
    -   Release outreach
        -   blog, twitter, web, email lists, IRC
        -   GHO video
    -   other?

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Targeted release?
        -   \

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   *AGREED*: release a 3.4.6beta with the DHT, do 3.4.7 when we get
        a fix for the memleak 
        -   waiting for +1s on Raghavendra's DHT patches to mergendevos,
            kkeithley?
            -   Merged
        -   now waiting for Pranith's associated AFR patch(es) and
            review
            -   There's a patch, it fails regresssion atm
            -   Update?
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
        -   memory leak, 1127140
        -   rebalance data loss 1151308
        -   DHT rebalance 1151397
-   \
-   GlusterFS next
    -   get wider review of small file ideas for doable and practical
        -   Updates?
            -   So far this is the top item called out in the survey as
                asked-for features. It is also the only item listed as
                why people stopped using glusterFS
    -   other targets?
        -    Features beyond 3.6.0 from
            <http://www.gluster.org/community/doFeatures?>
        -   Active call to community?
        -   davemc to  create a GlusterFS-next planning page using 4.0
            google page as  seed 
            -   Latest thinking is at
                <https://docs.google.com/document/d/1BRO_wv8xomPJ2NGFF9DvxXGiKkJzhZqb6wSqpSW_uDI/edit?usp=sharing>
            -   Some items need to be turned into feature pages (others
                already exist as such)
-   \
-   Other Agenda items
    -     set up  discussion on community involvement and beta testing 
        -   TBD, ideas welcome
    -   ACK or NACK to this patch (or similar)
        -   <https://github.com/purpleidea/puppet-gluster/commit/198d616747ccff61b996e9523fe3d08bd783efb8>
            -   hagarth: ACK
            -   ndevos: ACK
            -   purpleidea: ACK

\
\
**22nd October 2014**\
\
Meeting Log\

-    <http://meetbot.fedoraproject.org/gluster-meeting/2014-10-22/gluster-meeting.2014-10-22-12.01.html>

\
Etherpad\

-   <https://public.pad.fsfe.org/p/gluster-community-meetings>

\
Meeting Agenda\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Agenda Items
    -   FreeBSD port maintainer
        -   Via JustinClift: Craig Butler is going through the FreeBSD
            process to become the official FreeBSD GlusterFS port
            maintainer
    -   JustinClift to setup new slave vm in Rackspace for btrfs
        testing, and pass it across to overclk + itisravi for btrfs
        setup
        -   Nuked the VM, as I haven't had time to investigate and
            no-one else had time either.
        -   I'll get onto this again next week, when I'm back at my
            new place. :)
    -   davemc to get the GlusterFS Consultants and Support Company's
        page online
        -   Still TBD
            -   Still continuing to look for the magic combination of
                tools, workflow and magic that can easily and safely
                rebuild the site
            -   Working with a number of persons
        -    Soumya will be sending out an email  regarding this..
            -   UPDATE: Souyma Deb and I have exchanged emails on this
        -   Update: davemc can almost make simple changes
            -   Have created a simple page and nav bar change, rquesting
                merge
            -   Will also follow up with Souyma Deb
        -   Am working on the other errors as discovered
    -   Infrastructure for Tiering/Bitrot?waiting to see next steps
        -   Updates/discusssion?

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.4,n,z>
    -   *AGREED*: release a 3.4.6beta with the DHT, do 3.4.7 when we get
        a fix for the memleak 
        -   waiting for +1s on Raghavendra's DHT patches to mergendevos,
            kkeithley?
            -   Merged
        -   now waiting for Pranith's associated AFR patch(es) and
            review
            -   There's a patch, it fails regresssion atm
    -   Tracker for 3.4.7
        <https://bugzilla.redhat.com/show_bug.cgi?id=1154714>
        -   memory leak, 1127140
        -   rebalance data loss 1151308
        -   DHT rebalance 1151397

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>
    -   Targeted release?

\

-   3.6
    -   <http://www.gluster.org/community/doFeatures> beyond 3.6.0
        cumentation/index.php/Planning36
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   ** correct 3.6.0     dates in website incorrect** 
        -   Currently set to 29-October
    -   Blockers for release?
        -   <https://bugzilla.redhat.com/show_bug.cgi?id=1155489>
    -   POODLE security issue
        -   patch <http://review.gluster.org/#/c/8962/>
            (reviewers needed)
        -   <https://bugzilla.redhat.com/show_bug.cgi?id=1155328>
    -   *ACTION*: anoint/confirm 3.6 maintainer 
        -   How, who, etc
    -   *ACTION*: figure out  how to fix the downstream release of 3.6
        in RHEL-6.6 
        -    ndevos,  kkeithley to fix rhel6 yum repos 
            -   have a gluster-release RPM, I think we've settled on the
                details, need to deploy it

\

-   GlusterFS next
    -   get wider review of small file ideas for doable and practical
        -   Underway, any updates?
    -   other targets?
        -    Features beyond 3.6.0 from
            <http://www.gluster.org/community/doFeatures?>
        -   Active call to community?
        -   davemc to  create a GlusterFS-next planning page using 4.0
            google page as  seed 
            -   Latest thinking is at
                <https://docs.google.com/document/d/1BRO_wv8xomPJ2NGFF9DvxXGiKkJzhZqb6wSqpSW_uDI/edit?usp=sharing>
            -   Some items need to be turned into feature pages (others
                already exist as such)

\

-   Other Agenda items
    -     set up  discussion on community involvement and beta testing 
        -   TBD, ideas welcome

\
\
\
\
**15th October 2014**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-10-15/gluster-meeting.2014-10-15-12.03.html>

\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Agenda items
    -   hagarth to send out documentation pointers to new features in
        3.6
        -   <http://supercolony.gluster.org/pipermail/gluster-devel/2014-October/042533.html>
            and follow up
    -   JustinClift to reach out to the FreeBSD and FreeNAS Communities,
        asking them to test beta~~2~~3
        -   Ongoing -
            <https://forums.freebsd.org/viewtopic.php?f=3&t=46923>
        -   We need a port maintainer for the FreeBSD port -
            <https://lists.freebsd.org/pipermail/freebsd-fs/20waiting>
            to see next steps14-October/020086.html
            -   Craig Butler (@bsdtec on Twitter) is interested, and is
                trying out an initial port
    -   JustinClift to setup new slave vm in Rackspace for btrfs
        testing, and pass it across to overclk + itisravi for btrfs
        setup
        -   Having problems with F20 and the regression tests.  Other
            people have gotten F20 to work, so NFI atm.
    -   ndevos  and hagarth to discuss on gluster-devel (by 24th Sept)
        the outstanding  3.5.3 blocker BZ's, and which ones to move to
        3.5.4
        -   Done -
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-September/042391.html>
    -   davemc to get the GlusterFS Consultants and Support Company's
        page online
        -   Still TBD
            -   Still continuing to look for the magic combination of
                tools, workflow and magic that can easily and safely
                rebuild the site
            -   Working with a number of persons
        -    Soumya will be sending out an email  regarding this..
            -   UPDATE: Souyma Deb and I have exchanged emails on this
    -   kkeithley to loop back on memory leak
        -   emails to poonima have gone unanswered
        -   A new BZ says recursive directory listing seems to leak
            -   I have some valgrind logs of that  that I'm analyzing,
                anyone else want to look at them?
    -   correct 3.6.0 dates in website
        -   \
    -   get wider review of small file ideas for doable and practical
        -   Are these sufficient?
            -   <http://supercolony.gluster.org/pipermail/gluster-devel/2014-October/042423.html>
            -   <http://supercolony.gluster.org/pipermail/gluster-devel/2014-October/042510.html>
        -   Jeff Darcy and I are exploring alternative to
            multi-thread-epoll called own-thread (used for SSL sockets),
            he gave me a patch so that it could be easily tested, I plan
            to try it.  The goal is to have more than one thread per
            glusterfsd/glusterfs that can receive RPCs.  I have concerns
            about scalability of this approach as it requires 1 thread
            per socket, right?
    -   look into releasing 3.4.6 with DHT and promoting memleak fix to
        a 3.4.7 release
        -   Has this been done?
    -   Infrastructure for Tiering/Bitrot?waiting to see next steps
        -   Approaches
            -   changelog
            -   DBs (leveldb, etc..)
            -   Mix
        -   Performance testing results?
        -   Data flow
            -   Injection to DB
            -   Via changelog

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.4,n,z>
    -   *AGREED*: release a 3.4.6beta with the DHT, do 3.4.7 when we get
        a fix for the memleak 
        -   waiting for +1s on Raghavendra's DHT patches to merge
        -   now waiting for Pranith's associated AFR patches and review

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>

\

-   3.6
    -   <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>
    -   ** correct 3.6.0     dates in website incorrect**
        -   Planning 3.6 page is a wiki.  You're encouraged to correct
            it: ;)
            -   <http://www.gluster.org/communitgluster> mailing list
                devy/documentation/index.php/Planning36

\

-   Future
    -   get wider review of small file ideas for doable and practical

\

-   Other agenda items?
    -   About new multi node automation framework hosted in github
        -   <https://github.com/msvbhat/glusterfs-automation-framework>
    -   CentOS's gluster deployment, performance is terrible, both fuse
        and gfapi
        -    need someone to analyze their config
            -   <https://drive.google.com/a/redhat.com/folderview?id=0Bwj9QEs3NCR8ckVVdktuYmtNdVE&usp=sharing_eid>
    -   RHEL-6.6 rh-common channel now provides glusterfs-3.6 (client)
        packages, conflicting with community versions

\
\
**8th October 2014**\
\
Meeting Log\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-10-08/gluster-meeting.2014-10-08-12.05.html>

\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Agenda items from last meeting
    -   Humble to invite Soumya Deb to the Weekly GlusterFS Community
        Meetings
        -   Done
    -   Humble to discuss the GlusterFS Consultants and Support Company
        page with Soumya
        -   Done
    -   hagarth to send beta2 announcement once the tarball and rpms are
        ready
        -   Done
    -   hagarth to send out documentation pointers to new features in
        3.6
        -   ?
    -   JustinClift to update GlusterFS OSX Homebrew formula for
        beta~~2~~3
        -   Done -
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-October/042411.html>
    -   JustinClift to reach out to the FreeBSD and FreeNAS Communities,
        asking them to test beta~~2~~3
        -   In progress -
            <https://forums.freebsd.org/viewtopic.php?f=3&t=46923>
        -   We need a port maintainer for the FreeBSD port -
            <https://lists.freebsd.org/pipermail/freebsd-fs/2014-October/020086.html>
            -   I could have sworn we had someone a while ago say they'd
                be interested, but I'm not recalling who. :(
    -   lalatenduM to notify devel@fedoraproject.org, so that those
        maintainers will rebuild and new versions of qemu, samba, and
        ganesha land at the same time as the glusterfs-3.6.0
        -   As disscussed with Kaleb and Humble, will do that when we
            are near to 3.6.0 GA
    -   JustinClift to setup new slave vm in Rackspace for btrfs
        testing, and pass it across to overclk + itisravi for btrfs
        setup
        -   In progress
    -   overclk to loop in Joe|Dan regarding BitRot stuffs
        -   looped in Dan|Joe. Perf testing various DBs. Results
            probably next week.
    -   hagarth to review cppcheck and
        <http://review.gluster.org/#/c/8213/> this week
        -   ?
    -   ndevos and hagarth to discuss on gluster-devel (by 24th Sept)
        the outstanding 3.5.3 blocker BZ's, and which ones to move to
        3.5.4
        -   Still TBD
    -   davemc to get the GlusterFS Consultants and Support Company's
        page online
        -   Still TBD
        -    Soumya will be sending out an email  regarding this..
        -   \
    -   kkeithley to put 3.6.0 beta / rc on the Longevity Cluster
        -   Done
        -   see:
            <http://download.gluster.org/pub/gluster/glusterfs/dynamic-analysis/>

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.4,n,z>

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>

\

-   3.6
    -   <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>

\

-   Other agenda items?
    -   small-file performance feature page proposal at
        <http://www.gluster.org/community/documentation/index.php/Features/Feature_Smallfile_Perf>
        -   proposal: multi-thread-epoll, stat+xattr-caching, and
            lookup-unhashed=auto for Gluster 3.7 seems tentatively
            accepted

\
\
**1st October 2014**\
\
No meeting this week, due to long weekend in India\
\
\
**24th September 2014**\
\
**Meeting Log**\
\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-09-24/gluster-meeting.2014-09-24-12.07.html>

\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   ndevos and hagarth to discuss on gluster-devel (by 24th Sept)
        the outstanding 3.5.3 blocker BZ's, and which ones to move to
        3.5.4
        -   Still TBD
    -   davemc to get the GlusterFS Consultants and Support Company's
        page online
        -   Still TBD
    -   JustinClift to retrigger regression runs for the failed
        release-3.4 CR's
        -   Done.  They still failed.
    -   hagarth to work with Raghavendra G on dht bug fixes for 3.4.x
        -   Done
    -   Humble to email gluster-devel and gluster-users about the
        upcoming test day, and including thest 3.6\_test\_day page
        -   Done -
            <http://supercolony.gluster.org/pipermail/gluster-users/2014-September/018814.html>

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.4.6>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.4,n,z>

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.5,n,z>

\

-   3.6
    -   <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   <http://review.gluster.org/#/q/status:open+project:glusterfs+branch:release-3.6,n,z>

\

-   Other items for discussion
    -   Add things here :)

\
\
**17th September 2014**\
\
**Meeting Log**\
\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-09-17/gluster-meeting.2014-09-17-12.02.html>

\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   davemc to get the GlusterFS Consultants and Support Company's
        page online by the end of this week
        -   In progress
    -   kkeithley to chase pranithk about
        <https://bugzilla.redhat.com/show_bug.cgi?id=1127140>
        -   Done
    -   lalatenduM to create blog post about GlusterFS 3.4.6beta1 rpms
        being available on the download server
        -   Done -
            <http://blog.gluster.org/2014/09/glusterfs-rpms-for-3-4-6beta1-are-available-for-testing/>
    -   JustinClift and lalatenduM to ensure lalatenduM has a blog
        account
        -   Done
    -   ndevos and hagarth to discuss on gluster-devel the outstanding
        3.5.3 blocker BZ's, and which ones to move to 3.5.4
        -   ETA: By next weeks meeting
    -   JustinClift to ping David Robinson (Corvid Tech) to see if they
        will have time to test 3.6 beta
        -   They'll try to, depending upon available time and David's
            travel plans.
    -   hagarth, JustinClift and davemc to sync up on 3.6.0 launch plan
        offline
        -   Scheduled for later on today.
    -   kkeithley to put 3.6.0 beta / rc on the Longevity Cluster
        -   Dependant on beta being released first
    -   JustinClift to bring up Gluster Forge replacement on
        gluster-devel and gluser-users
        -   After backups are working and tested.  Won't be this week.

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.4.6>

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>

\

-   3.6
    -   <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>

\

-   Other items to discuss
    -   \

\
\
**10th September 2014**\
\
**Meeting Log**\
\

-   <http://meetbot.fedoraproject.org/gluster-meeting/2014-09-10/gluster-meeting.2014-09-10-12.01.html>

\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   JustinClift to email the GlusterFS Consultants data to davemc
        -   Done
    -   davemc to get the GlusterFS Consultants and Support Company's
        page online
        -   TBD by the end of this week
    -   hchiramm to email gluster-users and gluster-devel mailing lists
        about the Who is Who page
        -   Done
    -   kkeithley to release first GlusterFS 3.4.6 beta on monday
        -   Done -
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-September/042170.html>
    -   hagarth to figure out the new meeting time and let us know :)
        -   Done -
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-September/042188.html>
        -   New slot is 8:30 PM IST / 15:00 UTC / 8:00 AM US PDT,
            starting next meeting (17th Sep)\\
    -   hagarth to send out a response to andersb\_'s email
        -   TBD later today

\

-   3.4
    -   3.4.6beta1 was released Monday (8 September) RPMs at
        <http://download.gluster.org/pub/gluster/glusterfs/qa-releases/3.4.6beta1>
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.4.6>
    -   Looks like there will be a 3.4.6 beta2 when the outstanding
        patches are merged

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   Does the rough ETA for 3.5.3 beta of this week look realistic
        still?

\

-   3.6
    -   <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>

\

-   Other items to discuss
    -   Problems with Gerrit :(
        -   The release-3.6 branch isn't merging things correctly atm. 
            hagarth will spend some time fixing this later on today
    -   Something has been killing Rackspace VM's
        -   Any CR based on release-3.6 branch is killing the VM it runs
            on, if left to run to completion (which generally never
            finishes anyway)
        -   Hoping the VM killing aspect disappears when the release-3.6
            branch is fixed
    -   Longevity Cluster is running.
        -   <http://download.gluster.org/pub/gluster/glusterfs/dynamic-analysis/longevity>
        -   note that the glusterfs process (fuse bridge) on client
            grows continuously. Might be the same bug as in 3.4 
            \#1127140
    -   Replacement for Gluster Forge

\
\
3rd September 2014\
\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   hagarth to review community meeting slot
        -   Seems like the same ppl are in the meeting, and the new time
            slot is a killer for davemc (5am)
        -   Should we move it to maybe 2-3 hours later? (lets ask davemc
            if 2-3 hours would work.  It may be a suitable compromise to
            all timezones concerned :&gt;)
    -   davemc to help Justin with consultants and support pages
        -   Justin is getting the backups working first (higher urgency)
        -   davemc has agreed to get this done
    -   jdarcy will take a look at 1117851
        -   Completed (enough)
    -   ndevos only have the master and release-\* branches check for
        correct bug/versions - enable enforcing
        -   Done
    -   kkeithley to merge self-heald memory leak backport
        -   done
    -   kkeithley\_ to merge the NFS fix in 3.4 too
        -   done
    -   kkeithley DHT backport 3.5.3-&gt;3.4.6 
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1116150>, 
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1117851>
        -   done
    -   kkeithley to email gluster-devel with info on how the Debian
        packaging will be done
        -   No longer needed
    -   ndevos to send invite for bug triage
        -   Done
    -   pranithk to backport graph switch crash to 3.5 and 3.6
        -   In progress.  Undergoing review presently.
    -   pranithk to backport graph switch crash to 3.5 and 3.4
        -   Done
    -   hchiramm\_ to create a "Who is Who" page for GlusterFS
        -   <http://www.gluster.org/community/documentation/index.php/Who_is_Who>
        -   Needs to be emailed to gluster-devel, so people can update
            their entries.
        -   Maybe adjust the columns a bit, so people can add in further
            info about themselves.  eg photo, what they work on,
            trivia/interesting info, and maybe links to their
            twitter/blog/website/wiki profile page/etc
    -   JustinClift to encourage Tamas Papp to log a bug about
        <http://supercolony.gluster.org/pipermail/gluster-users/2014-July/018219.html>
        -   Done.  Tamas looked into doing this, and reported back that
            it's already been done by Poornima G. :)
        -   <https://bugzilla.redhat.com/show_bug.cgi?id=1126831>
        -   This bug sounds like it may be worth chasing up sooner
            rather than later, but I'm unaware of ppl's workloads atm ;)
    -   JustinClift to create blog post of latest leaderboard stats,
        after receiving from hagarth
        -   Soon
    -   We need a blog post about the people who wrote the code for
        3.5.2 as well.  Pranith gave JustinClift the details weeks ago,
        and he still haven't written it up. :(
        -   TBD
    -   hagarth to evolve a plan for 3.6 feature sessions
        -   TBD this week
    -   hagarth to review cppcheck fixes this week
        -   Done (1st round)
        -   Will need doing again for subsequent revisions too. ;)
    -   hagarth to update planning36 page
        -   <http://www.gluster.org/community/documentation/index.php/Planning36>
        -   Done

\

-   3.4
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.4.6>
        -   last BZ is
            <https://bugzilla.redhat.com/show_bug.cgi?id=1127140>,
            waiting for feedback from reporter, and a fix!
    -   ETA for 3.4.6 beta release is Mon 8th Sept

\

-   3.5
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.3>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   Tentative ETA for 3.5.3 beta release is sometime next week

\

-   3.6
    -   Tracker:
        <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.6.0>
    -   Open BZ's:
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   Status: Still awaiting afrv2 and dht fixes - will need to push
        dates by one more week.

\

-   Other agenda items
    -   Please add your suggestions / ideas here (and be present at
        the meeting!) :)

\
\
27th August 2014\
\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   lalatenduM send a bug triage email announcing the process, and
        call for volunteers
        -   Done
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   TBD
    -   JustinClift to create blog post of latest leaderboard stats,
        after receiving from hagarth
        -   Leaderboard stats received.
    -   JustinClift to encourage Tamas Papp to log a bug bout  
        <http://supercolony.gluster.org/pipermail/gluster-users/2014-July/018219.html>
        -   Initial email to Tamas sent on 22nd August to see if it's
            resolved.  If not we'll create a BZ and investigate
            from there.
        -   <https://bugzilla.redhat.com/show_bug.cgi?id=1126831>
    -   ndevos will verify status of patches proposed for 3.5.3 and
        request reviews for those patches in master
        -   Mostly done.  Dependant on kkeithleys email.
    -   kkeithley DHT backport 3.5.3-&gt;3.4.6 
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1116150>, 
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1117851>
        -   not done
    -   ndevos to add branch checking to rh-bugs
        -   change is live, but not enforced
        -   need to check
            <http://build.gluster.org/view/Bugzilla%20Checks/job/compare-bug-version-and-git-branch/>
            and decide when to start enforcing or fix things first
    -   ndevos when we know how to update the webpage, add a pointer to
        proposed features for new contributors
        -   TBD
    -   kkeithley DHT backport 3.5.3-&gt;3.4.6
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1116150>,
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1117851> 
    -   kkeithley to email gluster-devel with info on how the Debian
        packaging will be done
    -   kkeithley to figure out if the .deb packaging info should be
        carried in main GlusterFS git repo 
    -    hchiramm\_ to ask JoeJulian to set up a karma bot for
        \#gluster-meeting channel :) 
    -    hchiramm\_ to create a "Who is Who" page for GlusterFS  -TBD 
    -    
    -   pranithk to send backport for self-heald memory leak - DONE
    -   ndevos to clone, backport, and post the NFS bug that can cause
        hangs on certain (NetBSD) NFS clients
        -   DONE
    -   hchiramm\_ to update the backport request page, adding the
        tracker BZ's for each release and instruction people to add
        proposed patches to the appropriate tracker BZ's
        -    <http://www.gluster.org/community/documentation/index.php/Backport_Wishlist>
    -   hagarth to evolve a plan for 3.6 feature sessions
        -   TBD this week
    -   pranithk to write a script for his afrv2 hangout
    -   kshlm to do a hangout on glusterd
    -   hagarth to review cppcheck fixes this week
        -   TBD, will be doing it this week.
    -   JustinClift to remove himself/Glupy from maintainers list
    -   JustinClift to blog about upcoming owncloud/GlusterFS talk
        happening on Friday. And email gluster-\* abt it too
        -   Completely missed it. :(
    -   ndevos to work on setting up periodic bug triage meetings

\

-   3.4
    -   3.4.6 Tracker
        <https://bugzilla.redhat.com/show_bug.cgi?id=1125245>
        -   now with 'alias':
            <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>

\

-   3.5
    -   3.5.3 Tracker
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>

\

-   3.6
    -   3.6.0 Tracker
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   AFR and DHT fixes still to land in 3.6. Prefer doing a test day
        after these fixes are in.

\

-   Other agenda items
    -   \

\
\
\
\
20th August 2014\
\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   pranithk to send a list with components and their assignees -
        soliciting others to contribute too
        -   No longer needed
    -   lalatenduM send a bug triage email announcing the process, and
        call for volunteers
        -   Due next week
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   Not done.  Low priority atm.
    -   JustinClift to ask lala about status of "lalatenduM send a bug
        triage email announcing the process, and call for volunteers"
        -   Done. :)
    -   kkeithley to email gluster-devel about the reviews needed for
        cppcheck stuff on master
        -   To be done today.
        -   nagging, guilt, threats, bribes, nothing works. ;-(
    -   JustinClift to create blog post of latest leaderboard stats,
        after receiving from hagarth
        -   Leaderboard stats received.  Blog post needs to be
            done (today).
    -   JustinClift to encourage Tamas Papp to log a bug bout  
        <http://supercolony.gluster.org/pipermail/gluster-users/2014-July/018219.html>
        -   Initial email to Tamas sent on 22nd August to see if it's
            resolved.  If not we'll create a BZ and investigate
            from there.
    -   ndevos will verify status of patches proposed for 3.5.3 and
        request reviews for those patches in master
        -   Mostly done.  Dependant on kkeithleys email.
    -   JustinClift to test out Gitorious 3.x, to see if it's better
        than GitLab
        -   Done.  Gitorious 3.x is better than Gitorious 2.x usability
            wise, but is still a **very far** cry from GitHub.
            -   No integrated issue tracking (extremely important)
            -   No Milestones
            -   No Releases (eg compiled binaries, ISOs, etc)
            -   Merge request handling is still very clunky.  No button
                in the UI for merging requests (needs to be manually
                done from CLI and pushed)
            -   Doesn't seem to have any kind of repo "website" traffic
                graphs (eg referring websites)
        -   Tried out GitLab GitLab 6.9.2 (the self hosted instance that
            that Jason Brooks looks after for OSAS)
            -   Note - This is an older version of GitLab.  Version
                7.2.0 is available for download from the gitlab.org
                website
            -   Upstream GitLab changelog -
                <https://github.com/gitlabhq/gitlabhq/blob/master/CHANGELOG>
            -   GitLab has integrated issue tracking
            -   Has Milestones
            -   Doesn't seem to have Releases either :(
            -   Has much better Graphs (eg commits over time analysis,
                contributor commits, analysis)
            -   Doesn't seem to have any kind of repo "website" traffic
                graphs (eg referring websites)
        -   My feeling is that GitLab is where we want to go if we want
            a paid-for solution.  Else we investigate GitHub, though I'm
            unsure if/how that'd work in with our Gerrit setup. (maybe
            no change?)
    -   kkeithley will nag pranithk about fixes for 3.4.6
        -   Done :)
    -   kkeithley DHT backport 3.5.3-&gt;3.4.6 
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1116150>, 
        <https://bugzilla.redhat.com:443/show_bug.cgi?id=1117851>
        -   not done
    -   ndevos to add branch checking to rh-bugs
        -   change is live, but not enforced
        -   need to check
            <http://build.gluster.org/view/Bugzilla%20Checks/job/compare-bug-version-and-git-branch/>
            and decide when to start enforcing or fix things first
    -   hagarth to evolve plan for the test weekend and update schedule
        for 3.6
        -   TBD, please see topic on 3.6
    -   kkeithley to discuss -dev and -geo-rep  subpackages for Debian
        with pmatthai
        -   done, not needed, Debian doesn't mind bloated packages
    -   hagarth, JustinClift and misc to evolve a proposal for web site
        maintenance
        -   in progress on gluster-infra
    -   ndevos when we know how to update the webpage, add a pointer to
        proposed features for new contributors
        -   TBD
    -   kkeithley will talk to Ira and Jose about samba packaging.
        -   Samba EPEL6 packaging issue
            <http://supercolony.gluster.org/pipermail/gluster-users/2014-August/018374.html>
            -   Done.  Jose is building samba-4.1.11 for
                download.gluster.org

\

-   3.4
    -   3.4.6 Tracker
        <https://bugzilla.redhat.com/show_bug.cgi?id=1125245>
        -   now with 'alias':
            <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   The patch/fix backport request page should just point to the
        respective tracker BZs
        -   We should ensure any written instuctions are also updated to
            reflect this.
        -   Humble has an action item to get this done. :)

\

-   3.5
    -   3.5.3 Tracker
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>
    -   DHT fixes coming this or next week
    -   Initial ETA for 3.5.3 beta is maybe next week friday
        (29th August)

\

-   3.6
    -   3.6.0 Tracker
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>
    -   AFR and DHT fixes still to land in 3.6. Prefer doing a test day
        after these fixes are in.

\

-   Other agenda items
    -   cppcheck fixes nag
        -   We missed 3.5.2 because they have not been accepted on
            master, and now 3.6. We got them in 3.4 so that Ubuntu would
            update to  a  recent release. This is sad.
        -   master <http://review.gluster.org/8064>, needs +2
        -   release-3.6 <http://review.gluster.org/8351>, needs +1, +2
        -   release-3.5 <http://review.gluster.org/7605> depends on
            merging of the change in master
        -   QUESTION from ndevos: is there a deadline/planning/date we
            need to meet to get 3.5.x or 3.6.x in Ubuntu?
    -   Backups for GlusterFS Infrastructure
        -   Being worked on by Misc, semiosis, and jclift
    -   Website maintenance strategy - Eco's post on gluster-infra
        -   <http://www.gluster.org/pipermail/gluster-infra/2014-August/000299.html>
        -   Next step is to get the building via Middleman error free,
            so we can automate it
    -   owncloud/GlusterFS talk on Friday in Linuxcon -
        <http://lccona14.sched.org/event/d74123964f922f5fe84a28066ca11633#.U_SMIGeeHQZ>
    -   Bug triage meetings - do we need bi-weekly bug triage meetings
        in \#gluster-meeting ?
    -   Gluster related talk at the File and Storage Systems track /
        Linux Plumbers Conference?
        -   <http://www.linuxplumbersconf.org/2014/ocw/events/LPC2014/tracks/303>
        -   idea: FS-Cache for FUSE (will get worked on by Vimal,
            supported by ndevos)
        -   other ideas?

\
\
13th August 2014\
\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   pranithk to send a list with components and their assignees -
        soliciting others to contribute too
        -   Is this the data structures documentation email?
    -   lalatenduM send a bug triage email announcing the process, and
        call for volunteers
        -   Will work on it this week. We should carry forward the AI on
            me to next week.
        -   Working on it now.
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   Not done.  Low priority atm.
    -   hagarth and pranith to communicate new plan for 3.6 tomorrow
        -   Done
    -   ndevos to check on 3.6 nightly builds
        -   Done
    -   JustinClift to ask lala about status of "lalatenduM send a bug
        triage email announcing the process, and call for volunteers"
    -   kkeithley & hagarth to follow up on fixes for 3.4.6
        -   Done
    -   JustinClift to encourage Tamas Papp to log a bug bout 
        <http://supercolony.gluster.org/pipermail/gluster-users/2014-July/018219.html>
    -   ndevos will verify status of patches proposed for 3.5.3 and
        request reviews for those patches in master
    -   kkeithley to email gluster-devel about the reviews needed for
        cppcheck stuff on master
    -   JustinClift to create blog post of latest leaderboard stats,
        after receiving from hagarth
        -   TBD, Justin to request the stats from Hagarth
    -   \

\

-   3.4
    -   3.4.6 Tracker
        <https://bugzilla.redhat.com/show_bug.cgi?id=1125245>
        -   now with 'alias':
            <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.4.6>
    -   Should the patch/fix backport request page just point to the
        respective tracker BZs?
        -   Prob a good idea.  We should ensure any written instuctions
            are also updated to reflect this.

\

-   3.5
    -   3.5.3 Tracker
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.5.3>

\

-   3.6
    -   3.6.0 Tracker
        <https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&hide_resolved=1&id=glusterfs-3.6.0>

\
\

-   Other agenda items
    -   cppcheck  fixes nag. We missed 3.5.2 because they have not been
        accepted on  master, and now 3.6. We got them in 3.4 so that
        Ubuntu would update to a  recent release. This is sad.
        -   master <http://review.gluster.org/8064>, needs +2
        -   release-3.6 <http://review.gluster.org/8351>, needs +1, +2
        -   release-3.5 <http://review.gluster.org/7605> depends on
            merging of the change in master
        -   QUESTION from ndevos: is there a deadline/planning/date we
            need to meet to get 3.5.x or 3.6.x in Ubuntu?
    -   packaging 3.5.2 for Debian
        -   add -dev and -geo-rep sub-packages, anything else?
    -   Bugzilla has been updated with new Versions, Target Releases,
        and components
        -   would we want sub-components? E.g. xlator component
            w/ dht,afr,etc.,etc. sub-components?
    -   Website maintenance strategy?
    -   Where to propose and keep a list of projects for people who'd
        like to develop something?
        -   FS-Cache implementation for FUSE (local caches on disk,
            client side)
        -   GNOME improved usability, connect to server, libgfapi module
            for <https://wiki.gnome.org/Projects/gvfs>
    -   Samba EPEL6 packaging issue
        <http://supercolony.gluster.org/pipermail/gluster-users/2014-August/018374.html>
    -   Backups for GlusterFS Infrastructure
        -   jclift suspects we don't do backup atm.  If not, we should
            fix this.

\
\
6th August 2014\
\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meeting
    -   JustinClift to ask Pranith how bad the mem leak in 3.4 is that
        his patch fixes
        -   Done
    -   JustinClift to ping Pranith about his mem leak patch for 3.4,
        and find out if it's in other branches as well
        -   Done
    -   JustinClift to ask on gluster-devel about our Planning3.6
        schedule
        -   Already asked by a user yesterday:
            <http://supercolony.gluster.org/pipermail/gluster-users/2014-August/018313.html>
    -   pranithk discuss with vijay about community test days for 3.6
        and its potential conflict with a 3.5.2 beta
        -   tbd
    -   pranithk propose a date for the community test-days of 3.6, and
        whatnot
        -   tbd
    -   pranithk to send a list with components and their assignees -
        soliciting others to contribute too
        -   Is this the data structures documentation email?
    -   lalatenduM send a bug triage email announcing the process, and
        call for volunteers
        -   Will work on it this week. We should carry forward the AI on
            me to next week.
    -   prashanth to solicit feedback on who would join the weekly
        meeting when it takes place 2 or 3 hours earlier
        -   Done.
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-August/041818.html>
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   Working on it now

\

-   3.4
    -   Mem patch from Pranith doesn't sound urgent
    -   Are there other patches for 3.4.x so far? No. ;)
    -   3.4.6 Tracker
        <https://bugzilla.redhat.com/show_bug.cgi?id=1125245>
    -   Should the patch/fix backport request page just point to the
        respective tracker BZs?
        -   Prob a good idea.  We should ensure any written instuctions
            are also updated to reflect this.
    -   3.4 EOL when 3.6 GA?

\

-   3.5
    -   3.5.2 has been released
    -   We're getting reports of serious memory leak problem with even
        3.5.2 still.  Suggestions?
    -   3.5.3 Tracker
        <https://bugzilla.redhat.com/show_bug.cgi?id=1125231>

\

-   3.6
    -   We haven't done Community Test day yet (due to focus on 3.5.2?)
        -   What's our ETA for this?
    -   Should we push back schedule due to this, or not (yet)?

\

-   Other agenda items
    -   cppcheck fixes nag. We missed 3.5.2 because they have not been
        accepted on master, and now 3.6. We got them in 3.4 so that
        Ubuntu would update to a recent release. This is sad.
        -   master <http://review.gluster.org/8064>, needs +2
        -   release-3.6 <http://review.gluster.org/8351>, nees +1, +2
        -   release-3.5 <http://review.gluster.org/7605>, needs +2
    -   packaging 3.5.2 for Debian
        -   add -dev and -geo-rep sub-packages, anything else?
    -   People are aware of
        <http://download.gluster.org/pub/gluster/glusterfs/static-analysis?>
        -   for anyone who is looking for EasyToFix® bugs (or not so
            easy to fix)
    -   Bugzilla has been updated with new Versions, Target Releases,
        and components
        -   would we want sub-components? E.g. xlator component
            w/ dht,afr,etc.,etc. sub-components?
    -   \[Add your items here\]

\
\
30th July 2014\
\
**Agenda**\
\

-   Roll call
    -   Please fill out your names on the Etherpad (top right) if you're
        on it, so colours can be associated to person's name ;)

\

-   Action items from last meetings
    -   hagarth to branch release-3.6 tomorrow (17th of July) and start
        the qa-release process
        -   Complete
    -   pranithk discuss with vijay about community test days for 3.6
        and its potential conflict with a 3.5.2 beta
        -   tbd
    -   pranithk propose a date for the community test-days of 3.6, and
        whatnot
        -   tbd
    -   pranithk to send a list with components and their assignees -
        soliciting others to contribute too
        -   Is this the data structures documentation email?
    -   lalatenduM send a bug triage email announcing the process, and
        call for volunteers
        -   tbd
    -   pranithk to solicit feedback on who would join the weekly
        meeting when it takes place 2 or 3 hours earlier
        -   tbd
    -   xavih email Humble with the request to add a 'ec' component
        -   complete
    -   JustinClift to add freebsd slave node to Jenkins
        -   Complete
    -   hagarth to send out an email on abandon policy for gerrit
        patches
        -   Is this still relevant and something we need to do?
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   In progress.  Next week.
    -   pranithk & Nithya to write documentation for dht
        -   <http://review.gluster.org/#/c/8240/>
        -   Looks like some disagreement with it.  Will it go in?
    -   JustinClift to set up OSX VM's, for hooking into Jenkins
        -   In progress.  An OSX 10.7.5 VM set up, but the virt
            platform (VirtualBox) seems impressively inefficient.  Going
            to switch it to VMware Fusion first instead, to see if
            that's workable.
        -   Also, since the VM's are not on the public internet, we'll
            likely hook them up to an internal RH Jenkins instance for
            now instead of the public one.  Results will still go to
            public Gerrit though.

\

-   3.4
    -   There was a mem leak patch mentioned by Pranith.  Should we roll
        a 3.4.6 with it, or maybe a 3.4.5-2 rpm?

\

-   3.5.2
    -   Status and ETA?
    -   TBD next week, when Niels is hopefully recovering and available

\

-   3.6
    -   <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Progress report?
        -   Will we be ready for the Community Test Day on 1st August?
            (eg will we have rpms and .deb's available, ppl to test
            them, etc)

\

-   Other agenda items
    -   Results for the poll to change meeting time
        -   JustinClift emailed Prashanth Pai just before the start of
            this meeting, so we'll probably have results for next week
    -   \

\
\
23-July 2014\
\

-   Rescheduled to next week

\
\
16-July 2014\
\
**Agenda**\
\

-   Roll call
    -   ndevos
    -   pranithk
    -   Eco
    -   xavih
    -   semiosis
    -   lalatenduM
    -   ... (please add your name on a new line above)

\

-   Action items from last meeting
    -   JustinClift to add freebsd slave node to Jenkins
        -   (Sometime in the next few weeks?)
        -   &lt;skipped&gt;
    -   hagarth to send out an email on abandon policy for gerrit
        patches
        -   &lt;skipped&gt;
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   WAS: Thinking to do this for the new website.  eg get it
            ready now, but it goes online with the new website
            -   Discuss with Eco
            -   Eco: pending getting the site to a more managed state
    -   pranithk & Nithya to write documentation for dht
        -   work in progress: <http://review.gluster.org/#/c/8240/>
        -   after  accepting the change, improvements will be made
    -   JustinClift to get new cleanup patch finished and merged
        -   WAS: Still in progress
        -   &lt;skipped&gt;
    -   \
-   3.4
    -   3.4.5 beta2
        -   pranithk has a patch that he might like to see included
        -   no general feedback to be given to Kaleb (sorry!)
-   \
-   3.5
    -   3.5.2 eta?
        -   <https://bugzilla.redhat.com/showdependencytree.cgi?hide_resolved=1&id=glusterfs-3.5.2>
        -   1st 3.5.2 beta planned to be released on the 1st of august
-   \
-   3.6
    -   <https://bugzilla.redhat.com/showdependencytree.cgi?hide_resolved=1&id=glusterfs-3.6.0>
    -   has been branched? announcement?
    -   pranithk: branching will happen tomorrow, 17th July
-   \
-   Other Agenda Items
    -   Documenting Gluster internals (pranithk)
    -   Bug triaging taking off:
        <http://www.gluster.org/community/documentation/index.php/Bug_triage>
    -   change of meeting time?
        -   proposal: 3 hours earlier so that Bangalore developers can
            join
        -   acceptable for lpabon and jdarcy (US East Coast)
        -   very early for Eco (US West Coast)
        -   ok for xavih, ndevos (Europe)
        -   AI: pranith + lala follow up
    -   new bugzilla components (ec)

\
**IRC logs:**\

-    <http://meetbot.fedoraproject.org/gluster-meeting/2014-07-16/>

\
\
9-July 2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting
    -   JustinClift to follow up with Rodrigo Gonzalez about the
        Prominent Users page
        -   Done
    -   JustinClift to start the discussion on gluster-infra about
        updating links on the main gluster.org website. re 3.5.x links
        in template & the new Prominent Gluster Users page
        -   Not done, and won't do.  New website should be rolled
            out soon.
    -   JustinClift to add freebsd slave node to Jenkins
        -   Not yet done.  Sometime in the next few weeks.
    -   hagarth to send out an email on abandon policy for gerrit
        patches
        -   Not yet done
    -   hagarth will get initial functional leaderboard online
        -   Initial version online:
            -   <http://employees.org/~vbellur/glusterfs/stats/patches-201406.txt>
            -   <http://employees.org/~vbellur/glusterfs/stats/patches-2014.txt>
            -   <http://employees.org/~vbellur/glusterfs/stats/reviews-201406.txt>
            -   <http://employees.org/~vbellur/glusterfs/stats/reviews-2014.txt>
            -   Vijay will manually update them on 1st of every month
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   Thinking to do this for the new website.  eg get it ready
            now, but it goes online with the new website
            -   Discuss with Eco
    -   JustinClift to get autobuild test for NetBSD functional in
        Jenkins
        -   Do this after 3.6 feature freeze
    -   JustinClift to look into the IPv6 restoring patch
        -   Didn't get this done.  Probably won't either.  Working on
            completely different stuff atm.
        -   Vijay and Niels to sync up on this later
    -   pranithk & Nithya to write documentation for dht
        -   Still in progress.
    -   jdarcy to help pranithk and Nithya with their dht documentation
        -   Done
    -   JustinClift to redirect stderr lines for the regression testing
        (losetup -d) to /dev/null
        -   Not done, but doesn't seem to be a problem any more.
    -   JustinClift to get new cleanup patch finished and merged
        -   Still in progress
    -   Pranith to find out if there's a way to run regression tests on
        a timed basis. Google, lpabon and bennyturns as info sources
        -   Complete - Rolling this out slowly.  Plan is to run FS
            sanity + perf regression daily, individual component
            automation weekly.  FS sanity is currently running, the rest
            will come as I get things stable.

\

-   3.4
    -   3.4.5 beta2
        -   Humble building rpms atm.  Will do blog about them
        -   ETA for release \~20th July

\

-   3.5
    -   3.5.2 eta?
        -   No eta yet.  Still working on this stuff.
        -   <https://bugzilla.redhat.com/showdependencytree.cgi?hide_resolved=1&id=glusterfs-3.5.2>

\

-   3.6
    -   <https://bugzilla.redhat.com/showdependencytree.cgi?hide_resolved=1&id=glusterfs-3.6.0>
    -   Feature freeze date is 12th July
    -   \

\

-   Other Agenda Items
    -   rdma status update
    -   trash translator
    -   proposal to change meeting time

\
\
\
2-July 2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting
    -   JustinClift to follow up with Rodrigo Gonzalez about the
        Prominent Users page
        -   Not done.  Punt to next week.
    -   JustinClift to start the discussion on gluster-infra about
        updating links on the main gluster.org website. re 3.5.x links
        in template & the new Prominent Gluster Users page
        -   In progress.  The website links are done.  gluster-infra
            discussion isn't
    -   JustinClift to add freebsd slave node to Jenkins
        -   Not yet done
    -   kkeithley to review Harsha's FreeBSD CR in Gerrit
        <http://review.gluster.org/#/c/8141/>
        -   done, over and over
    -   hagarth to send out an email on abandon policy for gerrit
        patches
        -   Moved to next week
    -   JustinClift to scan old meetings for pushed back items that are
        now due
        -   Not yet done
    -   hagarth will get initial functional leaderboard online
        -   Will do so this week
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   Going to put it on the wiki, so places can add themselves
            (could go well, could go badly, will find out)
        -   Not yet done though
    -   JustinClift to get autobuild test for NetBSD functional in
        Jenkins
        -   Complete
        -   Still needs discussion on triggering behaviour.  eg blanket
            coverage vs after +1 or +2 or whatever
        -   Lets discuss next week, after we've seen blanket coverage
            run for a while and can see if there's value in it
            -   There's some danger that a bad patch could take out a
                slave node.  This is an existing risk for the smoke
                testing and rpm building scripts anyway (and it would
                take out the master node, not a slave one)
    -   kkeithley to build and tag a beta release for 3.4.5
        -   Complete
    -   hchiramm\_\_ and Lala to build 3.4.5 beta1 rpms for
        download.gluster.org
        -   Complete?
    -   jdarcy to sent reminder to gluster-devel, to remind people that
        reviewing stuff early avoids a big pile-up at the end
        -   Complete
    -   JustinClift to look into the IPv6 restoring patch
        -   Not done
    -   pranithk & Nithya to write documentation for dht
        -   ?
    -   jdarcy to help pranithk and Nithya with their dht documentation
        -   Not yet done
    -   JustinClift to redirect stderr lines for the regression testing
        (losetup -d) to /dev/null
        -   Not yet complete. :/
    -   JustinClift to get new cleanup patch finished and merged
        -   Still in progress
    -   Pranith to find out if there's a way to run regression tests on
        a timed basis. Google, lpabon and bennyturns as info sources
        -   Complete - Rolling this out slowly.  Plan is to run FS
            sanity + perf regression daily, individual component
            automation weekly.  FS sanity is currently running, the rest
            will come as I get things stable.
    -   purpleidea to email gluster-devel and gluster-users about his
        btrfs work in puppet-gluster
        -   Complete

\
3.4\

-   3.4.5
    -   any testing?
    -   3.4.5beta2 on 9 July, Humble will built RPMs

\
3.5\

-   3.5.2
    -   no eta

\
3.6\

-   feature freeze on 5 July
-   help needed reviewing features in gerrit
-   Erasure Coding is on everyone's list
-   looking for klshm's peer ident work to land in gerrit
-   follow major code contributions with an email on
    [mailto:gluster-devel@gluster.org](mailto:gluster-devel@gluster.org)
    or \#gluster-devel on freenode
-   \

\
Other Agenda Items\

-   clienttable expand patch
-   Joseph Fernandez looking for feedback on his Compliance proposal
-   &lt;add your item here&gt;

\
\
\
25-June 2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting
    -   hagarth to send an email to professor in ihep.ac.cn
        -   \[complete?\] Not yet
    -   JustinClift to start the discussion on gluster-infra about
        updating links on the main gluster.org website. re 3.5.x links
        in template & the new Prominent Gluster Users page
        -   Next week
    -   JustinClift to get the Westford lab mac mini doing nightly
        GlusterFS build tests happening (cron). Failure emails to
        gluster-devel I guess
        -   Pushed back 3+ weeks
    -   JustinClift to look into the "other Mac Mini's" we might have
        lying around
        -   Complete.  They're all ancient and low spec.  We'll use the
            one in the Westford lab instead.
    -   JustinClift to discuss Gitorious alternative with JMW when he's
        back from vacation
        -   \[complete?\]
    -   JustinClift to canvas for people to pick up the FreeBSD port
        code and get it merged/working with master
        -   Complete
    -   hagarth to email gluster-users and gluster-devel with the
        details of the new Port Maintainers by tomorrow
        -    Done
    -   JustinClift to think through then wiki-ise what steps we should
        do for getting more thorough beta testing, and draw up likely
        list of candidates to ping directly
        -   Pushing this back a few weeks
    -   JohnMark to initiate conversation about Gluster++ on
        gluster-devel
        -   \[complete?\]
    -   pranithk to add information about EasyFix to the existing
        Developer page (not urgent though)
        -   Pushed back a few weeks
    -   hagarth to send out an email on abandon policy for gerrit
        patches
        -   Pushed to next week
    -   hagarth to start upstream discussion on what to do with old bugs
        -   Pushed back 2 weeks
    -   kkeithley to send a reminder on gluster-devel asking to update
        the 3.4 tracker bug
        -   Done. 
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-June/041152.html>
    -   hchiramm\_ to make blog post about 3.4.4-2 when the rpms are on
        download.gluster.org
        -   Done.
            <http://www.gluster.org/2014/06/glusterfs-3-4-4-2-is-available-now/>
    -   JustinClift to email Pranith to get an update on the 3.5.x show
        stoppers
        -   Complete
    -   ndevos to devise 3.5.1 release timeline upon his return
        -   Complete
    -   3.6 Feature Freeze date is being pushed out two weeks, so dev
        focus on important 3.5 bug fixes can happen
    -   JustinClift will email gluster-devel and gluster-users about the
        3.6 Feature Freeze date being pushed out
        -   Done.
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-June/041155.html>
    -   hagarth to update Planning36 page with new dates
        -   Complete.
            <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   hagarth will get initial functional leaderboard online
        -   Still in progress
    -   JustinClift to get initial GlusterFS Consultants and Support
        Companies page online
        -   Still working on it
    -   JustinClift to set up autobuild test for NetBSD in Jenkins
        -   Still working on it

\

-   3.4
    -   3.4.4-2
    -   3.4.5
        -   Yep
        -   kkeithley to build beta1 tarball soon
        -   Humble and Lala to create beta1 rpms for
            download.gluster.org

\

-   3.5
    -   3.5.1
    -   3.5.2
        -   Tracker bug:
            <https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.5.2>
        -   No ETA yet
    -   3.5.next
        -   To be determined later into the 3.5.2 release cycle

\

-   3.6
    -   Feature Freeze date is 5th July.  That's not far away

\

-   Leaderboard
    -   URL for new leaderboard?
        -   Not yet
    -   Can we add IRC stats
        -   After 1st version is released

\
\

-   Regression Testing
    -   Is new V+2 approach working?

\

-   Other Agenda items
    -   Puppet-Gluster+BTRFS available for testing
        -   Should make it easier for someone to start testing GlusterFS
            with btrfs
        -   <https://github.com/purpleidea/puppet-gluster/tree/feat/btrfs>
    -   \[please add here\]

\
\
18-June 2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting
    -   hagarth to send an email to professor in ihep.ac.cn
        -   Moved to this week
    -   JustinClift or hagarth to ask Rodrigo Gonzalez if he'd like to
        assist with the prominent users page
        -   Done.  No response.  Guessing no interest.
    -   JustinClift to start the discussion on gluster-infra about
        updating links on the main gluster.org website. re 3.5.x links
        in template & the new Prominent Gluster Users page
        -   Moved to this week
    -   JustinClift to get the Westford lab mac mini doing nightly
        GlusterFS build tests happening (cron). Failure emails to
        gluster-devel I guess
        -   Moved to this week
    -   JustinClift to look into the "other Mac Mini's" we might have
        lying around
        -   Moved to this week
    -   JoeJulian to test extra patch on top of 3.4.4 and report
        success/failure
        -   Done.  Patch succeeded.
    -   kkeithley to release 3.4.4-2 (with the extra patch) if
        JoeJulian's testing succeeds
        -   3.4.4-2 rpms being built presently
    -   JustinClift to look into Gitorious alternatives
        -   JustinClift will discuss with JohnMark when he's back from
            vacation
    -   JustinClift to canvas for people to pick up the FreeBSD port
        code and get it merged/working with master
        -   Next week
    -   hagarth to email gluster-users and gluster-devel with the
        details of the new Port Maintainers
        -   Getting done tomorrow
    -   JustinClift to think through then wiki-ise what steps we should
        do for getting more thorough beta testing, and draw up likely
        list of candidates to ping directly
        -   Next week
    -   JohnMark to initiate conversation about Gluster++ on
        gluster-devel
        -   He'll have to do this when back from vaction
    -   pranithk to add information about EasyFix to the existing
        Developer page
        -   Moved until later (unsure when yet)
    -   hagarth to send out an email on abandon policy for gerrit
        patches
        -   Moved to next week
    -   hagarth to start upstream discussion on what to do with old bugs
        -   Status?

\

-   3.4
    -   3.4.4-2
        -   RPM's being build present
        -   Humble will make a blog post about it when the rpms are
            ready

\

-   3.5
    -   3.5.1
        -   ndevos to put together release timeframe upon his return
    -   3.5.2
        -   Status/ETA/etc

\

-   3.6
    -   Feature freeze is in about 1 week
        -   Can we push this back two weeks?  We're receiving some
            pretty serious bug reports for 3.5.x series, but our guys
            can't focus on them due to the rush for 3.6 feature freeze.
            -   Yes, we'll push this back by two weeks
    -   How are we looking?

\

-   Regression testing
    -   Potential v+2 approach 

\

-   Leaderboard
    -   ?

\

-   Other Agenda items

\
\
11-June-2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting(s)
    -   hagarth to send an email to professor in ihep.ac.cn
        -   Moved to next week
    -   pranithk to add information about EasyFix to the existing
        Developer page
        -   Moved to next week
    -   JustinClift to ask Eco when new site is targetted for roll out
        -   Done.
    -   hagarth to work with the team for adding a web page on details
        of prominent community members
        -   In progress.  We can ask Rodrigo Gonzalez if he'd like to
            assist with that.
    -   JustinClift to start the discussion on gluster-infra about
        updating links on the main gluster.org website. re 3.5.x links
        in template & the new Prominent Gluster Users page
        -   Ugh.  Still needs doing.  Move to next week.
    -   JustinClift to report back if Eco will do the Who Wrote
        GlusterFS 3.5 page
        -   Eco's interested.  Most discussion needed. :)
        -   Sample output - <http://ur1.ca/hi5fk>
        -   And also (based on git-dm): <http://ur1.ca/hi5ma>
    -   JustinClift to get the Westford lab mac mini doing nightly
        GlusterFS build tests happening (cron). Failure emails to
        gluster-devel I guess
        -   Not yet done.  Move to next week.
    -   kkeithley\_ to release 3.4.4
        -   Done
    -   ndevos to release 3.5.1 beta2 when the required patches are
        merged
        -   Done on Tuesday.  
    -   JustinClift and hagarth to discuss website schedule
        tomorrow/friday, after progress report from Eco
        -   Done.  Was discussed during conversation on Tue.
    -   kshlm to report on forge alternatives
        -   A good start has been made, but he's focused on 3.6
            deliverables atm.
        -   <https://gist.github.com/kshlm/fd884ae1df1e9b982252>
    -   kkeithley\_ to give JustinClift the details of where the FreeBSD
        port code lives
        -   <https://github.com/cosql/glusterfs>
    -   JustinClift to canvas for people to pick up the FreeBSD port
        code and get it merged/working with master
        -   Not done.  Needs the info from kkeithley
    -   hagarth to email gluster-users and gluster-devel with the
        details of the new Port Maintainers
        -   To be done this week
    -   hagarth to email gluster-devel, reminding them that 3.6.0
        feature freeze is in 2 weeks
        -   Done. 
            <http://supercolony.gluster.org/pipermail/gluster-devel/2014-June/041032.html>
    -   ndevos to check with pranithk and raghug whether the fixes for
        the gfid memory leaks are ready for 3.5.2
        -   Done

\

-   3.4.4
    -   Source and binaries released.
        <https://download.gluster.org/pub/gluster/glusterfs/3.4/3.4.4/>
    -   We don't seem to have written an announcement blog post.  This
        needs doing.
        -   Volunteers? (JustinClift will do it if no-one else wants to)
        -   was waiting for the rpms for Fedora and EPEL before
            announcing, but....
        -   And the automatted build email did go out

\

-   3.5.1 beta 2
    -   Released: \[ndevos\] yes, on Tuesday
    -   Doc patches all in: \[ndevos\] yes, except for a late addition
        without master branch commit (
        <https://bugzilla.redhat.com/show_bug.cgi?id=1095595#c8> )
    -   JustinClift just made a "We need testers 3.5.1 beta2" blog post
        about it on the gluster.org site

\

-   3.5.1
    -   \[ndevos\] 3.5.1 beta2 needs test results
        -   RPMs are available now too. 
            <https://download.gluster.org/pub/gluster/glusterfs/qa-releases/3.5.1beta2/>
    -   \[ndevos\] if nothing is horribly broken, General
        Availability (GA) on Friday or Sunday (ndevos is on holidays
        next week)
    -   \[ndevos\] please add comments related to 3.5.1 in the etherpad

\

-   Gluster++
    -   John Mark to email gluster-devel with the details

\

-   3.6
    -   How are we looking?

\

-   Regression testing
    -   Status update

\

-   Other items
    -   Leaderboard

\
\
4-June-2014\
\
**Agenda**\
\

-   Roll call
-   Action items from last meeting(s)
    -   JustinClift to email gluster-devel and gluster-users, to get
        people testing 3.4.4 beta. We want positive confirmation it's
        good before releasing.
        -   Done.  Initial results back from Ben Turner indicate it's
            workable and we should proceed.
    -   pranithk to email gluster-devel, starting a mail thread about
        "sub-maintainers to publish and curate easy to solve bugs for
        more community involvement". We want a plan of action as the
        result, and we'll take it from there.
        -   Is this the "Initiative to increase developer paritcipation"
            thread?
-   hagarth to start discussion on showcasing Gluster users and
    developers
    -   In progress
-   JustinClift to ask Eco if he has time/inclination to do a "Who Wrote
    GlusterFS 3.5" (using gitdm, etc) in similar vein to the Linux
    version
    -   Done.  Email sent to Eco today, CC gluster-devel.
-   JustinClift to update the rackspace build scripts to enable --debug
    -   Done.
-   JustinClift to discuss with hagarth + Mgmt if a new approach to
    prioritisation is needed
    -   Later this week.
-   JustinClift to stir up beta testers for 3.5.1 beta. eg mailing
    lists, private email, etc
    -   In progress.  No 3.5.1 beta results have come back yet, though
        they are expected from a few places.
-   JustinClift to get the Westford lab mac mini doing nightly GlusterFS
    build tests happening (cron). Failure emails to gluster-devel I
    guess
    -   Not yet done
-   3.4.4
    -   kkeithley will release 3.4.4 shortly
-   3.5.1
    -   op-version issue for backports, needs merging of
        <http://review.gluster.org/7963> in master + new 2-line change
        in release-3.5
    -   possibly one libgfapi patch, and one afr patch that need merging
    -   other than that, looks positive
    -   also <http://review.gluster.org/7978> is wished for
    -   JustinClift emailed gluster-devel and gluster-users asking for
        reviewers
    -   Feedback on 3.5.1 beta1 is no longer as urgent.  Feedback on
        3.5.1 beta2 (once available) will be the next thing. ;)
-   Other items
    -   Website progress update?
    -   Port Maintainers

\
28-May-2014\
\
**Agenda**\
\

-   Roll call
-   Action items from last meeting(s)
    -   jclift to ping kshlm to find out where the gluster forge
        replacement investigation is up to
        -   It's still on kshlm's list, but he hasn't been working on it
            recently
    -   Humble to email gluster-devel with the bullet point list of docs
        still outstanding for 3.5.1, and the ones he's concerned about
        -   Done
    -   hagarth to review the last few patches for 3.4.4 tomorrow
        (22nd May)
        -   Done
    -   kkeithley to release 3.4.4 this week if the patches are good
        -   We need positive confirmation of the 3.4.4 beta release
            being good, before kkeithley will release as 3.4.4 final
    -   pk1 to send daily nag emails on gluster-devel for regression
        test failures
        -   Done.  He'll keep doing this until we're all passing again.
    -   hagarth to update the planning36 page to reflect current status,
        new schedule
        -   new schedule updated. current status TBD.
    -   Humble to update AUTHORS file
        -   Patch submitted, being reviewed
    -   sub-maintainers to publish and curate easy to solve bugs for
        more community involvement. pk1 to lead by example.
        -   pk1 will initiate thread on gluster-devel, and develop plan
            of action from there
    -   hagarth to start discussion on showcasing Gluster users and
        developers
        -   Punted to next week
    -   JustinClift We should consider a "Who Wrote GlusterFS" thing,
        similar to <https://lwn.net/Articles/507986/>
        -   Yes, we'll do this for 3.5 (asking Eco), and 3.6
    -   pk1 to submit mempool disabling patch tomorrow
        -   Done
    -   ndevos to get the bug-updating and release-engineering scripts
        onto the forge
        -   In progress.  "Bugzappers" most likely project name
    -   JustinClift to discuss with hagarth + Mgmt if a new approach to
        prioritisation is needed
        -   Punted to next week
    -   JustinClift to hook some Jenkins slaves into build.gluster.org
        -   ETA today
    -   JustinClift to locate next Etherpad to try. Must be reliable and
        not require accounts for ppl
        -   Done

\

-   3.5.1
    -   waiting for responses from beta testers (mainly)
    -   Justin will stir up trouble/testers for this
-   3.4.4
    -   Need positive confirmation of 3.4.4 beta being ok.  Justin will
        get that initiated via mailing list.
-   3.6
    -   Nothing to report atm
-   OSX
    -   We'll get the Westford lab Mac Mini doing nightly glusterfs
        builds

\
\
21-May-2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting(s)
    -   JustinClift to discuss with hagarth + Mgmt if a new approach to
        prioritisation is needed
        -   In progress
    -   JustinClift to hook some Jenkins slaves into build.gluster.org
        -   In progress
    -   JustinClift to locate next Etherpad to try. Must be reliable and
        not require accounts for ppl
        -   <https://public.pad.fsfe.org> to be tried next

\

-   3.5.1
    -   <https://bugzilla.redhat.com/showdependencytree.cgi?hide_resolved=1&id=glusterfs-3.5.1>
    -   hchiramm: How's the documentation for 3.5.1 going?
    -   ndevos: How are the non-documentation patches for 3.5.1 going?

\

-   3.4.4
    -   kkeithley: How are the patch reviews for this going?
    -   tracker BZ <https://bugzilla.redhat.com/show_bug.cgi?id=1095324>
        -   1 Ubuntu code audit results (blocking inclusion in Ubuntu
            Main repo):
            -   <https://bugzilla.redhat.com/show_bug.cgi?id=1086460>
            -   <http://review.gluster.org/#/c/7583/>
            -   (also <http://review.gluster.org/#/c/7605/> for 3.5.1)
        -   2 ~~Addition of new server after upgrade from 3.3 results in
            peer rejected:~~
            -   change abandoned in gerrit, dropping
        -   3 ~~Disabling NFS causes E level errors in nfs.log:~~
            -   merged
        -   4 ~~Stick to IANA standard while allocating brick ports:~~
            -   <https://bugzilla.redhat.com/show_bug.cgi?id=1095596>
            -   I suspect this was actually intended for 3.3.x???
        -   <http://review.gluster.org/#/c/6737/>
            -   Has been reviewed, just needs merging, xavih will
                resubmit w/ new BZ
                <https://bugzilla.redhat.com/show_bug.cgi?id=1099955>

\

-   Failing regression tests progress update
    -   \

\

-   Other items
    -   3.6
    -   NetBSD & OS X Port maintainers
    -   Engaging Community Developers for patch review?
    -   Gluster Forge project for bug-updating and release-engineering
        scripts?

\
\
14-May-2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting(s)

\

-   3.5.1
    -   How are the docs for 3.5.1 looking?
    -   Progress with slipping alpha/rc?

\

-   3.4.4
    -   Progress with slipping alpha/rc?
    -   tracker BZ <https://bugzilla.redhat.com/show_bug.cgi?id=1095324>
        -   1 Ubuntu code audit results (blocking inclusion in Ubuntu
            Main repo):
        -     <https://bugzilla.redhat.com/show_bug.cgi?id=1086460>
        -     <http://review.gluster.org/#/c/7583/>
        -     (also <http://review.gluster.org/#/c/7605/> for 3.5.1)

\

-   Addition of new server after upgrade from 3.3 results in peer
    rejected:
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1090298>
    -   <http://review.gluster.org/#/c/7729/>

\

-   Disabling NFS causes E level errors in nfs.log:
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1095330>
    -   <http://review.gluster.org/#/c/7699/> 

\

-   Stick to IANA standard while allocating brick ports
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1095596> 

\

-   3.6

\

-   Failing regression tests
    -   Should we setup some Jenkins slave nodes in Rackspace for now,
        until on-demand-launching solution is working?

\
**Other items**\
\

-   Justin broke build.gluster.org overnight.  Sorry. :(

\

-   Google Docs is a lot harder to work in than Etherpad
    -   Tab stops all over the damn place (inconsistent)
    -   Should we look for an Etherpad solution again?
        -   yes please, anything but google products.

\
\
7-May-2014\
\
**Agenda**\
\

-   Roll call 
-   Action items from last meeting(s)
    -   How are the docs for 3.5.1 looking?
        -   Progressing, not yet ready
        -   Keep this on agenda item
    -   3.5.1
        -   tentative alpha (?) on 14 May
    -   3.4.4
        -   tracker BZ
            <https://bugzilla.redhat.com/show_bug.cgi?id=1095324>
            -   <https://bugzilla.redhat.com/show_bug.cgi?id=1095330>
                -   <http://review.gluster.org/7699>
            -   <https://bugzilla.redhat.com/show_bug.cgi?id=1086460>
                -   <http://review.gluster.org/7583>
        -   tentative beta on 14 May, need reviews of above two changes
    -   3.6
    -   Failing regression tests

\
**Other items**\
\
\
30-Apr-2014\
\
**Agenda**\
\

-   Roll call 
-   Action items from last meeting(s)
    -   How are the docs for 3.5.1 looking?
        -   Progressing, not yet ready
        -   Keep this on agenda item
    -   ~~kkeithley to discuss the EL5 signing key~~
        -   I haven’t done anything, el5 RPMs on download.gluster.org
            are still unsigned
        -   Lets drop this item for now, as its not urgent
    -   ~~3.5.1~~
        -   Tentative date of 14th May
    -   ~~3.6~~
        -   Feature free schedule moved back 2 weeks
    -   ~~Scaling CI/ Failing regression tests~~
        -   To be discussed on gluster-devel

\
**Other items**\
\

-   someone besides me (kkeithley) needs to pay attention to
    build.gluster.org regressions stalling/failing due to broken
    loopback devices, broken mounts, core files in /, etc  (just saying)
-   comments on logging enhancements (raghug)

\
\
23-Apr-2014\
\
**Agenda **\

-   Roll call
-   Action items from last meeting(s)
    -   jclift to ping kshlm to find out where the gluster forge
        replacement investigation is up to
        -   kshlm has been out sick. Will resume working on it
    -   kkeithley to discuss the EL5 RPM signing key
        -   discussion didn’t happen. Need to add (?) a DSA key in
            addition to the RSA key and figure out how to use one or the
            other when signing.
    -   ndevos to Send email to devel mailing list, to clarify "when a
        release is done, when should bugs get closed?"
        -   mail sent, 280+ bugs were closed after 3.5.0 release
    -   How are the docs for 3.5.0 looking?
        -   did we get everything or do we still have miles to go?
            -   tracker bz blocker
                <https://bugzilla.redhat.com/showdependencytree.cgi?hide_resolved=1&id=glusterfs-3.5.1>
            -   jdarcy will chase some new feature authors
            -   lalatenduM, kasturi, dbruhn, ccapriotti, atinmu will
                produce a browseable admin guide from our repo
-   Have we chased down the memory leak issue affecting NetBSD?
    -   NetBSD Fuse problem?
        -   no longer reproduceable
-   Gluster got accepted into GSOC
    -   vipulnayyar’s project, glusterfs-iostat, was accepted for GSOC14

\

-   Documentation update
-   GlusterFS & OpenStack
    -   anyone here this time?
        -   apparently not, delete from agenda for next meeting

\

-   Other agenda items
    -   Question about thin-p
        -   anyone remember what this was about?
            -   msvbhat answered purpleidea’s question
    -   question for bala about Version in a build.  pkg-version has
        strange version when building the head of master
        -   kkeithley to ping Bala about this.
-   Addition of sub-maintainers
    -   more maintainers to merge upstream faster
        -   release-maintainers for releases
            -   kkeithley on release-3.4.x
            -   ndevos nominated for release-3.5.x and accepted
        -   sub-maintainers for modules with lots of activity
            -   hagarth will send proposal email to gluster-devel

\
\
09-Apr-2014\
\
**Agenda **\
\

-   Roll call
-   Action items from last meeting(s)
    -   hagarth to send out an email on abandon policy for
        gerrit patches.
        -   Not yet done
    -   hagarth to start upstream discussion on what to do with old bugs
        -   Not yet done
    -   johnmark to start the conversation with the docs team about
        getting docs ready for 3.5 release
        -   JMW: “Not going to happen”
    -   johnmark to send note to gluster-devel reminding devs about
        feature docs and tests
        -   no email seen
    -   jclift to send out email on mailing lists around
        3.5 documentation.
        -   To be Done (after the meeting)
    -   semiosis will add java projects to jenkins
        -   No longer needed, as semiosis has travis-ci working instead
    -   msvbhat to send draft of new geo-rep docs to interested ppl.
        purpleidea is one such
        -   Done
    -   semiosis to look into getting samba-vfs in ubuntu
        -   In progress
    -   semiosis to email gluster-devel with progress status of Gluster
        in Ubuntu main
        -   semiosis will ping them again today
    -   kshlm to investigate Gluster Forge replacement options
        -   Looking into the alternatives and building a list of them
            with pros/cons. Will send out a mail with it once done and
            the community can vote.
        -   <https://gist.github.com/kshlm/fd884ae1df1e9b982252>
    -   jclift to investigate getting more storage for build.gluster.org
        -   We should migrate build.gluster.org to a new VM in
            Rackspace, where we can add additional storage easily as
            needed
        -   +1 agreed \[LP\]
        -   Done.

\

-   3.5.0
-   How are the docs for 3.5.0 looking?
    -   Not sure, needs to be looked into
-   Have we chased down the memory leak issue affecting NetBSD?
    -   NetBSD Fuse problem?
-   We need to get the patch for BZ 1077159 backported to 3.5.0
-   Varun submitted a patch to master which looks fine.  Just needs one
    for 3.5 now
-   <http://review.gluster.org/#/c/7380/>

\

-   3.4.3
-   Shipped?
    -   It did. Announcements were made on twitter, email, and IRC.
        -   glusterpackager has wrong kind of key to sign el5 RPMs
            with though.

\

-   Documentation update
-   GlusterFS & OpenStack
    -   No-one present who proposed this

\

-   Other agenda items
    -   Postpone next week meeting because of summit?
        -   Yep
    -   Question about thin-p
-   \[Please add them here :)\]

\
\
02-Apr-2014\
\
**Agenda**\
\

-   Roll call
-   Action items from last meeting(s)
    -   hagarth to send note to gluster-devel, that patches older than 1
        year will be abandoned
        -   To Be Done
        -   <http://review.gluster.org/#/q/status:open+project:glusterfs+age:1y,n,z>
    -   semiosis will add java projects to jenkins
    -   jclift to do a live webcast with johnmark talking about
        glusterflow!
        -   Not this week after all.  jclift is deeply buried in other
            things
    -   ~~jclift\_ and johnmark to update guidelines on community
        standards~~
        -   ~~Still not done :/~~
    -   msvbhat to send draft of new geo-rep docs to interested ppl.
        purpleidea is one such
        -   In progress
    -   msvbhat to create screencast of geo-rep. Would like suggestions
        on what content to include.
        -   To Be Done
    -   ~~dlambrig to investigate Google Docs as a replacement
        for Etherpad. Can people collaborate without signing in is an
        important point.~~
        -   Done
        -   We'll use Google Docs for next week's meeting to see what
            it's like in practise
    -   ~~johnmark and jclift to discuss the Community Standards item
        offline~~
        -   Not done
    -   ~~jclift to put the code for spinning up new Rackspace vms on
        the Forge~~
        -   Done
            -   <https://forge.gluster.org/glusterfs-rackspace-regression-tester/glusterfs-rackspace-regression-tester>
            -   Development is happening on the "script\_refactoring"
                branch atm.  Master is kind of old.  jclift will
                merge (--squash) the script\_refactoring branch to
                master soon (prob later today)
        -   Consistent regression test failures when run on Rackspace. 
            Seems something to do with being run via cloud-init
            /bin/bash without a tty (looking into it)
        -   Converting the test running scripting to use
            glusterfs-puppet might be a better approach
    -   johnmark to start the conversation with the docs team about
        getting docs ready for 3.5 release
        -   Still to be done
    -   johnmark to email gluster-devel reminding feature owners that
        3.5 will not be released until the 3.4 & 3.5 feature pages have
        at least basic user level docs
        -   Still to be done
    -   semiosis to look into getting samba-vfs in ubuntu
        -   \
    -   semiosis to email gluster-devel with progress status of Gluster
        in Ubuntu main
    -   kshlm to investigate Gluster Forge replacement options
        -   Looking into the alternatives and building a list of them
            with pros/cons. Will send out a mail with it once done and
            the community can vote.
        -   <https://gist.github.com/kshlm/fd884ae1df1e9b982252>
    -   jclift to ask Avati where build.gluster.org is hosted, and try
        to get more storage allocated
        -   Email sent to Avati today (2nd Apr), gluster-infra CC'd
    -   ~~jclift to find out who the new hire in BLR is that could do
        the RPM packaging for Fedora and download.gluster.org~~
        -   Humble Chirammal &lt;hchiramm@redhat.com&gt; is the new hire

\

-   3.5.0
    -   How are the docs for 3.5.0 looking?
    -   Have we chased down the memory leak issue affecting NetBSD?
    -   We need to get the patch for BZ 1077159 backported to 3.5.0
        -   Varun submitted a patch to master which looks fine.  Just
            needs one for 3.5 now
            -   <http://review.gluster.org/#/c/7380/>

\

-   3.4.3
    -   ready to ship?
    -   <http://review.gluster.org/#/c/7360/> ?
        -   <http://supercolony.gluster.org/pipermail/gluster-users/2014-March/039691.html>
        -   Might be way too late. ;)\\
        -   yes, I think it's too late. This has dragged on long enough,
            and it can be worked around in the fedora packaging
    -   Ship it!

\

-   Documentation update
    -   GlusterFS & OpenStack

\

-   Other agenda items
    -   \[Please add them here :)\]

\
\
26-Mar-2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting(s)
    -   review notes from last week:
        <http://meetbot.fedoraproject.org/gluster-meeting/2014-03-19/gluster-meeting.2014-03-19-15.01.html>
    -   hagarth to send note to gluster-devel, that patches older than 1
        year will be abandoned
        -   Not done yet.  If it's not done by next week, we'll either
            drop it or ask someone else to do it
    -   ~~jclift will ping lpabon to find out if he's the owner of the
        new Jenkins instance in Rackspace~~
        -   Done
    -   ~~jclift will put semiosis in touch with whoever the owner of
        the new Jenkins instance is, so he can get an account~~
        -   Done
    -   semiosis will add java projects to jenkins
        -   To be done
    -   ~~lalatenduM to find out if we have docs available for geo-rep
        in 3.5~~
        -   Done
    -   ~~msvbhat to find out if the porting of geo-rep docs from RHS to
        upstream is already underway~~
        -   Done
    -   ~~lala to find the bug for the xlator .so.0.0.0 and inform
        ndevos so he can fix it~~
        -   Done
    -   ~~lalatenduM To do a review of Atin's patch~~
        [~~http://review.gluster.org/\#/c/7292/~~](http://review.gluster.org/#/c/7292/)
        -   Done
    -   jclift to find a more stable Etherpad than TitanPad
        -   Not done.  dlambrig looking into Google Docs instead.
        -   Other potentials are:
            -   <http://meetingwords.com>
            -   <http://collabedit.com>
    -   ~~kshlm will look into the review of~~
        [~~http://review.gluster.org/\#/c/6737/2~~](http://review.gluster.org/#/c/6737/2)
        ~~so we can get it into 3.4.3~~
        -   Done
    -   ~~kshlm to talk to pk about +2'ing the patches for bug 859581~~
        -   Done
    -   jclift to do a live webcast with johnmark talking about
        glusterflow!
        -   Should be feasible for next week, now that Glupy patch has
            been merged
    -   jclift\_ and johnmark to update guidelines on community
        standards
        -   Not done yet.  If it's not done by next week, we'll either
            drop it or someone else will do it.
    -   lalatenduM + purpleidea to try setting up Rackspace vm's for
        automatic testing using puppet-gluster
        -   In progress.  Likely to take a while longer.
    -   ~~jclift will include lpabon in the jenkins testing stuff~~
        -   Done
    -   ~~several new xlators (encryption, cdc, changelog, prot\_client,
        prot\_server, reddir-ahead, dht) have .so.0 and .so.0.0.0 in
        both release-3.5 and master branch~~
        -   Done

\

-   3.5
    -   We don't seem to have user docs for the new features in 3.5.  We
        shouldn't release 3.5 until that's fixed.
    -   We don't seem to have user docs for the features in 3.4 either
        (that are also in 3.5).  We shouldn't release 3.5 until the 3.4
        features in it have docs too.

\

-   3.4
    -   <http://review.gluster.org/#/c/6737> has received +2
        (thanks Jeff) but the  matching fixes for release-3.5 and
        master,  <http://review.gluster.org/6736> and
        <http://review.gluster.org/5075> respectively, also still need
        +2 and merged. I am still reluctant to take this fix  into
        release-3.4 unless I'm certain the corresponding fixes will also
        be  taken into release-3.5 and master. This is going on 3+ weeks
        now!
    -   Late-breaking:
        <https://bugzilla.redhat.com/show_bug.cgi?id=1081018>! Not
        strictly required for release, kkeithley can fix it in
        Fedora-SCM dist-git
    -   Otherwise I'm ready to do beta2, and release a while later
    -   Inclusion in Ubuntu Main repository
        -   semiosis continues to bug the ubuntu team

\

-   Other agenda items
    -   Gluster Forge: upgrade gitorious or switch to gitlab
        -   kshlm to look into alternatives, then email gluster-devel
    -   / on build.gluster.org keeps filling up. cores in /, large
        /var/log/httpd/access\*, and regression, smoke, and rh-bugid
        build results are the biggest causes. :-(
        -   Sounds appropriate for discussion on gluster-infra
    -   Do we have someone to take over RPM packaging for Fedora and
        download.gluster.org?
        -   hagarth said a new hire came on board in BLR who could
            do that.

\
\
19-Mar-2014\
\
**Agenda**\
\

-   Roll call
    -   Kaleb is travelling, will not be attending

\

-   Action items from last meeting(s)
-   review notes from 2 wks ago:
    <http://lists.nongnu.org/archive/html/gluster-devel/2014-03/msg00008.html>
    -   ~~lalatenduM to set up bug triage process page in wiki~~
        -   Done
    -   jclift\_ and johnmark to update guidelines on community
        standards
        -   Still not done
    -   hagarth to send out a note on abandoning patches over 1yo
        -   Still not done.  New action on hagarth for this
    -   ~~jclift to get the Rackspace info and credentials from lpabon +
        johnmark~~
        -   Done
    -   ~~jclift to give the Rackspace credentials to lalatenduM +
        purpleidea so they can setup the Gluster puppet rackspace
        testing stuff~~
        -   Done
    -   lalatenduM + purpleidea to try setting up Rackspace vm's for
        automatic testing using puppet-gluster
        -   In progress
    -   jclift will include lpabon in the jenkins testing stuff
        -   In progress
    -   ~~msvbhat Will email Vijay to find out where the geo-replication
        fixes for beta3 are up to, and try to get them into 3.5.0 beta4
        if they're not already~~
        -   Done
    -   several new xlators (encryption, cdc, changelog, prot\_client,
        prot\_server, reddir-ahead, dht) have .so.0 and .so.0.0.0 in
        both release-3.5 and master branch
        -   In progress

\

-   ~~3.6~~
    -   ~~Planning page:~~
        [~~http://www.gluster.org/community/documentation/index.php/Planning36~~](http://www.gluster.org/community/documentation/index.php/Planning36)
    -   ~~Go/No-go meeting to be scheduled next week - AI: Vijay~~
    -   What is this agenda item about?  We didn't know

\

-   3.5.0
    -   Should be out sometime in the next two weeks
    -   Looking for reviewers for Atin's patch, which stops CLI
        remove-brick command from defaulting to commit-force
        -   [~~http://review.gluster.org/\#/c/7292/~~](http://review.gluster.org/#/c/7292/)
            -   Lala will do a review
    -   There still seems to be a memory leak issue, as reported by
        Emmanuel Dreyfus
        -   We're open to ideas on how to solve this one

\

-   3.4.3   (Planned for release later this week? Everyone okay
    with that?)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=859581>,
        <https://bugzilla.redhat.com/show_bug.cgi?id=1066689>  
        -   (still needs one more review for +2,
            <http://review.gluster.org/6737)> 
            -   if no review soon I'll drop it
            -   There's a 2nd +1 review on there, but it doesn't seem to
                have been merged yet
    -   [~~https://bugzilla.redhat.com/show\_bug.cgi?id=1041109~~](https://bugzilla.redhat.com/show_bug.cgi?id=1041109)
        ~~(Susant can reproduce.) ~~
        -   ~~No Fix, dropping!~~
    -   [~~https://bugzilla.redhat.com/show\_bug.cgi?id=977492~~](https://bugzilla.redhat.com/show_bug.cgi?id=977492)
        ~~?  Requested by Yang Feng on gluster-users the other day BZ
        1008301 is the upstream
        (~~[~~http://review.gluster.org/\#/c/6696~~](http://review.gluster.org/#/c/6696)~~,
        '~~
        -   ~~backport to 3.4 is more than a bugfix, dropping!)~~
        -   Is there any chance we could get it into 3.5.0?
            -   It's already in 3.5.0 and master.
    -   see 05-Mar-2014 minutes below for the changes that are in

\

-   Other Agenda items?
    -   <http://glusterflow.org> is live.  Just saying. :)
    -   Introduce myself (RJ, GSoC proposal guy :) )

\
\
12-Mar-2014\
\

-   The time slot was used for the GlusterFS 3.6 Planning Meeting
    instead of the weekly Community Meeting.

\
\
05-Mar-2014\
\
**Agenda**\
\

-   Roll call

\

-   Action items from last meeting
    -   ~~hagarth to consider new rpm packaging for 3.5~~
        -   Seems resolved
    -   ~~hagarth to start a thread on review of snapshot patch~~
        -   Rajesh has sent a mail go gluster-devel on 21st Feb
    -   ~~kkeithley to look into rpm.t failure~~
        -   Root cause found/fixed by Niels
    -   lalatenduM to set up bug triage process page in wiki
        -   Still Working on it. Will complete it this week
    -   jclift\_ and johnmark to update guidelines on community
        standards
        -   Still outstanding
    -   hagarth to send out a note on abandoning patches over 1yo
        -   Still outstanding

\

-   Reminder about build.gluster.org
    -   The reason for the "Transport endpoint is not connected" spam in
        regression tests apparently resulting in random regression
        failures is...
        -   Someone had created a bunch of device mapper (dm) volumes
            tied to loop devices for snapshot testing???  Is this a
            broken test?
            -   How does that lead to Transport endpoint is not
                connected error? :)

\

-   Scaling jenkins infrastructure
    -   A new member of the Red Hat OSAS team, Michael Scherer, may have
        time to help set up new regression testing infrastructure on
        Rackspace, using the Gluster credentials
        -   Who has the Rackspace credentials for Gluster, and what are
            our limits/expectations around using them?
            -   eg is there a budget range, max instances, etc?
    -   and we also have substantial (40+) machines coming on line at
        Red Hat to use for this.

\

-   3.5.0
    -   beta4 to be out this week
    -   Feedback on geo-replication and quota testing awaited - AI:
        Vijay

\

-   3.4.3
    -   Tracker BZ:
        <https://bugzilla.redhat.com/show_bug.cgi?id=1060259> 
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=841617> (merged)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1057264> (merged)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1057846> (merged)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=859581>,
        <https://bugzilla.redhat.com/show_bug.cgi?id=1066689>  (needs +2
        review, <http://review.gluster.org/6737)>
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1019095> (needs +2
        review, <http://review.gluster.org/#/c/6471)>
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1041109> (needs a
        fix, Susant can reproduce.)
    -   ??? <http://review.gluster.org/#/c/6696/> 
        (<https://bugzilla.redhat.com/show_bug.cgi?id=1008301)> needs
        backport to 3.4 (and 3.5 too)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=977492> ?
        -   Requested by Yang Feng on gluster-users the other day
            -   I believe 1008301 is the upstream BZ related to 977492.
                No?

\

-   3.6
    -   Planning page:
        <http://www.gluster.org/community/documentation/index.php/Planning36>
    -   Go/No-go meeting to be scheduled next week - AI: Vijay

\

-   Libgfapi needs demo examples for accessing GlusterFS volumes
    -   At least for C
        -   What about glusterfs/api/examples/glfsxmp.c ? I thought it
            is an example
    -   Hopefully each of the language bindings (3 x Java projects,
        Python, Ruby) can add examples to their project/website pages
        too

\

-   Other Agenda items?
    -   <http://glusterflow.org> is live.  Just saying. :)
    -   Seems no demand for geo-rep on EL5.  jclift will confirm with
        geo-rep maintainer that it's ok to exclude building it there,
        then submit patch to do that.

\
\
26-Feb-2014\
\
cancelled\
\
\
19-Feb-2014\
\
Agenda\

-   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2014-02-12/gluster-meeting.2014-02-12-15.00.html>
-   3.5.0
    -   Beta
    -   Blockers
        -   <https://bugzilla.redhat.com/show_bug.cgi?id=1049981>
    -   Test Week
    -   RPM packaging changes?
        -   <http://lists.nongnu.org/archive/html/gluster-devel/2014-02/msg00163.html>
-   3.4
    -   Tracker BZ:
        <https://bugzilla.redhat.com/show_bug.cgi?id=1060259> 
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1041109> (needs a
        fix, Susant can reproduce.)
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=859581>  (needs +2
        review, <http://review.gluster.org/6737)>
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=841617>
        (<http://review.gluster.org/6873>, regression failure)
-   3.6
    -   Review of snapshot patches
-   4.0
    -   Stripe changes to 3.6?
-   Open Discussion
    -   Scaling jenkins infrastructure
        -   Regression testing on master seems to be broken at rpm.t?
        -   eg:
            -   <http://build.gluster.org/job/regression/3587/console>
            -   <http://build.gluster.org/job/regression/3588/console>
    -   Bug triage guidelines
    -   Mailing list vs IRC for "binding" stuff
        -   jclift is noticing discussions that happen only in IRC,
            affecting Gluster technically (eg merging geo-rep rpm into
            gluster-server).  Shouldn't stuff like this be done on
            -devel mailing list? (or at least followed up there after
            discussion on IRC)
    -   Policy on build breakers in git
        -   eg should we revert/fix on discovery, or is it ok to leave
            broken for a few days?
        -   <https://bugzilla.redhat.com/show_bug.cgi?id=1066385>
    -   Patch queue cleanup.  There are open patches in Gerrit going
        back to May 2012.
        -   This is concerning.

\
\
12-Feb-2014\
\
Agenda\

-   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2014-02-05/gluster-meeting.2014-02-05-15.00.html>
-   3.5.0
    -   Beta
    -   Blockers
    -   Test Week
-   3.4
    -   Tracker BZ:
        <https://bugzilla.redhat.com/show_bug.cgi?id=1060259> 
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=1041109>
    -   <https://bugzilla.redhat.com/show_bug.cgi?id=859581>
-   3.6
    -   Proposal freeze schedule
-   4.0
-   Discussion on Xavi's proposal
    -   <http://lists.gnu.org/archive/html/gluster-devel/2014-02/msg00004.html>
-   Open Discussion
    -   GSOC
    -   Storage SIG in CentOS
    -   3.3 EOL?

\
\
05-Feb-2014\
\
Agenda\

-   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2014-01-29/gluster-meeting.2014-01-29-15.00.html>
-   GlusterFlow
    -   NFS in Gluster repo is broken atm. :(
-   3.5.0
    -   Beta
    -   Blockers
    -   Test Week progress
    -   Samba vfs plugin packaging
-   3.4
    -   Tracker BZ:
        <https://bugzilla.redhat.com/show_bug.cgi?id=1060259> 
-   3.6
-   4.0
-   Open Discussion

\
29-Jan-2014\
\
Agenda\

-   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2014-01-22/gluster-meeting.2014-01-22-15.00.html>
-   3.5.0
    -   Beta
    -   Blockers
    -   Test Week progress
-   3.4
-   3.6
-   Bug triage process
    -   supportability
-   Open Discussion
    -   \

\
22-Jan-2014\
\
Agenda\

-   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2014-01-15/gluster-meeting.2014-01-15-15.00.html>
-   3.5.0
    -   Beta
    -   Blockers
-   3.4
    -    fix <https://bugzilla.redhat.com/show_bug.cgi?id=976750> for
        3.4.3
-   3.6
-   Bug triage
-   Open Discussion
    -   \

\
15-Jan-2014\
\
Agenda\

-   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2014-01-08/gluster-meeting.2014-01-08-15.01.txt>
-   3.5.0
    -   Beta
    -   Blockers
-   3.4.3
-   3.6 planning
    -   Volume Snapshots
-   Puppet - Gluster - Vagrant
    -   <https://ttboj.wordpress.com/2014/01/08/automatically-deploying-glusterfs-with-puppet-gluster-vagrant/>
-   Open Discussion
    -   Web forum integrated with emails

\
\
8-Jan-2014\
\

-   Agenda
    -   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2013-12-18/gluster-meeting.2013-12-18-15.0http://meetbot.fedoraproject.org/gluster-meeting/2014-01-08/gluster-meeting.2014-01-08-15.01.txt0.html>
-   3.5.0
    -   Beta
    -   Blockers & Schedule
-   3.4.3
-   Release management strategy
    -   RPMs
    -   Other packages
    -   Nightly/weekly builds
-   3.6 planning
-   Open Discussion
    -   Gluster Docs Project and documentation standards:
        <https://forge.gluster.org/gluster-docs-project>

\
\
18-Dec-2013\
\

-   Agenda
    -   Rollcall & AI follow up
    -   review last week's notes: 
        -   <http://meetbot.fedoraproject.org/gluster-meeting/2013-12-11/gluster-meeting.2013-12-11-15.01.html>
-   3.5.0
    -   Beta
    -   Blockers & Schedule
-   3.4.2
-   Backward compatibility
-   3.6 planning
-   Open Discussion

\
\
11-Dec-2013\
\

-   Agenda
    -   Rollcall & AI follow up
        -   ndevos, hagarth, johnmark, avati, technicool, kkeithley
        -   review last week's notes: 
            -   <http://meetbot.fedoraproject.org/gluster-meeting/2013-12-04/gluster-meeting.2013-12-04-15.01.html>
    -   3.5.0
        -   Beta go/no-go
        -   Pending patches
        -   Documentation
    -   3.4.2
    -   Support for releases
    -   Open Discussion

\
4-Dec-2013\
\

-   Agenda
    -   Follow up of action items
    -   3.5 
        -   Pending patches
        -   Test Day
        -   Documentation
    -   3.4.2
    -   Open Discussion

\
Some notes:\
\

-   AI's still some to-dos left
-   3.5:
    -   planning page updated:
        <http://www.gluster.org/community/documentation/index.php/Planning35>
    -   \

\
\
27-Nov-2013\
\

-   Agenda:
    -   Meeting Schedule
    -   3.5 release updates
        -   Schedule
        -   Testing
        -   Documentation
    -   3.4.2
    -   Open Discussion

\
Notes:\
\
- 3.5 branched\
    Can be built (and run) starting November 29\
    - vbellur: features that made it to 3.5, we need to have test cases
defined in the \
     appropriate feature pages so that everybody can give it a spin\
         - feature owners NEED TO DEFINE THEIR OWN TEST CASES\
- first test day will be Dec. 6\
- 3.5 release schedule pushed back by one week, update web page\
\
3.4.2:\
- spinning up 3.4.2qa1 test release\
- identifying more patches to backport/merge\
    - see
<http://www.gluster.org/community/documentation/index.php/Backport_Wishlist>\
    - post your patch merge wishlist there\
   -  target date for 3.4.2 release is Dec. 10\
\