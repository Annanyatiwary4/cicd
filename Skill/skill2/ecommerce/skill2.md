
SKILL2 -2

 STEP1: 
echo "# ecommerce" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/cmraipottasiri/ecommerce.git
git push -u origin main

STEP2: 
git branch frontend 
git checkout frontend
git add frontend/
git commit -m "frontend committed"
git push -u origin frontend

step 3:
git checkout main
git branch backend
git checkout backend
git add backend/
git commit -m "backend committed"
git push -u origin backend


step4:

git checkout main
git merge frontend -m "frontend committed"
git merge backend -m "frontend committed"
git push -u origin main

