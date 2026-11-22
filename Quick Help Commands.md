### Surge Quick Deployment



1\) npm run build



2\) npx surge dist



3\) Add SPA fallback for React Router2

cp dist/index.html dist/200.html



4\) Publish to Surge

npx surge ./dist publish





### Surge Updating Deployment

To update your live site on Surge with your latest code changes, run these 3 quick commands in your Cloud Shell terminal:



1\. Build your updated project

npm run build



2\. Copy the SPA fallback (to ensure React Router doesn't 404 on refresh)

cp dist/index.html dist/200.html



3\. Deploy to your existing Surge domain

npx surge ./dist --domain YOUR-DOMAIN.surge.sh

(Replace YOUR-DOMAIN.surge.sh with the exact domain URL you generated previously, e.g. vois-shield-demo.surge.sh)







### Starting React Project

1. npm create vite@latest . -- --template react (or name instead of .)
2. npm install -D tailwindcss@3 postcss autoprefixer
3. npx tailwindcss init -p
4. &#x20;/\*\* @type {import('tailwindcss').Config} \*/
export default {
content: \[
"./index.html",
"./src/\*\*/\*.{js,ts,jsx,tsx}",
],
theme: {
extend: {},

&#x20;     },
plugins: \[],

}

5\.





### Download Zip



1\) How to zip

zip -r project\_backup.zip . -x "node\_modules/\*" ".git/\*" "dist/\*" ".cache/\*"



2)Download zip

cloudshell download project\_backup.zip



3)Unzip

unzip project\_backup.zip





## Git Hub Creds Manager:

1. Git hub Auth login Bash invoker: printf "protocol=https\\nhost=github.com\\n\\n" | git credential-manager erase
2. Git Logged in account checker: printf "protocol=https\\nhost=github.com\\n\\n" | git credential-manager get
GitHub.com -> Vodafone : Password -> gho\_j1IRJ0ALaEXPeJpN6l3yuUlHpOyIDZ4TfZU0
GitHub.Vodafone.com -> Password ->



3\. Install GitHub cli: winget install --id GitHub.cli



To switch from your current branch back to main: git switch main

4. for branches list check: Git branch
5. Branch status check: git status
6. Check the commits you've made: git log --oneline -15
7. Create New Branch: git checkout -b your-branch-name

7\. To add the updates: git add path/folder1/folder2
8. To commit: git commit -m "message"
9. Pushing the commits: git push -u origin Branch Name

10\. To Show current Branch: git branch --show-current
11. To check my commits in a branch: git log --oneline --decorate -20



Conflicts

1. Before creating PR use: git fetch origin
2. Try to merge with main: git merge origin main
if i get -> Already up to date. -> all good, there were no changes
If Git automatically merges it, also fine.

   If Git reports: -> CONFLICT (content): ... -> Resolve the Conflict

3.Conflict Resolve via cli: 1) keep main and override local-> git restore infra/terraform/s3.tf -> git pull origin main

4\. Resolve manually-> git stash -> git pull origin main -> git stash pop
5. Hard Main Reset: git reset --hard origin/main
6. List Stash and remove: git stash list -> git stash drop 'stash@{0}'



#### Git Nano steps:

1. Ctrl + O -> Write Out / Save

2.It will ask for the filename. Just press: Enter

3\. Ctrl + X ->to exit nano.



#### Initial Repo Setup:

git init

git add .

git commit -m "chore: initialize agentic Power BI template"

git branch -M main

git remote add origin https://github.com/abhayhs02/template-power-bi.git

git push -u origin main

git remote set-url origin <--url-->





Artifact Registry and Docker:

1. Image tags currently available in the python
package inside AIB's central dockerhub Artifact Registry repository -> gcloud artifacts docker tags list \\

&#x20; europe-west1-docker.pkg.dev/vf-grp-aib-prd-mirror/dockerhub/python \\

&#x20; --format="table(tag,version)"

