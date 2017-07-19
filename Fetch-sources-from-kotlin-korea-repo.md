* Clone
  * fork 한 저장소를 PC의 작업공간에 clone 합니다.

    ``$ git clone YOUR_ACCOUNT/Minimal-Todo``

  * clone 한 저장장소 디렉토리로 이동합니다.
   
    ``$ cd Minimal-Todo``

  * kotlin-korea의 저장장소를 ktkr 이라는 이름의 remote 저장소로 등록합니다.

    ``$ git remote add ktkr https://github.com/kotlin-korea/Minimal-Todo``

* After PR and Merge
  * 저장소의 현재 branch를 master로 초기화합니다.

    ``$ git checkout -B master origin/master``

  * kotlin-korea의 소스를 현재 저장소로 긁어옵니다.

    ``$ git fetch ktkr``


  * 긁어온 kotlin-korea의 master 브랜치를 위에서 초기화 했던 master 브랜치와 병합합니다.

    ``$ git merge ktkr/master``

  * 병합한 master 브랜치를 자신의 github 저장소에 올립니다.

    ``$ git push origin master``
