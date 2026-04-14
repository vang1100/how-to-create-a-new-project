1) Open terminal
2) npm init vite@6
3) create project nam
4) react
5) javascript
6) code .

node 18 with vite 6
React > Javascript

Cd into project name
Code . to open up

How to push project into a new repo in git
. Create a new repo on GitHub
Go to https://github.com/new.

Enter a repo name, for example: how-to-create-a-project.

Do not initialize with a README, .gitignore, or license yet (you already have those locally).

Click Create repository.

2. Connect your local project to GitHub
Make sure you’re inside your project in Terminal:

bash
cd how-to-create-a-new-project
Then run:

bash
git init
git add .
git commit -m "First commit"
Now copy the HTTPS URL from your GitHub repo page (it looks like https://github.com/your-username/how-to-create-a-project.git), and run:

bash
git remote add origin https://github.com/your-username/how-to-create-a-project.git
git branch -M main
git push -u origin main
This:

initializes Git in your folder,

stages and commits your files,

links your local repo to GitHub,

pushes them to a main branch on GitHub.

3. Check that it worked
Go back to your GitHub repo page in the browser and refresh — you should see all your files (src/, public/, index.html, package.json, etc.) there.