# Gluster Community Meeting

- Date :2017-05-10
- Host : kshlm
- Logs :
    - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-05-10/gluster_community_meeting_2017-05-10.2017-05-10-15.00.html
    - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-05-10/gluster_community_meeting_2017-05-10.2017-05-10-15.00.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-05-10/gluster_community_meeting_2017-05-10.2017-05-10-15.00.log.html


## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time :
  - 15:00  UTC
  - or in your local shell/terminal: `date -d "15:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

- Github issues
    - When should an issue be closed? On merge of patch on master or after backports [jdarcy]
        - Close when release is made with a note on the release. [ndevos]
    - Should support questions be answered on GH issues? [JoeJulian]
        - Wrong place for support, but good for FAQ fodder [jdarcy]
        - Leaves a lot of cruft, not properly answered but shows up in google [JoeJulian]
        - Get as much information from the issue before redirecting to bugzilla or some other place [amye]
        - Mailing lists/IRC show up in google, but bugzilla doesn't
        - Add these to the FAQ section in the new documentation structure
    - Not enough issues populated by maintainers
        - Take up in maintainers meeting
        - ask Amar to better populate this topic by the next meeting
- Coverity progress
  - Reduced from 860+ to 800 in last one month.
  - https://review.gluster.org/#/q/status:open+project:glusterfs+branch:master+topic:bug-789278 can be used to track coverity patches.
  - nice if the people giving -1 on some of these would propose their own alternatives.
- Good build
  - What are the tools to use?
    - Coverity
    - lcov
    - systemtap (for lock contention test) || mutrace
    - valgrind?
    - cppcheck
    - clang compile
    - Intel icc / AMD acc
        - https://software.intel.com/en-us/articles/intel-c-compiler-170-for-linux-release-notes-for-intel-parallel-studio-xe-2017
    - sparse (used by Linux kernel)
- Experimental features?
    - skipped
- External Monitoring of Gluster performance / metrics
    - Is there a better solution available/planned for perf monitoring apart from 'volume profile'
    - http://review.gluster.org/12210
- What is the status on getting gluster-block into Fedora?
    - Currently being built in COPR
    - Once we get it into Fedora, it can get into Storage-SIG
        - Why?
        - Mainly for the review of the .spec file
- Openstack Cinder glusterfs support has been removed
    - GlusterFS support was removed from Openstack Ocata
    - How can we get it back in?



### Next edition's meeting host

- kshlm (tentatively)

## Updates

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from the last meeting
 - jdarcy will work with nigelb to make the infra for reverts easier
 - nigelb will document kkeithley's build process for glusterfs packages
 - nigelb will implement the backports whine job after feedback is obtained
 - nigelb will start abandoning old patches in gerrit


### Releases

#### GlusterFS 4.0

- Tracker bug : https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0
- Roadmap : https://www.gluster.org/community/roadmap/4.0/
- Updates:
  - Need to revisit the roadmap. Should be out for review by next meeting.
  - _Add updates here_

#### GlusterFS 3.11
- Maintainers: shyam, Kaushal
- Release: May 30th, 2017
    - Branching: April 27th, 2017
- 3.11 Main focus areas
    - Testing improvements in Gluster
    - Merge all (or as much as possible) Facebook patches into master, and hence into release 3.11
    - We will still retain features that slipped 3.10 and hence were moved to 3.11
- Release Scope: https://github.com/gluster/glusterfs/projects/1
- Updates:
    - glusterfs-3.11.0rc0 released
        - http://lists.gluster.org/pipermail/maintainers/2017-May/002541.html


#### GlusterFS 3.10

- Maintainers : shyam, kkeithley, rtalur
- Current release : 3.10.1
- Next release : 3.10.2
    - Target date: April 30, 2017
- Release tracker : https://github.com/gluster/glusterfs/milestone/1
- Updates:
  - _Add updates here_

#### GlusterFS 3.8

- Maintainers : ndevos, jiffin
- Current release : 3.8.11
- Next release : 3.8.12
  - Release date : 10 May 2017
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.9
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.9&hide_resolved=1
- Updates:
  - _Add updates here_


### Related projects and efforts

#### Community Infra

- _Add updates here_

#### Samba

- _Add updates here_

#### Ganesha

- _Add updates here_

#### Containers

- _Add updates here_

#### Testing

- _Add updates here_

#### Others

- _Anything that doesn't belong to any above categories, add updates here_

## Announcements

### New announcements

- _Add anything you want to announce to the community here_

### Regular announcements

- If you're attending any event/conference please add the event and yourselves to Gluster attendance of events: http://www.gluster.org/events (replaces https://public.pad.fsfe.org/p/gluster-events)
- Put (even minor) interesting topics/updates on https://bit.ly/gluster-community-meetings

---

> - Instructions to hosts
>   - start with #startmeeting Gluster community weekly meeting
>   - use #topic, #action, #info and #agreed commands to make notes in the minutes
>   - end the meeting with #endmeeting
>   - when done, paste the links to the logs in this etherpad
>   - archive this etherpad, copy the etherpad contents as is (ie. markdown) and create a [new wiki](https://github.com/gluster/glusterfs/wiki/_new) with the markdown content and name it _"Community Meeting YYYY-MM-DD"_
>   - create the next weeks agenda by copying the [template](https://github.com/gluster/glusterfs/wiki/Community-meeting-template) (in [markdown](https://github.com/gluster/glusterfs/wiki/Community-meeting-template.md))
>   - update the gluster-users and gluster-dev mailing lists with the meeting minutes, and also share the link to next weeks agenda
