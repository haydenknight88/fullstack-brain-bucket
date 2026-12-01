# KILO 

### authorship + version

`@haydenknight88` \| `2026-11-20` \|

## 🦸 Marvel Higher or Lower
- Project Type: Browser Trivia Game
- Team: Hayden Knight
- User Story: As a Brother and Marvel fan, I want to make a higher or lower power level game per request of   my brother, so he can test his marvel knowledge.
- Target Audience: My Little Brother



# KILO - Final Project Handoff

## 1. Production App

- **Application Name:** Marvel Higher or Lower
- **Production Application:** https://hayden.barrycumbie.com
- **Development Application:** https://golf-render-knight.onrender.com
- **GitHub Repository:** https://github.com/haydenknight88/fullstack-brain-bucket
- **Brief Description:** [Explain what the application does and who it is intended for.]

## 2. Final Release

- **Release Version:** v1.0-capstone
- **Release Date:** [Date]
- **GitHub Release:** [Link to the GitHub release]
- **Production Deployment:** [Link to the production application]
- **Release Status:** [Explain whether the final version was tested and deployed successfully.]

## 3. Capabilities

- [Describe the main gameplay and how users play.]
- [Describe the character roster and randomized matchups.]
- [Explain the scoring and streak system.]
- [Describe the six Infinity Stone power-ups and what each does.]
- [Explain how high scores are saved.]
- [Mention any other completed features.]

## 4. Important Decisions

- **Frontend:** [Explain the technologies used and why.]
- **Backend:** [Explain the technologies used and why.]
- **Database:** [Explain what data is stored and why MongoDB was used.]
- **Character Data:** [Explain how character names, images, and power levels are managed.]
- **Deployment:** [Explain the DEV-to-MAIN workflow and how production is deployed.]
- **Other Decisions:** [Include any important design or technical decisions.]

## 5. What Changed After JULIETT

- **Feedback Received:** [Describe feedback received during or after the JULIETT demonstration.]
- **Changes Made:** [List the features, fixes, or improvements made afterward.]
- **Changes Not Completed:** [Mention suggestions or improvements that were not completed.]

## 6. Known Issues

- [List any bugs or unfinished features.]
- [List any limitations of the current application.]
- [Mention any hosting, database, or deployment concerns.]
- [Explain anything a future developer should know before making changes.]

## 7. Next Steps

- **Development Improvements:** [Describe features or improvements that could be added.]
- **Maintenance:** [Describe updates or maintenance the application may need.]
- **Future Development:** [Explain what a future student or developer could work on next.]

## 8. Individual Reports

- **Individual Report:** [Link to your individual report.]
- **Other Team Member Reports:** [Add each team member's name and report link, if applicable.]

---

# Technical Handoff

## 9. Application Architecture

- **Frontend Location:** `public/`
- **Main HTML File:** `public/index.html`
- **Frontend JavaScript:** `public/scripts/marvel.js`
- **Stylesheet:** `public/styles/marvel.css`
- **Images:** `public/images/`
- **Backend:** `server/app.js`
- **Database Connection:** `server/mongo.js`
- **Architecture Description:** [Explain how the frontend, Express backend, and MongoDB work together.]

## 10. Dependencies and Tools

- **Programming Languages:** [List languages used.]
- **Frameworks/Libraries:** [List frameworks and libraries, such as Express and Bootstrap.]
- **Runtime:** [List the Node.js version, if known.]
- **Database:** MongoDB Atlas
- **Hosting:** Google Cloud Platform (production), Render (development)
- **Version Control:** Git and GitHub
- **CI/CD:** GitHub Actions
- **Other Tools:** [List any other important tools.]

## 11. Environment Variables and Configuration

List the required environment variable names only. Do not include secret values.

- `MONGO_URI` — [Explain what it connects to.]
- **Environment File:** `server/.env`
- **Git Ignore:** [Explain how the environment file is kept out of GitHub.]
- **Other Configuration:** [List any additional required settings.]

## 12. Local Setup Instructions

1. [Explain how to clone the GitHub repository.]
2. [Explain how to navigate to the server directory.]
3. [Explain how to install dependencies.]
4. [Explain how to create and configure the `.env` file.]
5. [Explain how to start the application.]
6. [Explain how to access the local application in a browser.]

## 13. Database and Data

- **Database:** `marvel_game`
- **Collection:** `highscores`
- **Data Stored:** [Explain what information is saved.]
- **API Endpoints:**
  - `GET /api/highscore` — [Explain what it does.]
  - `POST /api/highscore` — [Explain what it does.]
- **Database Access:** [Explain who has access and how a future developer can obtain authorized access.]
- **Backup/Export:** [Explain whether a database backup or export was created and where it is stored.]

## 14. Deployment Instructions

- **Development Branch:** `dev`
- **Production Branch:** `main`
- **Development Hosting:** Render
- **Production Hosting:** Google Cloud Platform
- **GitHub Actions Workflow:** `.github/workflows/re-deploy-main-to-gcp.yml`
- **Deployment Process:** [Explain how changes move from DEV to MAIN and are deployed to production.]
- **Production Verification:** [Explain how you confirmed the deployed application works.]

## 15. Ownership and Project Maintenance

- **GitHub Repository Owner:** [Who owns or controls the repository?]
- **Domain:** `hayden.barrycumbie.com`
- **Google Cloud Project:** [Identify who controls the GCP project and billing.]
- **MongoDB Atlas:** [Identify who controls the database account.]
- **Render:** [Identify who controls the development hosting account.]
- **Credentials and Access:** [Explain how future maintainers can request access. Do not include passwords, tokens, or secret values.]
- **Long-Term Plan:** [Explain whether the project will remain online, be transferred, or be shut down.]

## 16. Final Cleanup and Security

- [Confirm that the final code is committed and pushed.]
- [Confirm that the final release/tag has been created.]
- [Explain whether a database backup or export was made.]
- [Explain whether unused accounts, collaborators, or access permissions were reviewed.]
- [Explain whether unused cloud resources were removed.]
- [Explain whether credentials or tokens need to be rotated or revoked.]
- [Document any security concerns or unresolved investigation items honestly.]

