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

- **Frontend:** HTML, CSS, Bootstrap, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Character Data:** Array containing character names
- **Deployment:** Github, GCP, Render

## 5. What Changed After JULIETT

- **Changes Made:** I improved the API and added a larger roster of characters.
- **Changes Not Completed:** Possible new game modes as well as many more characters.

## 6. Known Issues

- Need more guidance to explain the game before users play it
- Had GCP problems due to lack of credits but should be fixed.

## 7. Next Steps

- **Future Development:** New characters, new game modes, and possibly new perk systems.

## 9. Application Architecture

- **Frontend Location:** `public/`
- **Main HTML File:** `public/index.html`
- **Frontend JavaScript:** `public/scripts/marvel.js`
- **Stylesheet:** `public/styles/marvel.css`
- **Images:** `public/images/`
- **Backend:** `server/app.js`
- **Database Connection:** `server/mongo.js`

## 10. Major Dependencies 

- **CI/CD:** GitHub Actions
- **Other Tools:** PM2, Nginx, NPM

## 11. ENV Variables

- `MONGO_URI` — Application connection to MongoDb
- **ENV File:** `server/.env`
- **Git Ignore:** Using .gitignore to protect DB

## 12. Local Setup

1. Clone the REPO
2. Navigate to server dir
3. Install NPM
4. Create/config .env file
5. Start application
6. Open localhost in browser

## 13. Database and Data

- **Database:** `marvel_game`
- **Collection:** `highscores`
- **Data Stored:** Global High scores

## 14. Deployment
- **Repo** [https://github.com/haydenknight88/fullstack-brain-bucket]
- **Development Branch:** `dev`
- **Production Branch:** `main`
- **Dev Hosting:** Render
- **PROD Hosting:** Google Cloud Platform
- **GitHub Actions Workflow:** `.github/workflows/re-deploy-main-to-gcp.yml`

## 15. Ownership

- **GitHub Repository Owner:** haydenknight88
- **Domain:** [hayden.barrycumbie.com]
- **Google Cloud Project:** Hayden Knight
- **MongoDB Atlas:** Hayden Knight
- **Render:** Hayden Knight
- Everything is owned by me therefore nothing will be transferred or deleted leading to easy handoff if wannted.

## 16. Final Cleanup and Security

- Repo up to date
- Database working
- GCP works and up to date
- Eventually will need to refresh credits


