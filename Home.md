Welcome to the sum-speaker wiki!

1. install ubuntu 16.04 in your machine (based on windows platform) 

 - docker for windows( window 10 )
    --> https://www.docker.com/community-edition#/download
 - **docker toolbox ( under window10 : window 8, 7 ....)**
    --> https://docs.docker.com/toolbox/overview/#whats-in-the-box

reference : https://steemit.com/kr/@mystarlight/docker

or virtualbox image ( 이 부분은 구글링 등을 통한 다른 설치 가이드 참고 )

2. 바탕화면의 Kitematic (Alpha) 클릭
  - 계속 실패 시 전원 on/off 후 재시도 ( 안되면 메뉴에서 virtualbox 선택 )
  
3. 이미지 search에서 django-nginx-mysql 





############################################

pull request 할 때 자기 저장소에 fork한 저장소가 remote 보다 뒤쪽 버전일 경우 동기화

1. 내 저장소 fork한 것을 로컬에 clone하기
2. git remote add upstream git@github.com:sum-speaker/sum-speaker.git
3. git fetch upstream  ( remote 소스 떙겨옴)
4. git checkout master
5. git merge upstream/master

############################################

db clear
--> Keywords : 127.0.0.1:8000/debug/cleardb


< 전체 reset >

find ./ -type d -name \_\_pycache\_\_ -exec rm -rf {} \\;

rm db.sqlite3 sum_summary/migrations/\*.py accounts/migrations/\*.py

python manage.py makemigrations

python manage.py migrate


############################################
