<details>
<summary>😃 [Pull Request 하기]</summary>
<div markdown="1">

commit & push 하여 원격저장소 나의 브랜치에 문제풀이를 올렸다면 

master 브랜치에 병합 요청을 해보겠습니다.

#### 왜 하나요?

- Pull request 내역을 통해 문제풀이를 팀원들과 공유하여 코드리뷰를 하기 위해

- 내 브랜치에는 내 코드만, matser 브랜치에는 우리 모두의 코드를 한눈에 보기 위해


**저장소의 Pull Request 항목으로 와서 빨간박스 둘 중 하나 아무거나 클릭해줍니다.**


![git11](https://user-images.githubusercontent.com/76927397/147427253-7fbfb059-d745-4ad8-a0cb-372e6c2c5886.PNG)


밑으로 내리다 보면 다음과 같이 변경 내역을 모두 확인할 수 있습니다.

![git13](https://user-images.githubusercontent.com/76927397/147427491-88ea9042-d08d-4577-bd55-9864e59a0a08.PNG)

	
	
**어디에서 어디로 Pull Request 하는지 잘 확인하고 해줍니다.** 

![git12](https://user-images.githubusercontent.com/76927397/147427425-ff4ea820-a335-4b61-bcbd-69ce7e72d97b.PNG)


Pull Request 끝! 쉽죠? 그나저나 커밋 메시지 규칙이랑 풀리퀘스트 이름 규칙 틀렸네요

Pull Request 는 한 주간 한 번 하시면 됩니다. 커밋 푸쉬한 내 코드들은 알아서 여기 쌓일 것입니다.
	
</div>
</details>




<br>




<details>
<summary>😃 [ETC]</summary>
<div markdown="1">

#### 커밋을 잘못했어요 고치고 싶어요!

코드 복붙 실수나 메시지를 잘못작성했거나 이미 커밋했는데 뭘 더 추가하고 싶거나 수 있습니다.

**`git commit -amend` 명령어 사용하기**

변경이 있다면 `git add` 를 해주고

커밋 명령어에 -amend 를 붙여주면 `바로 이전 커밋`을 덮어써주게 됩니다.


#### 이미 예전에 올린 부분인데 다시 수정하고 싶어요!

상관없습니다 커밋 규칙에 맞게 commit push 하시면 Pull Request에 변경이력과 함께 쌓입니다.
 	
	
</div>
</details>




<br>




<details>
<summary>😃 [주간 스터디 후 꼭 해야 할 것!!!!!!!]</summary>
<div markdown="1">

우리는 주간 스터디 후 각자 `PR(Pull Request)` 한 코드들을 `master` 브랜치에 합칠 것입니다.

그렇다면 우리가 원격 저장소로부터 `clone` 해서 만들었던 로컬 저장소는?

알아서 업데이트될까요?? **아닙니다**.

**따라서 주간 스터디 후 `첫 문제 풀고 commit 하기 전`에 다음과정을 꼭 진행해주셔야 됩니다** 

<br>
	
master 브랜치로 작업공간을 옮긴다.

```shell
$ git checkout master
```


원격 저장소의 master 브랜치 내용으로 내 master 브랜치의 내용물들을 업데이트한다.
	
```shell
$ git fetch
$ git pull origin master
```

이렇게 하면 로컬에서도 내 브랜치로는 내 코드들을 보고 , 작업하고
	
마스터 브랜치로 작업공간을 옮기면 스터디원들의 코드도 모두 볼 수 있게 됩니다.

**단 마스터 브랜치로 직접 작업하시면 안됩니다.**

</div>
</details>


