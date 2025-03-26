# 문제

PageViewController + UISegmentedControl 조합으로 왼쪽오른쪽 왔다 갔다 하는 친구를 만들다가 세그먼트 컨트롤의 왼쪽, 오른쪽이 잘리는 현상을 발견했다.

<img width="356" alt="image" src="https://github.com/user-attachments/assets/e4296a50-e49e-4ddb-8a9d-bb178e6f27b2" />

해당 상단 세그먼트 컨트롤을 만들면서 아래 블로그를 참고했는데,, 여기 블로그에서도 잘린다.

<br>

# 원인분석
내가 생각했을때 이게 잘리는 원인은 뭔가 기본 세그먼트 컨트롤 자체가 둥그니까 그 부분 때문에 잘린다고 생각했고 기본으로
`clipToBounds = true`가 되어있는 것 아닐까? 라고 생각했다.

<br>

# 시도한 해결책
<img width="376" alt="image" src="https://github.com/user-attachments/assets/7a7ff498-579d-49d4-9f2e-f6bfcd23ab62" />

첫 번째로는 상상으로만 뷰 위에 레이어를 하나 더 두고 움직이는 바를 구현해보는것은 어떨까? 라고 생각했다. 그치만 뷰에서 뷰컨트롤러가 해야할 책임이 많아질 것같아 다른 방법을 모색해보았는데 위에 원인 분석의 생각처럼 저것을 끄면 해결될 것 같다는 생각해 `clipToBounds = false`를 명시해주었다

<br>

# 결론
결과는,,, `clipsToBounds = false` 를 했더니 고쳐졌다 !!!!

<img width="324" alt="image" src="https://github.com/user-attachments/assets/54d51584-f201-4acc-8210-a1e71986a5ab" />


왼쪽오른쪽이 둥그렇게 안짤리는 모습, 기본 UI가 `clipsToBounds = true`로 되어있나보다..

<br>

# 참고자료(선택사항)
- [커스텀 세그먼트 컨트롤](https://ios-development.tistory.com/963)