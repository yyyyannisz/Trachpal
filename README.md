# TrachPal

A prototype caregiver app and clinician dashboard for **TrachPal**, a 3D-printed pediatric tracheostomy practice model.

Families caring for a child with a tracheostomy learn skills like suctioning, tie changes and tube changes in the hospital, then go home with paper instructions. TrachPal gives them a physical model to practice on, and this app guides that practice step by step using their own child's care plan. The care team sees how practice is going and can answer questions.

Made with Cornell Tech MakerLAB and Weill Cornell Medicine.

> **Prototype only.** All patient data, care plan values and messages are made up. This is not medical guidance and not for real care or emergencies.

## Try it

- **Connected demo**: [`index.html`](index.html) shows the caregiver app and the clinician dashboard side by side, so you can see how they talk to each other.
- **Caregiver app**: [`caregiver.html`](caregiver.html)
- **Clinician dashboard**: [`clinician.html`](clinician.html)

Each file is self-contained. Open it in a browser, or use the GitHub Pages link if it's turned on for this repo.

## Screenshots

| Home | Practice | Library | My notes |
|---|---|---|---|
| ![Home](screenshots/caregiver-home.png) | ![Practice step](screenshots/caregiver-practice.png) | ![Library](screenshots/caregiver-library.png) | ![My notes](screenshots/caregiver-notes.png) |

## What's in the caregiver app

- **Next step on Home**: one clear thing to do next for each caregiver
- **Guided practice**: picture-first suctioning steps based on the care team's Tracheostomy Skills Summary, with the child's own numbers from the care plan
- **Ask a question**: send a question about a step and get the care team's reply in the app
- **Family profiles**: each caregiver has their own ready-for-home checklist and settings
- **Personal settings**: text size, and pictures-first or full-text steps
- **My notes**: private reminders and notes, tagged by skill and step
- **Hands-free practice**: steps read aloud with voice commands (simulated in this prototype)
- **Library**: the care team's steps for every skill, plus videos, picture guides and handouts, organized by skill

## What's in the clinician dashboard

- **Care plans**: set each child's values and choose which skills the family needs (for example inline suctioning or a Bivona vs. Shiley tube); the caregiver's app updates to match
- **Practice summaries**: see what caregivers practiced, which steps they found hard, and their confidence
- **Questions**: reply to caregiver questions
- **Ready-for-home sign-off**: Sim and bedside checks for each caregiver on each skill, then sign-off
- **Training content**: review the caregiver-facing steps for all seven skills

## Not built yet

- Real accounts, data storage and messaging (everything runs in the browser)
- Real voice recognition
- Approved pictures for every step (suctioning uses placeholder photos and drawings; the other skills have none yet)
- Library videos and handouts (placeholders)
- Spanish

## Image credits

- Step 1 photo: British Columbia Institute of Technology, *Clinical Procedures for Safer Patient Care*, CC BY 4.0
- Step 7 photo: © AboutKidsHealth.ca
- Other step photos are placeholders for this prototype and will be replaced with the care team's approved images.
