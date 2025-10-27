### Camera Presence and User Awareness
Users must be clearly informed when camera-based sensing is active. This is achieved by displaying a live camera feed on the interface whenever the system is engaged, providing immediate visual confirmation that image capture is occurring.

### Ambient Capture and Privacy Protection
Camera systems may inadvertently record bystanders or environmental details beyond the intended subject. To mitigate this, the camera’s field of view has been deliberately narrowed to focus solely on the user’s interaction zone, reducing the likelihood of unintended data capture. This decision is backed by an excerpt from 'Privacy Design Strategies' (Hoepman, 2014) stating that “The most basic privacy design strategy is MINIMISE… The amount of personal data that is processed should be restricted to the minimal amount possible,”. This supports our measures to reduce capture at the source to avoid incidental bystander collection.

### Data Minimisation and Security
In alignment with privacy best practices, the system stores only essential data. Specifically:
- One reference image is retained for display purposes.
- Pose-based comparisons are conducted using extracted position vectors rather than full video or image sequences.
- All stored data is secured using appropriate encryption and access controls.
- This follows similar recommendations poised by a 2008 security report suggesting storing compact feature representations (templates/vectors) instead of raw images and employing encryption and access controls to reduce reversibility and breach impact. (Jain, Nandakumar, & Nagar, 2008).

### Voluntary Participation and Consent
User participation in the camera-based access system is strictly opt-in. The camera is activated only when the user initiates an interaction—such as selecting “take out” or “put in” ensuring that no passive or background recording occurs without explicit user intent.

### Trust in FridgeOrFoe

Trust is an essential ethical considerations in the design of FridgeOrFoe. From the outset, users emphasised that the system must be perceived as secure in order to be adopted. Building and maintaining this trust is therefore a key factor in the project’s success.

To support user trust, several measures have been considered:

- Visible indicators show when the cameras are active, such as status lights and on-screen messages.
- Physical affordances, like a booth for private interaction, were suggested by users to enhance perceived security and protect the “pose password” (see [Evaluation](https://github.com/tristanduncombe/FridgeOrFoe/wiki/Evaluation)).
- Adjustable sensitivity, allowing users to control how precisely their gesture must match, with clear explanations of what each setting means.

These design decisions aim to strengthen the perceived trustworthiness of the system. However, it remains essential to continue evaluating how users experience and negotiate trust, balancing their desire for secure food storage with the project’s broader social and playful outcomes.

### Fairness in Pose Recognition
The system is designed to accommodate a wide range of body types, mobility levels, and cultural gesture norms. Care is taken to select pose recognition models that have been evaluated for fairness and inclusivity, avoiding algorithms with known biases or discriminatory performance across demographic groups. The final chosen system was MediaPipe [1] after researching if it fits our use case and criteria.

### Accessibility and Edge Cases
Recognising that users may have physical disabilities or limitations, the pose recognition algorithm is calibrated to allow for reasonable variation in gesture execution. This ensures that minor discrepancies or non-standard poses do not result in exclusion or access failure.

### Ethical Training Data Use
The underlying AI models must be trained on diverse datasets that reflect a broad spectrum of human appearances and behaviours. Particular attention is paid to avoiding datasets that reinforce racial, gender, or cultural biases. The selection of models and training sources is guided by ethical AI principles and documented fairness benchmarks.

### References 
[1] Google, “MediaPipe Solutions guide | Edge,” Google for Developers. https://ai.google.dev/edge/mediapipe/solutions/guide.  

[2] Hoepman, J.-H., “Privacy Design Strategies,” arXiv. https://arxiv.org/abs/1210.6621. 

[3] Jain, A. K., Nandakumar, K., & Nagar, A., “Biometric Template Security,” EURASIP Journal on Advances in Signal Processing. https://www.cse.msu.edu/~rossarun/BiometricsTextBook/Papers/Security/JainNandakumarNagar_TemplateSecuritySurvey_EURASIP08.pdf 



