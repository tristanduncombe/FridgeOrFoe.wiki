## Conference Poster & Promotional Materials

[Link to diagram in Github Repo](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/Fridge%20or%20Foe%20Diagram.jpg)

[Link to poster](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/A2%20Portrait%20Poster.pdf)

[Link to KickStarter video](https://www.youtube.com/watch?v=kCmjvBH8Df4)
## Link To Deployed Version

## Summary
TODO: REMOVE WHEN DONE [what is the problem/opportunity space and how did you address it?]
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
TODO: REMOVE WHEN DONE [how did you tackle this problem? Use images and extended captions to explain the design process and how your ideas evolved. Mention any limitations and relevant theory.]

### Research 
Our process began with both contextual user research and academic literature review. We surveyed usage habits of fridges across the UQ campus, noting which fridges saw the most use and when. Academic research focused on:
* Embodied Interaction (Dourish, 2001): Encourages intuitive, physical engagement with technology.
* Design for Trust (Söderberg, 2021): Emphasizes transparency and visible cues to promote shared responsibility.
* Communal Fridge Studies: Suggest that success depends on social signaling and mutual respect, not just strict access control.

TODO: Can we have an image of like a collage of surveys?

### Prototyping and Iterative Design 
Our design process was highly iterative, moving through three main prototype stages:
Iteration 1: Roleplay / Mock-Up
We started with a low-tech, acted scenario using a real fridge. Participants imagined performing gestures to unlock it, which encouraged creative interpretation without technical constraints.
TODO: Add Image of participants roleplaying gesture-based access & Caption

Iteration 2: Carboard Door Low Fidelity Prototype
Outside of using a real fridge we used a cardboard door to create a low fidelity prototype which used to do a role play that is closer to the final product.

Iteration 3: Wireframe Prototype
Next, we built a wireframe prototype. This allowed users to test form, placement, and interaction flow. Feedback led us to probe deeper into trust, body language, and accessibility.
TODO: Add image of wireframe prototype

Iteration 4: Functional Prototype
Our final prototype was a full-scale build with an integrated screen, locking mechanism, and a Raspberry Pi-based gesture recognition system using machine learning. This enabled realistic testing of the gesture-to-unlock interaction.
TODO: Add image of people using our demo from the day or just an image from the day

Future Evolution of Design
As our design evolved, we identified key opportunities for improvement:

Individual Doors for Each Slot:
Rather than a single fridge door, we envisioned a system where each slot in the 3x3 fridge grid has its own door. This would allow users to secure their food independently, reducing confusion and enhancing accountability. It also supports more granular access control, aligning with feedback about ownership and privacy.

Customizable Displays for Each Slot:
We also wanted to add a customizable display above each slot. This would allow users to personalize their storage space, display messages, or share access codes. Such displays could foster social interaction and make the system more playful and engaging.

### Design Evolution & Key Insights 
User testing and research directly shaped our design:
* Chained Gestures: Introduced for improved security and to reduce gesture “theft.”
* Front-Facing Screen: Added for clear feedback and transparency, aligning with trust-building principles.
* Sound and Light Cues: Implemented to create a more responsive, human-like interaction loop.
* Physical Presence: Refined based on embodied interaction theory to enhance the performative nature of gesture input.

### Ethics, Privacy & Limitations 
Ethical considerations were central throughout:
* Transparency: Clear communication about data collection and its purpose.
* User Control: Participants could control visibility and identity.
* Privacy Adjustments: Chained gestures for security, no unnecessary personal data collection, and automatic deletion of item photos once food is removed.

Limitations:
* Some users were uneasy about gesture visibility and potential imitation.
* Concerns about names/photos being displayed with stored items.
* The system may not be suitable for environments with very low mutual trust (e.g., prisons, fully public spaces).

### Conclusion 
Through iterative prototyping and continuous refinement, our team developed a gesture-based fridge access system that balances accountability, privacy, and social connection. By envisioning individual slot doors and customizable displays, we aim to further enhance user autonomy and engagement in future iterations. 

## Who did what