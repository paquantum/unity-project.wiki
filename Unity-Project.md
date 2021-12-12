Unity와 Oculus Quest2를 사용하여 VR로 개발했습니다.
소설 속 이야기를 VR로 구현하였으며, 이야기에 어울리는 색상과 Asset을 사용했습니다.


1. 정화작업을 하는 장면으로 비트세이버 게임에서 아이디어를 가져와 구현했습니다.
- Collider와 Raycast를 사용해서 충돌을 감지했으며, Tag를 구분해서 물음표 모양일 경우 오른쪽 상단의 UI가 채워지고 돌 모양에 부딪히면 왼쪽 상단의 피가 감소합니다.
- 양쪽 Controller에 충돌 감지하는 Script를 달아놔서 거의 동시에 같은 물체를 양손으로 벨 경우 2개 오브젝트가 충돌한 걸로 인식되어 오른쪽 상단의 UI가 2개 바뀌는 문제가 있었습니다.
- 이를 해결하기 위해 고민하다가 Script에 충돌 전에 변수가 True일 경우만 진입해서 바로 False로 잠그고 작업이 끝난 후 일정시간 후에 True로 변하게 했더니 문제를 해결할 수 있었습니다. 
<img width="1121" alt="포폴img1" src="https://user-images.githubusercontent.com/22573366/144397066-83d64634-c9a9-499b-9f3d-568f7a5f8399.png">

<img width="766" alt="포폴img1_1" src="https://user-images.githubusercontent.com/22573366/144397171-03e7ec0e-80a8-4d06-8e2d-dc58a1aaae0b.png">


***

2. 디졸브 효과를 사용하여 진행도에 따라 행성 모습이 변하는 모습을 구현했습니다.
- 해당 Scene 이후로는 앞에 정화작업의 성공, 실패 여부에 따라 모습이 달라지는데, 이를 GameManager에서 Static 변수로 관리해서 성공과 실패 각각의 필요한 수치나 배경을 보여줬습니다.
- 디졸브 에셋을 구매해서 동작 방식을 이해하고 해당 Scene 행성에 적용했습니다.
<img width="750" alt="포폴img2_2" src="https://user-images.githubusercontent.com/22573366/144397297-8f1a5b8e-91ce-419d-ac3b-dd24a3d01701.png">


***

3. 불빛이 깜박거리도록 하여 사용자가 다음 진행할 곳을 유도하도록 구현했습니다.
- 처음에 림라이트 에셋을 적용하기 위해 동작 방식을 이해하고 해당 부분에 적용해 봤으나, 해당 에셋 부분에 제대로 적용이 되지 않았습니다.
- 그래서 애니메이션을 이용해 파란 빛을 깜박거리도록 해서 사용자에게 알려주고 있습니다.
<img width="1033" alt="포폴img3" src="https://user-images.githubusercontent.com/22573366/144397549-85600779-c4d8-497d-aa03-68e00fdf50b0.png">


***

4. 소설책 속 안에 있음을 보여주기 위해 책 애니메이션을 사용하고 각 Scene의 이미지를 다시 한 번 보여주도록 구현했습니다.
<img width="1048" alt="포폴img4" src="https://user-images.githubusercontent.com/22573366/144397590-45029f2c-e63b-43cf-b2d0-2d5c8fb2c15f.png">