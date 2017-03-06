# Gluster Community Meeting

- Date : 2017-03-01
- Host : kshlm
- Logs :
    - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-03-01/community_meeting_2017-03-01.2017-03-01-15.00.html
    - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-03-01/community_meeting_2017-03-01.2017-03-01-15.00.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-03-01/community_meeting_2017-03-01.2017-03-01-15.00.log.html

## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time :
  - 15:00  UTC
  - or in your local shell/terminal: `date -d "15:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

- Discuss backport tracking via gerrit Change-ID [shyam]
    - Change-ID makes it easier to track backports.
    - [Backport guidelines](https://gluster.readthedocs.io/en/latest/Developer-guide/Backport-Guidelines/) mention the need to use the same Change-ID for backports.
        - But isn't enforced.
    - How to we enforce it?
        - Jenkins job that checks if Change-ID for new reviews on release branches exists on master [nigelb]
            - Yes [kshlm, shyam, vbellur]
            - shyam will inform the lists before we proceed

### Next edition's meeting host

- kshlm (again)

## Updates

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from the last meeting

- jdarcy will work with nigelb to make the infra for reverts easier.
    - Nothing happened here
- nigelb will document kkeithleys build process for glusterfs packages
    - Or here.

### Releases

#### GlusterFS 4.0

- Tracker bug : https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0
- Roadmap : https://www.gluster.org/community/roadmap/4.0/
- Updates:
    - GD2
        - Targetting to provide a preview release with 3.11
            - Gave a code name "Rogue One"
        - We started filling up tasks for Rogue One on Github
            - https://github.com/gluster/glusterd2/projects/1
        - We want to try [mgmt](https://github.com/purpleidea/mgmt) as the internal orchestraction and management engine
            - Started a new PR to import mgmt into GD2, to allow @purpleidea to show how we could use mgmt.
                - https://github.com/gluster/glusterd2/pull/247
        - SunRPC bits were refactored
            - https://github.com/gluster/glusterd2/pull/242
            - https://github.com/gluster/glusterd2/pull/245
        - Portmap registry was implemented
            - https://github.com/gluster/glusterd2/pull/246

#### GlusterFS 3.11
- Maintainers: shyam, *TBD*
- Release: May 30th, 2017
    - Branching: April 27th, 2017
- 3.11 Main focus areas
    - Testing improvements in Gluster
    - Merge all (or as much as possible) Facebook patches into master, and hence into release 3.11
    - We will still retain features that slipped 3.10 and hence were moved to 3.11
- Release Scope: https://github.com/gluster/glusterfs/projects/1

#### GlusterFS 3.10

- Maintainers : shyam, kkeithley, rtalur
- Current release : 3.10.0
- Next release : 3.10.1
    - Target date: March 30, 2017
    - Bug tracker: https://bugzilla.redhat.com/show_bug.cgi?glusterfs-3.10.1
- Updates:
  - 3.10.0 has finally been released.
      - http://blog.gluster.org/2017/02/announcing-gluster-3-10/

#### GlusterFS 3.9

- Maintainers : pranithk, aravindavk, dblack
- Current release : 3.9.1
- Next release : EOL
- Updates:
  - EOLed. Announcement pending.
  - Bug cleanup pending.

#### GlusterFS 3.8

- Maintainers : ndevos, jiffin
- Current release : 3.8.9
- Next release : 3.8.10
  - Release date : 10 March 2017
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.10
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.10&hide_resolved=1
- Updates:
  - _Add updates here_

#### GlusterFS 3.7

- Maintainers : kshlm, samikshan
- Current release : 3.7.20
- Next release : EOL
- Updates:
  - EOLed. Announcement pending.
  - Bug cleanup pending.

### Related projects and efforts

#### Community Infra

- Reminder: Community cage outage on 14th and 15th March
- All smoke jobs run on Centos 7 in the community cage.
- We will slowly be moving jobs into the cage.

#### Samba

- _None_

#### Ganesha

- _None_

#### Containers

- _None_

#### Testing

- [nigelb] Glusto tests are completely green at the moment. They had been broken for a while. We'll make sure their status is monitored more carefully going forward

#### Others

- _None_

## Announcements

### New announcements

- Reminder: Community cage outage on 14th and 15th March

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
