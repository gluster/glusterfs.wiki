# Gluster Community Meeting

- Date : 2017-01-04
- Host : kshlm
- Logs :
  - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-01-04/gluster_community_meeting_20170104.2017-01-04-12.00.html
  - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-01-04/gluster_community_meeting_20170104.2017-01-04-12.00.txt
  - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-01-04/gluster_community_meeting_20170104.2017-01-04-12.00.log.html

## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time : For meetings 30th March (2016) and later
  - 12:00  UTC
  - or in your local shell/terminal: `date -d "12:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

### Open floor

- STM and backports [Shyam]
    - I see that a lot of patches are being backported to the STM release (i.e 3.9). I assumed that we backport only those that users ask for as they try out the STM to give us feedback. Would like to discuss this in the meeting today.
    - [shyam] STM is not for production, so shouldn't be getting backports until a user asks
    - [everyone else] STM is a stable release. So it should get backports. (Though its only for 3 months)
- A common location for testing-tools [Shweta]
    - QE tests being ported upstream with Glusto use some custom tools
    - They need to be provided from a well known location owned by the community
    - Currently, one tool (arequal) is being hosted in copr at https://copr.fedorainfracloud.org/coprs/nigelbabu/arequal/
    - Most of the tools have upstream packages, with the exceptions being arequal and smallfiles
    - arequal is gluster specific, so needn't be provided by distributions
        - Could be pulled into and pacakged with gluster itself
        - Already present under `tests/utils`
        - Bug opened to include arequal https://bugzilla.redhat.com/show_bug.cgi?id=1410100
    - smallfiles is useful enough to be packaged in distributions
- Developer workflow problems [nigelb]
    - The Facebook contribution has highlighted that our current workflow is non-ideal. This is also obvious at every release.
    - The tests need to run faster or needs to be less intermittent.
    - I'm happy to help in terms on infra, but I'd love pointers from people who've sped this up in the past (rtalur's setup?).
    - Regression tests take 4+ hours to run, fail intermittently, frustrate devs, bad for newcomers
    - Need to cut down time patches spend waiting on regression runs
    - Can speed up by running tests in parallel on multiple machines
        - Still, intermittent failures frustrate
    - Do away with per patch/review regression tests altogether. Run regression tests periodically on each branch
        - Intermittent failures need to be fixed for this to work
    - Get rid of noisy tests, which are about half the tests, and run the remaining in parallel per patch
        - Run the noisy tests periodically
    - For now, try to get parallel runs working. Will help figure out and fix intermittent failure faster, and get data for noisy tests.
    - To speed up fixes to intermittent failures, bugs will be filed based on fstat.gluster.org stats, every 2 weeks.

#### Next weeks meeting host

- kshlm

## Updates

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from last week


- Discuss participation in the meetings in January.
    - Carryover to January

### Releases

#### GlusterFS 4.0

- Tracker bug : https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0
- Roadmap : https://www.gluster.org/community/roadmap/4.0/
- Updates:
    - GD2
        - New release GlusterD2 v4.0dev-4
        - More details on the work done at https://www.gluster.org/pipermail/gluster-devel/2017-January/051805.html

#### GlusterFS 3.10

- Maintainers : shyam, kkeithley, rtalur
- Next release : 3.10.0
    - Target date: February 14, 2017
- Release tracker : https://github.com/gluster/glusterfs/milestone/1
- Updates:
  - Feature list frozen, link as above
  - Branching date: 17th Jan, 2017 (~4 weeks prior to the release date of 14th Feb, 2017)
  - Feature readiness checkpoint will be done around 3rd/4th Jan, 2017
  - Call out: Feature specs need reviews and closure (will be sending a mail regarding the same)
  - Reference mail: http://www.gluster.org/pipermail/gluster-devel/2016-December/051674.html

#### GlusterFS 3.9

- Maintainers : pranithk, aravindavk, dblack
- Current release : 3.9.0
- Next release : 3.9.1
  - Release date : 20 January 2017
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.1 (doesn't exist)
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1
- Roadmap : https://www.gluster.org/community/roadmap/3.9/
- Updates:
  - _None_

#### GlusterFS 3.8

- Maintainers : ndevos, jiffin
- Current release : 3.8.7
- Next release : 3.8.8
  - Release date : 10 January 2017
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.8
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.8&hide_resolved=1
- Updates:
  - _None_

#### GlusterFS 3.7

- Maintainers : kshlm, samikshan
- Current release : 3.7.18
- Next release : 3.7.19
  - Release date : 30 December 2016
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.19
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.19&hide_resolved=1
- Updates:
  - 3.7.18 was finally tagged a week late
  - <del>Expect release/announcement later this week</del>
  - Announcement done on 2016-12-13
      - https://www.gluster.org/pipermail/gluster-users/2016-December/029427.html
  - 3.7.19 should be tagged later this week (week of 20170101)

### Related projects and efforts

#### Community Infra

- The Gerrit OS upgrade didn't go through during the holidays. We'll be schduling it this month at an appropriate weekend.
- fstat also [shows branch names](http://fstat.gluster.org/weeks/4/failure/82) now so you know if a failure happens only in one specific branch. It only does this for new jobs, not for old ones. (If there is demand, I'll add it for old ones)
- When a NetBSD jobs is aborted, the machine will now be automatically restarted.
- We've addded an additional machine for netbsd smoke since the queue was getting quite long with just one machine.

#### Samba

- _None_

#### Ganesha

- _None_

#### Containers

- _None_

#### Testing

- _None_

#### Others

- aravindavk, Updates on Geo-replication
    - https://www.gluster.org/pipermail/gluster-devel/2016-December/051636.html
- Top 5 regressions in [December](https://www.gluster.org/pipermail/gluster-devel/2016-December/051792.html)


## Announcements

### New announcements

- _None_

### Regular announcements

- If you're attending any event/conference please add the event and yourselves to Gluster attendance of events: http://www.gluster.org/events (replaces https://public.pad.fsfe.org/p/gluster-events)
- Put (even minor) interesting topics on https://public.pad.fsfe.org/p/gluster-weekly-news
- Remember to add your updates to the next meetings agenda.

---

> - Instructions to hosts
>   - start with #startmeeting Gluster community weekly meeting
>   - use #topic, #action, #info and #agreed commands to make notes in the minutes
>   - end the meeting with #endmeeting
>   - when done, paste the links to the logs in this etherpad
>   - archive this etherpad, copy the etherpad contents as is (ie. markdown) and create a [new wiki](https://github.com/gluster/glusterfs/wiki/_new) with the markdown content and name it _"Community Meeting YYYY-MM-DD"_
>   - create the next weeks agenda by copying the [template](https://github.com/gluster/glusterfs/wiki/Community-meeting-template) (in [markdown](https://github.com/gluster/glusterfs/wiki/Community-meeting-template.md))
>   - update the gluster-users and gluster-dev mailing lists with the meeting minutes, and also share the link to next weeks agenda