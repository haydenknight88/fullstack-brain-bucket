# KILO 

### authorship + version

`@haydenknight88` \| `2026-11-20` \|

## 🦸 Marvel Higher or Lower
- Project Type: Browser Trivia Game
- Team: Hayden Knight
- User Story: As a Brother and Marvel fan, I want to make a higher or lower power level game per request of   my brother, so he can test his marvel knowledge.
- Target Audience: My Little Brother

## 1. Production App

- **Application Name:** Marvel Higher or Lower
- **Production Application:** https://hayden.barrycumbie.com
- **Development Application:** https://golf-render-knight.onrender.com
- **GitHub Repository:** https://github.com/haydenknight88/fullstack-brain-bucket

## 2. Final Release

- **Release Version:** v1.0-capstone
- **Release Date:** 11/30/2026
- **Release Status:** PROD works completely along with the game being "finished". Always can add more but works entirley.

## 3. Capabilities

- The game works as a higher or lower game using Marvel official power levels to decide which character is stronger. Users will pick whether they believe the character on the right is higher in level or lower than the one on the left.
- As of now there are about 60 characters using a random system to make the character selection different for each game.
- There is a perk system using the Infinity Stones that can be earned as you get a higher score.
- I used an API to save the high score so whoever gets the highest score will hold the high score for everyone. I plan to make this clear and have a personal high score vs the global.

## 4. Important Decisions

- **Frontend:** [Explain the technologies used and why.]
- **Backend:** [Explain the technologies used and why.]
- **Database:** [Explain what data is stored and why MongoDB was used.]
- **Character Data:** [Explain how character names, images, and power levels are managed.]
- **Deployment:** [Explain the DEV-to-MAIN workflow and how production is deployed.]
- **Other Decisions:** [Include any important design or technical decisions.]

## 5. What Changed After JULIETT

- **Changes Made:** I improved the API and added a larger roster of characters.
- **Changes Not Completed:** Possible new game modes as well as many more characters.

## 6. Known Issues

- Need more guidance to explain the game before users play it
- Had GCP problems due to lack of credits but should be fixed.

## 7. Next Steps

- **Development Improvements:** [Describe features or improvements that could be added.]
- **Maintenance:** [Describe updates or maintenance the application may need.]
- **Future Development:** New ch

## 8. Individual Reports

- **Individual Report:** [Link to your individual report.]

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

