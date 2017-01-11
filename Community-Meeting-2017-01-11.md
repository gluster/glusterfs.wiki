# Gluster Community Meeting

- Date : 2017-01-11
- Host : kshlm
- Logs :
    - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-01-11/weekly_community_meeting_2017-01-11.2017-01-11-12.02.html
    - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-01-11/weekly_community_meeting_2017-01-11.2017-01-11-12.02.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-01-11/weekly_community_meeting_2017-01-11.2017-01-11-12.02.log.html

## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time : For meetings 30th March (2016) and later
  - 12:00  UTC
  - or in your local shell/terminal: `date -d "12:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

- Discuss participation in the meetings
    - We had low attendence and participation in meetings in Nov/Dec 2016.
    - Is this still true now?
        - [ndevos] Doesn't seem to have changed a lot
            - Not a lot of waiting for updates and moving on.
        - [shyam] new format more valuable than previous
    - Anything we can do better?
        - [nigelb] A slot for presentation
            - Present new features/things being worked on
            - [sankarshan] Optional slot at the end
            - [ndevos] meetings already long enough, might not be enough time for presentations
            - [ndevos] need to change medium for presentations
            - [shyam] presentations can help bring in technical content to meeting, currently meetings are more community operations oriented
        - [ndevos] Why no maintainers participating?
            - [sankarshan] Maintainers probably don't know
            - [sankarshan] Why another meeting for maintainers only?
            - [shyam] separate meeting to get maintainers to participate and bubble up things here, if maintainers are here and participating then possibly this forum can be leveraged
            - [shyam/ndevos] ask maintainers to attend this meeting? 
            - [kkeithley] more attendees to the later maintainers meeting, possibly move this meeting to that slot?
            - Discuss in todays maintainers meeting
- Is 3.7.20 required? [kshlm]
    - 3.10 is releasing next month, which means 3.7 is EOL. Does it require another bug fix release?
    - Agreed to do a 3.7.20 release to keep with schedules.
- Testing discussion update: https://github.com/gluster/glusterfs/wiki/Test-Clean-Up
    - https://www.gluster.org/pipermail/gluster-devel/2017-January/051859.html
    - Comments need to be added to the mail thread
    - [jdarcy] bail on first failure in a test file
- Do we need a wiki page for meeting minutes, given that we already have meeting minutes logged by mail and available for ready reference?
 ..means available as mail, available in irc logs in gluster-meeting, why another wiki page update?
    - archive to email (send updates to the lists after every meeting)
    - Wiki is optional
        - But not for the weekly meeting.

### Next weeks meeting host

- kshlm

## Updates

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from last week

- Need to find out when 3.9.1 is happening
    - Done by kkeithley
        - https://www.gluster.org/pipermail/gluster-devel/2017-January/051814.html
- shyam will file a bug to get arequal included in glusterfs packages
    - Done
        - https://bugzilla.redhat.com/show_bug.cgi?id=1410100

### Releases

#### GlusterFS 4.0

- Tracker bug : https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0
- Roadmap : https://www.gluster.org/community/roadmap/4.0/
- Updates:
    - GD2: No updates this week

#### GlusterFS 3.10

- Maintainers : shyam, kkeithley, rtalur
- Next release : 3.10.0
    - Target date: February 14, 2017
- Release tracker : https://github.com/gluster/glusterfs/milestone/1
- Updates:
  - Review backlog for features to make the branching deadline: http://bit.ly/2iXor01
  - Request developer community focus on the same!
  - Branching date set as 17th Jan 2017

#### GlusterFS 3.9

- Maintainers : pranithk, aravindavk, dblack, (kkeithley)
- Current release : 3.9.0
- Next release : 3.9.1
  - Release date : 20 Jan 2017
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.9.1
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.9.0&hide_resolved=1
- Roadmap : https://www.gluster.org/community/roadmap/3.9/
- Updates:
  - I will try to tag 3.9.1 today (20170111) or tomorrow. (delayed from 20161220, or early for 20170120, depending on how you want to look at it. --kkeithley)

#### GlusterFS 3.8

- Maintainers : ndevos, jiffin
- Current release : 3.8.7
- Next release : 3.8.8
  - Release date : 10 Jan 2017
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.8.8
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.8.8&hide_resolved=1
- Updates:
  - None

#### GlusterFS 3.7

- Maintainers : kshlm, samikshan
- Current release : 3.7.19
- Next release : 3.7.20?
  - Release date : 30 Jan 2017?
- Tracker bug : https://bugzilla.redhat.com/show_bug.cgi?id=glusterfs-3.7.19
- Open bugs : https://bugzilla.redhat.com/showdependencytree.cgi?maxdepth=2&id=glusterfs-3.7.19&hide_resolved=1
- Updates:
  - 3.7.19 released
      - https://www.gluster.org/pipermail/gluster-devel/2017-January/051882.html

### Related projects and efforts

#### Community Infra

- Gerrit OS upgrade on 21st Jan.

#### Samba

- None

#### Ganesha

- None

#### Containers

- None

#### Testing

- https://github.com/gluster/glusterfs/wiki/Test-Clean-Up

#### Others

- None

## Announcements

### New announcements

- Nothing new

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