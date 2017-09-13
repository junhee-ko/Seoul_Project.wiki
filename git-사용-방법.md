##git 사용방법

>####glit clone vs git pull

>git clone 은 git remote add + git pull 과 거의 같다.
>git pull 은 git fetch + git merge 와 (거의) 같다.

<pre><code>git clone https://github.com/KoJunHee/Seoul_Project.git </code></pre>

>checkout -> Switched branch

<pre><code>git branch sjw // 자기 이니셜
git checkout sjw </code></pre>



####git merge 방법

>자신의 branch로 이동 후  <br>
>add,commit,push
  
<pre><code>git checkout sjw //자신의 branch로 이동
git add --all
git commit -m 'comment'
git push origin sjw
</code></pre>



>https://github.com/KoJunHee/Seoul_Project 에 접속 후 
><br> new pull request 클릭 
><br> master branch를 base로 하고 자신의 branch와 compare 
><br> 충돌 발생시에 Web 으로 edit 하여 수정 후 merge complete

###git 사용 규칙

1. 항상 pull을 하고서나서 코딩하기
2. merge 후에 카카오톡으로 말해주기 
3. IDE 설정 파일 넣지 않기 
><br>ex /.idea folder
><br>ignore 방법 
><br>.gitignore 에 파일이름 추가
 


