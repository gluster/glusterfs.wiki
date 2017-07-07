# Gluster Community Meeting

- Date :2017-07-05
- Host : kshlm
- Logs :
    - Minutes: https://meetbot-raw.fedoraproject.org/gluster-meeting/2017-07-05/gluster_community_meeting_2017-07-05.2017-07-05-15.02.html
    - Minutes (text): https://meetbot-raw.fedoraproject.org/gluster-meeting/2017-07-05/gluster_community_meeting_2017-07-05.2017-07-05-15.02.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-07-05/gluster_community_meeting_2017-07-05.2017-07-05-15.02.log.html


## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time :
  - 15:00  UTC
  - or in your local shell/terminal: `date -d "15:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

- Experimental features? [amarts]
  - Please visit [Shyam's mail on 4.0 Release plan](http://lists.gluster.org/pipermail/gluster-devel/2017-May/052811.html)
  - New experimental branch created
  - Patches will be merged into it more freely
  - This branch will be rebased periodically
- Test cases contribution from community
  - Mostly the application specific testing.
  - We can run it as part of [Good build tests](http://lists.gluster.org/pipermail/gluster-devel/2017-March/052245.html)
  - Applications would include things like oVirt, OpenStack, Bareos, some dropbox like thingy, webserver
      - Long request to integrate qemu tests with gluster https://github.com/gluster/glusterfs-patch-acceptance-tests/issues/31
      - cthon04
  - We need to figure out what apps are being used to select the most used ones
      - Need to ask on the mailing lists [amye]
  - The person driving this should send the email to start this
      - No idea who this person is
### Next edition's meeting host

- kshlm

## Updates
- 3.11.1 tagging will possibly happen tomorrow, owing to a regression [bug](https://bugzilla.redhat.com/show_bug.cgi?id=1463250) across 4 components being fixed
- A new GD2 release has been made. Expect more regular updates and releases on GD2 from now on.
    - https://lists.gluster.org/pipermail/gluster-devel/2017-July/053229.html

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from the last meeting

- ndevos will check with Eric Harney about the Openstack Gluster efforts
- jdarcy will work with nigelb to make the infra for reverts easier
- nigelb will document kkeithley's build process for glusterfs packages
- JoeJulian to invite Harsha to next meeting to discuss Minio


### Releases

#### GlusterFS 4.0

- Tracker bug : https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0
  - [Visit github for issues](https://github.com/gluster/glusterfs/projects/1)
- Roadmap : https://www.gluster.org/community/roadmap/4.0/
- Updates:
  - Need to revisit the roadmap. Should be out for review by next meeting.
  - _Add updates here_

#### GlusterFS 3.12
- Maintainers: shyam, jiffin
- Release: Aug 30th, 2017
    - Branching: July 17th, 2017
- 3.12 Main focus areas
    - Testing improvements in Gluster
    - Refer below link
- Release Scope: https://github.com/gluster/glusterfs/projects/1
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
