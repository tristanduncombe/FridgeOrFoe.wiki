## Conference Poster & Promotional Materials

[Link to poster](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/posters/A2%20Portrait%20Poster.pdf)

[Link to brochure](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/posters/Brochure.pdf)

[Link to KickStarter video](https://www.youtube.com/watch?v=kCmjvBH8Df4)
## [Link To Deployed Version](https://fridge.tristanduncombe.com)

Please note that this is only deployed on the cloud as a demonstrator, in the real product, this would be run on hardware, but unfortunately, the Raspberry Pi 5 we procured did not support the ML model needed.

## Problem
Shared fridges in communal eating areas often suffer from petty food theft and low social interaction. People tend to sit alone, absorbed in their phones, and there’s frequent confusion about food ownership. This project set out to transform the fridge from a mere utility into a social focal point—deterring casual theft while encouraging playful, meaningful interaction around food.

![Early Concept Use Case](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/use%20case.jpeg)

We identified several user needs and constraints. Security was paramount: users wanted a reliable way to protect their food without cumbersome authentication. Socially, we saw an opportunity for lightweight, non-intrusive prompts that would nudge people to look up, move, interact, and share codes with friends. Technically, our solution needed to work in busy, low light environments, accommodate varied clothing and body types, and preserve privacy while remaining robust against spoofing and low friction for trusted users.

## Our Concept

Our concept was a smart lock fridge that authenticates users through camera captured body poses, converted into position vectors to create a pose-based passcode. To enhance security, we used spatial position vectors instead of face data, reducing biometric sensitivity and making passcodes harder to spoof. Authentication required a sequence of poses, increasing entropy and security. The login process was framed as a short, playful “pose challenge” on a small screen, with future plans for cooperative poses involving multiple people. Usability was a priority: we implemented tolerance windows for vector matching to allow natural variance and kept pose sequences quick to minimize time cost. Privacy and ethics were central, so we stored only abstracted pose vectors and a single image per user, all on the device.

![Process Diagram](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/Fridge%20or%20Foe%20Diagram.jpg)

Our design process was highly iterative, shaped by both contextual user research and academic literature. We began by surveying fridge usage across the University of Queensland (UQ) campus, noting which fridges were most popular and when. Academic research guided us, especially theories of embodied interaction (Dourish, 2001), which encourage intuitive, physical engagement with technology, and design for trust (Söderberg, 2021), which emphasizes transparency and visible cues to promote shared responsibility. Studies of communal fridges suggested that success depends more on social signaling and mutual respect than on strict access control.

## Prototyping

Prototyping was central to our approach, consisting of multiple iterations/design cycles, where we progressively tested and evaluated different designs at different levels of fidelity, eventually culminating in our high fidelity prototype. 

We started with roleplay and mockups, using a real fridge and inviting participants to imagine unlocking slots with gestures. This low-tech method encouraged creative interpretation and surfaced early concerns about privacy and gesture imitation. This first prototype was tested using a real fridge in UQ’s Central Library. This low-tech approach encouraged creative interpretation and helped us explore how people conceptualized gesture-based access without technical constraints, and also came with the added benefit of seeing how a user might interact with a more polished version of the product.
**Finding:** Participants instinctively used exaggerated, playful motions, revealing the potential for gestures to act as social signals rather than mere authentication.
![Low-fidelity user testing in Central Library](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/user-testing-1.png)

For the second iteration, we built a cardboard door prototype, which brought us closer to the final product and allowed for more realistic roleplay. This iteration was came with a wireframe prototype (on Figma), enabling users to test form, placement, and interaction flow. Feedback from these sessions led us to probe deeper into issues of trust, body language, and accessibility. 
**Finding:** Users expressed concern about the visibility of their gestures to bystanders, prompting us to consider privacy-aware positioning of the camera and screen as well as shorter, subtler motion sequences.

![An early version of the third prototype next to V2](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/prototypes.png)

Finally, this brings us to our most advanced iteration, where we developed a more functional prototype: a full-scale build with an integrated screen, locking mechanism, and a Raspberry Pi based gesture recognition system powered by machine learning. This allowed for realistic testing of the gesture to unlock interaction and provided valuable insights into usability and security, simulating the intended user experience.
**Finding:** Gesture recognition accuracy was acceptable, but often in need of "tuning". A potential path going forward is to engrain the tuning of sensitivity into the user experience, making it so that users set different parameters such as how many people to consider and how "loose" the algorithm should be.

![An early sketch of Prototype 3](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/prototype-3-sketch.jpeg)

![Prototype 3 on display at the exhibition](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/exhibit1.png)

![Frequency Chart of Themes](https://github.com/tristanduncombe/FridgeOrFoe/blob/main/images/Ferquency%20Pie%20Chart%20of%20Themes.jpg)

As our design evolved, we identified key opportunities for improvement. One major insight was the need for individual doors for each slot in the fridge, rather than a single shared door. This would allow users to secure their food independently, reducing confusion and enhancing accountability. It also supports more granular access control, aligning with feedback about ownership and privacy. We also envisioned customizable displays above each slot, enabling users to personalize their storage space, display messages, or share access codes. These displays could foster social interaction and make the system more playful and engaging.

Overall, each iteration involved informal testing with four to six participants recruited from UQ common areas, providing feedback on comfort, legibility, and perceived security. Across all iterations, the transition from imaginative roleplay to functional testing highlighted how embodiment and feedback loops shape user trust. Specifically, we introduced chained gestures for improved security and to reduce gesture “theft.” A front facing screen was added to provide clear feedback and transparency, aligning with trust building principles. Sound and light cues were implemented to create a more responsive, human like interaction loop, and the physical presence of the fridge was refined based on embodied interaction theory to enhance the performative nature of gesture input. Future iterations would explore multi user cooperative gestures ("multiplayer gestures") and independent slot locking mechanisms (each "slot" has its own locking system) to further support social connection, while also addressing our initial problem space of theft. 

## Ethical Considerations

Ethical considerations were central throughout. We prioritised transparency in data collection and its purpose, and gave participants control over visibility and identity. Privacy adjustments included chained gestures for security, no unnecessary personal data collection, and automatic deletion of item photos once food was removed. However, some limitations remain. Some users were uneasy about gesture visibility and potential imitation, and concerns were raised about names or photos being displayed with stored items. The system may not be suitable for environments with very low mutual trust, such as prisons or fully public spaces.

Through iterative prototyping and continuous refinement, our team developed a gesture-based fridge access system that balances accountability, privacy, and social connection. By envisioning individual slot doors and customizable displays, we aim to further enhance user autonomy and engagement in future iterations.

____________________
Eds work:
Ethical considerations were central throughout our work this semester. Overall, we prioritised transparency in data collection and its purpose, and gave participants control over visibility and identity. 

* A committment to ensuring participants are informed about what data is being used and why. Future iterations would include on screen prompts explaining how gesture data is processed and stored, aligning with principles of transparency and informed consent (an “about data” page - or similar)
* We acknowledge that gesture-based authentication may pose accessibility challenges for users with physical disabilities or limited range of motion. Future iterations could include alternative input methods or configurable gesture recognition thresholds to promote inclusivity. From our user testing, we gathered that an alternative locking method could be effective (non-gesture based)
* All data was stored locally on the device rather than in the cloud to reduce external access risks. We treated security not as restriction but as respect for user boundaries, ensuring that no identifiable information leaves the physical context of the fridge.
* We were mindful that linking food access to bodily performance could shift social dynamics, potentially pressuring users to “perform” gestures publicly. Our design thus aimed to balance playfulness with respect for personal comfort and social boundaries.
* By promoting sharing and reducing food waste, the project aligns with environmental ethics. However, future iterations should consider the literature on the topic further.

All in all, privacy adjustments included chained gestures for security, no unnecessary personal data collection, and automatic deletion of item photos once food was removed. However, some limitations remain. Some users were uneasy about gesture visibility and potential imitation, and concerns were raised about names or photos being displayed with stored items. The system may not be suitable for environments with very low mutual trust, such as prisons or fully public spaces. 




_____________________



## Who did what
Tristan Duncombe - Development & Architecture - Wiki Writing

Pramith Kodali - Frontend Development - Wiki Writing

Cheuk Tung Eden Lau - Contextual & User Research/Writing - Storyboard/Brochure/Poster

Edward Sankey - User Research, Consolidation of Design Process & Creation of Large-Scale Cardboard Prototype

Jonty Hood - Poster Design, User Research, Creation of Kickstarter Video - Wiki Editing