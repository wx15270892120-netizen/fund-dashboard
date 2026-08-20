cd "/c/Users/014935/WorkBuddy/2026-08-20-09-50-33"
git clone https://github.com/wx15270892120-netizen/fund-dashboard.git fd
cd fd
cp ../deploy/index.html ../deploy/fetch_pe.py ../deploy/README.md ../deploy/.gitignore .
cp -r ../deploy/.github .
git add -A
git commit -m "基金综合看板 + 理杏仁PE百分位自动更新"
git push
