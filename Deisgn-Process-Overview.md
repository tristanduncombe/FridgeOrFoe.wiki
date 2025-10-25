## Conference Poster & Promotional Materials

[Link to diagram in Github Repo](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/Fridge%20or%20Foe%20Diagram.jpg)

[Link to poster](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/A2%20Portrait%20Poster.pdf)

[Link to KickStarter video](https://www.youtube.com/watch?v=kCmjvBH8Df4)
## Link To Deployed Version

## Summary
what is the problem/opportunity space and how did you address it?
### Problem and Opportunity Space 
**The problem:** shared fridges in communal eating areas suffer from petty food theft and low social interaction; people often sit alone looking at phones rather than engaging with others. The is also an issue with identifying who owns what.

**The opportunity:** design a fridge that both deters casual theft and encourages playful, social interaction around food turning a utility into a social focal point. 
### User Needs and Constraints 
**Security:** low-effort, reliable way to protect personal food without annoying authentication for frequent legitimate access.

**Social Need:** lightweight, non-intrusive prompts that nudge people to look up, move, interact and share codes with their friends. 

**Technical Constraints:** must work in busy, low light, varied clothing/height/ different person poses; preserve privacy; be robust to spoofing; remain low friction for trusted users. 

### How We Addressed It
**Concept:** a smart-lock fridge that authenticates using camera-captured body poses converted into position vectors, creating a pose-based passcode.

**Security Design Choice:** used spatial position vectors instead of face data to reduce biometric sensitivity and make passcodes harder to spoof with static photos. Authentication requires a sequence of poses to raise entropy. 

**Social Design Choices:** framed the login process as a short, playful "pose challenge" that appears on a small screen; future planned option for cooperative poses (multiple people). 

**Usability Measures:** implemented tolerance windows for vector matching (80%) to allow natural variance, quick short pose sequences to limit time cost (9 seconds).

**Privacy And Ethics:** stored only abstracted post-vectors in an on-device database and one image of the person. 



## Process
how did you tackle this problem? Use images and extended captions to explain
the design process and how your ideas evolved. Mention any limitations and relevant
theory.

## Who did what