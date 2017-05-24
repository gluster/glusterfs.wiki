# Gluster Community Meeting

- Date :2017-05-24
- Host : kshlm
- Logs :
    - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-05-24/gluster_community_meeting_2017-05-24.2017-05-24-15.03.html
    - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-05-24/gluster_community_meeting_2017-05-24.2017-05-24-15.03.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-05-24/gluster_community_meeting_2017-05-24.2017-05-24-15.03.log.html



## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time :
  - 15:00  UTC
  - or in your local shell/terminal: `date -d "15:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

- Experimental features? [amarts]
- Openstack Cinder glusterfs support has been removed
    - GlusterFS support was removed from Openstack Ocata
    - How can we get it back in?
    - Reason for removal from Eric Harney [JoeJulian]
        - Keeping a driver in the Cinder tree requires running a CI platform to test that driver and report results against all patchsets submitted to Cinder.  This is a fairly large burden, which we could not meet once the Gluster Cinder driver was no longer an active development target at Red Hat.
        - If someone from the Gluster world is interested in bringing this driver back, I can help coordinate there.  But it will require someone stepping in in a big way to maintain it.
    - https://wiki.openstack.org/wiki/ThirdPartySystems/RedHat_GlusterFS_CI
        - Both CI maintainers no longer active
    - ndevos will check with Eric Harney on the estimate on effort required for CI
- _Add any new topics here_


### Next edition's meeting host

- kshlm

## Updates

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from the last meeting
 - jdarcy will work with nigelb to make the infra for reverts easier
 - nigelb will document kkeithley's build process for glusterfs packages
 - nigelb will implement the backports whine job after feedback is obtained
     - This has now been made part of `rfc.sh`
         - https://review.gluster.org/17004
 - nigelb will start abandoning old patches in gerrit
     - amarts restarted the discussion on old patches
         - https://lists.gluster.org/pipermail/gluster-devel/2017-May/052844.html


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
    - _Add updates here_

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
