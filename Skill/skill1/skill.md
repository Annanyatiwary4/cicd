SKILL TASK-1 

echo "# my-first-repo" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/cmrai.pottasiri/my-first-repo.git
git push -u origin main

step 2:
git checkout main
git checkout -b feature1   
echo "# my-first-repo" >> file1.txt   
git add file1.txt
git commit -m "Add file1.txt in feature1"
git push origin feature1

step3:
git checkout main
git merge feature1 -m "Merge frontend branch"
git merge feature2 -m "Merge backend branch"
git push origin main


