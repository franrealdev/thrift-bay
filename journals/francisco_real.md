# Project journal: Francisco Real

I wrote this journal in September and October 2023, while we built ThriftBay. In December 2026 I edited it to make it shorter and easier to read. The first version is in the git history.

## September 24, 2023: Docker and PostgreSQL

The project template already had Docker Compose with FastAPI and the front end. I added the PostgreSQL database to it, so all three run together. I added the environment variables, the ports, and a volume so the data stays between runs. Then I started everything, called the endpoints, and connected to the database with Beekeeper Studio.

**What was hard:** The API needed exactly the right settings to reach the database, so I used the FastAPI logs to check the connection. The volume was marked `external: true`, which failed on the first run. Removing that let Docker create it.

**What I learned:** How Docker Compose runs several services together, and how to use the logs to find a problem.

## September 24, 2023: Planning the first sprint

I went through the project requirements and wrote the first GitLab issues for our team. Each one came from a user story and had a description, acceptance criteria and a definition of done. They covered tasks like setting up endpoints and building pages. I added labels so sprint planning and assigning tasks would be easier. I also reviewed our tech stack (FastAPI, React and PostgreSQL) and the packages we would need.

**What was hard:** Deciding how much detail to put in each issue, and which ones mattered most for the first sprint. I aimed for enough detail to make the work clear without boxing anyone in, and we agreed on the priorities as a team.

**What I learned:** Good planning makes the building part go smoother, and clear issues help everyone see where we are.

## September 25, 2023: Epics and issues

I kept organizing the work for the team. I made epics for the big features and split them into smaller issues, each with acceptance criteria and a definition of done. I labeled them front end, back end or critical, and brought them to our sprint planning meeting.

**What was hard:** Making each issue clear without making it too long, and keeping the team on the same page about priorities. We did a short review of the issues together, and I tagged people in GitLab to bring them into the issue discussions.

**What I learned:** Clear issues prevent misunderstandings and save the team time.

## September 27, 2023: JWT login

I started adding JWT authentication to protect our API. I looked into how it works with FastAPI, opened an issue to update our requirements, and worked on it in its own branch. I merged the changes with merge requests.

**What was hard:** Keeping the branches clean and making sure the login was secure.

**What I learned:** How JWT works in an API, and how to manage branches and merge requests better.

## September 28, 2023: Testing the login

I kept working on JWT authentication and made a separate branch to test it. I opened a merge request, closed six finished issues, and created the branch for the next feature, updating a product.

**What was hard:** I had too many branches open at once. I deleted the old ones to keep track of the work.

**What I learned:** How authentication works in FastAPI, and why login needs careful testing.

## September 29, 2023: Updating products and the backlog

I finished the endpoint to update a product and opened a merge request for it. I also opened a code cleanup issue. Then I wrote eight new issues so the team knew what was next, and made branches for setting up React and improving the Dockerfile.

**What was hard:** Building my own features and managing the team's issues on the same day.

**What I learned:** Small, clear tasks keep a team focused.

## October 9, 2023: Setting up React

I merged finished work and deleted old branches. Then I started the React setup and added the packages we needed.

**What I learned:** How to add a new front end to a project that already has a back end.

## October 10, 2023: Starting the home page

I finished the React setup and started on the home page.

## October 18, 2023: Home page and navigation bar

I finished the home page. I found a bug with the products and fixed it in its own branch, then worked on the style of the navigation bar.

**What was hard:** Switching between the home page, the bug and the navigation bar. Giving each one its own issue and branch helped.

## October 19, 2023: Unit tests

I wrote the unit test for creating a category and merged it into main.

**What I learned:** How to write API tests with pytest.

## October 20, 2023: Redux

I added a Redux slice for categories.

**What was hard:** Redux takes time to learn. I built it in small steps.

## October 24, 2023: Login in Redux

I added the authentication slice to our Redux store.

**What I learned:** How to handle login on the front end with Redux.

## October 25, 2023: Redirect bugs

I fixed bugs where people landed on the wrong page after an action. I opened an issue and a branch for each bug, so I could fix them one at a time.

**What I learned:** How to track down a redirect problem, and how much it matters that people land on the right page.

## October 26, 2023: Navigation bar for logged-in users

I changed the navigation bar so it shows different options when you're logged in. I also opened an issue and a branch for the next navigation bar change.

**What I learned:** Conditional rendering in React.

## October 27, 2023: Navigation bar and sign-up

I reworked the navigation bar and changed the sign-up page to use a Redux slice. I also opened issues for the deployment errors and for testing.

**What I learned:** More practice with Redux, and with making pages easier to use.
