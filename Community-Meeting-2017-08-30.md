# Gluster Community Meeting

- Date :2017-08-30
- Host : kshlm
- Logs :
    - Minutes: https://meetbot.fedoraproject.org/gluster-meeting/2017-08-30/community_meeting_2017-08-30.2017-08-30-15.02.html
    - Minutes (text): https://meetbot.fedoraproject.org/gluster-meeting/2017-08-30/community_meeting_2017-08-30.2017-08-30-15.02.txt
    - Log: https://meetbot.fedoraproject.org/gluster-meeting/2017-08-30/community_meeting_2017-08-30.2017-08-30-15.02.log.html


## General information

- Location : #gluster-meeting on Freenode ([webchat](https://webchat.freenode.net/?channels=#gluster-meeting))
- Time :
  - 15:00  UTC
  - or in your local shell/terminal: `date -d "15:00 UTC"`

> NOTE: Instructions for meeting hosts are at the end of this page.

## Topics of Discussion

The meeting is an open floor, open for discussion of any topic entered below.

- Docs updates and long-term strategy
    - We have search working now.
    - Moved to docs.gluster.org on RTD.
    - We eventually want to have the hosting done in-house.
    - At some point in the future, we want to switch off mkdocs into something else
        - I'd prefer a more mature doc engine like Sphinx that can give us mutliple formats of outputs including epub.
        - Right now the switch is not a priority.
        - The priority is moving things to our infra.
- New website launching soon: gluster.wpengine.com is the current staging URL. 
    - Same content as old website, new look and feel.
    - Combines blog.gluster.org and www.gluster.org 
- _Add topics as new bullet points here_

### Next edition's meeting host

- kshlm

## Updates

> NOTE : Updates will not be discussed during meetings. Any important or noteworthy update will be announced at the end of the meeting

### Action Items from the last meeting

- JoeJulian to invite Harsha to next meeting to discuss Minio
- bulde/nigelb will start the survey to collect info on applications used with gluster (will take time)

### Releases

#### GlusterFS 4.0

- Tracker bug : https://bugzilla.redhat.com/showdependencytree.cgi?id=glusterfs-4.0
  - [Visit github for issues](https://github.com/gluster/glusterfs/projects/1)
- Roadmap : https://www.gluster.org/community/roadmap/4.0/
- Updates:
  - Updates on GD2
      - A CLI is now available for GD2
          - https://github.com/gluster/glusterd2/pull/334
      - Demo planned
          - Will be streamed around 0600 UTC on 31 August at https://bluejeans.com/753231176
          - This is being recorded and will be shared with the community.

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


### 3.10 next minor update
- 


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
