## 디스코드 웹훅 설정

1. 우선 디스코드의 서버 설정에 들어가서 앱 → 연동 부분을 클릭 한다.

2. 연동 부분에 들어가면 “웹후크” 부분을 클릭한다.

3. 새로운 웹후크를 생성하고 이름을 정해준 후 해당 알림을 받을 채널을 설정한다.

4. 그런 후 “웹후크 URL 복사” 버튼을 클릭해서 URL을 복사한다.

## 깃허브 프로젝트 설정

1. 우선 알림을 받을 repository의 setting 란으로 들어간다.

2. 그러고 나서 code and automation에서 Webhooks 탭을 클릭한다.

3. add webhook을 클릭 한다

4. 아까 디스코드에서 복사한 webhook 주소를 Payload URL을 붙여 넣은뒤 `/github`라는 문자열을 추가한다.

5. 그러고 나서 **Which events would you like to trgger this webhook?** 란에서 어떤 행동들을 알림을 줄지 선택할 수 있다.

6. 제대로 추가했다면 알림이 잘 오게 된다.
