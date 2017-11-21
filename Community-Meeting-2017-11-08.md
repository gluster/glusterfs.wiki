# Gluster Community Meeting

- Date :2017-11-08
- Host : kshlm
- Logs :
    - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-11-08/community_meeting_2017-11-08.2017-11-08-15.01.html
    - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-11-08/community_meeting_2017-11-08.2017-11-08-15.01.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-11-08/community_meeting_2017-11-08.2017-11-08-15.01.log.html

## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time :
  - 15:00  UTC
  - or in your local shell/terminal: `date -d "15:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

-  Community issues queue
    -  Kubecon Attendees? https://github.com/gluster/community/issues/4 
    -  FOSDEM? https://github.com/gluster/community/issues/6 
    -  Should we make a slack? https://github.com/gluster/community/issues/13
    - Should we make the issues queue the replacement for this? Or a project board for better organization of those issues?
        - Amye to add a waffle.io board to track issues for next meeting. 
-  Summit follow-up
    -  Didn't I see a survey about this somewhere?
    -  Were there any BoF topics that need issues opened?
    -  Any more comments to this before it's closed? https://github.com/gluster/community/issues/3 - Please add your survey questions here before the end of the day on Thursday, 9 Nov and amye will send out a survey on Friday for attendees. 
-  _Add topics as new bullet points here_

### Next edition's meeting host

- amye to host 

## Updates

> NOTE: Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from the last meeting

- JoeJulian to invite Harsha to next meeting to discuss Minio
- bulde/nigelb will start the survey to collect info on applications used with gluster (will take time)

### Releases

#### GlusterFS 4.0
- Maintainers: Shyam, **TBD**
- Schedule (proposed):
    - Feature proposal end date: **TBD**
    - Branching: Dec-15-2017 (tentative)
    - Release: Jan-30-2017
    - Minor release updates: (target) 20th of each month
- [Visit github lane "Release 4.0" for planned features](https://github.com/gluster/glusterfs/projects/1)
- Updates:
    - GD2
        - Volgen-2.0 merged
        - Statedump/metrics API
        - GD2 now starts daemons on startup
        - More volume commands, expand/shrink
        - Mgmt removed from source
        - More tests
        - New release
            - But no RPMs yet. Another release planned soon.
        - New PRs
            - Switch to dep vendor manager
            - ReST auth middleware
  - _Add updates here_

#### GlusterFS 3.13
- Maintainers: Shyam
- Schedule:
    - ENDED: Feature proposal end date: Sep-22-2017
    - UPCOMING: Branching: Oct-16-2017
    - Release: Nov-30-2017
    - Minor release updates: (target) 20th of each month
- [Visit github lane "Release 3.13" for planned features](https://github.com/gluster/glusterfs/projects/1)

#### GlusterFS 3.12 next minor update
- Next update: (due) October, 10th 2017
- Maintainers: Shyam, jiffin
- Blocker tracker: https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.12.2


### 3.10 next minor update
- Next update: October, 30th 2017
- Maintainers: Shyam, Talur, Kaleb
- Blocker tracker: https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.10.7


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