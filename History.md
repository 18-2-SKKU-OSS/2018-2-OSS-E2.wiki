# History of the project
&nbsp;&nbsp;프로젝트 진행 과정에 대한 설명입니다.
## Nov 13 - Nov 20
- **deciding project**
<br>

## Nov 21 - Nov 27
- **_understanding the project_**
- **_divide roles_**
- **issue created**
    - **modify github page** by. `김현주`, `류성희`
    - **modify room furniture** 의견 제시 by. `김현주`
        - 가구 asset 바꾸기
        - 내부 광원 추가 의견 제시됨 by. `유태우`
    - **change texture of wall & floor** 의견 제시 by. `김현주`
    - **wiki update and create readme needed** 의견 제시 by. `장윤서`
- **commits**
    - copy the project files by. `김현주`

**<특이사항>**  
repository 이동으로 인해 issue가 지워져서 다시 작성하여 기록상으로는 Nov 28 이후에 작성한 것으로 나타납니다만 그 이전에 올린 issue를 다시 옮겨놓은 것입니다.  
<br>

## Nov 28 - Dec 4
- **issue created**  
    - **_beta testing result_** by. `장윤서`  
        - 클로즈베타테스트 활동 진행, 게임 진행시에 발생된 문제점(bug) 발견 및 의견에 관한 issue를 작성  
    - **need to optimize code**  
        - modify spaghetti codes 필요성 제시 by. `류성희`  
    - **_add more objects_**  
        - 내부 광원 추가로 광원 on/off하는 상호작용 object 추가 by. `유태우` <br>
            -> Dec 1) 내부 광원을 키고 끄는 기능을 하는 스트립트 제작 시작. 1차 수정으로 필드를 최소화하고자함.  
    - **c_hange UI & Add character_** by. `서유영`  
        - 게임 컨셉에 맞는 UI로 전환을 위한 아트를 찾는 과정이 진행중.
        - 캐릭터 디자인 추가  
    - **Wiki updated** by. `장윤서`  
        - 선정된 프로젝트에 관한 소개, 활동 계획, 개인별 역할에 대한 부분 추가 완료.
- **commits**
    - **_create SwitchLight.css_** by. `유태우`
        - 내부 광원 추가를 위한 스트립트를 작성함.  
<br>

## Dec 5 - Dec 11
- **issue created**
    - **Wiki updated** by. `장윤서`
        - Nov 28 ~ Dec 4까지 진행된 팀 활동 내역 추가 완료.
        - issue의 comment를 참고하여 프로젝트 활동 내용과 프로젝트 소개 내용 추가적으로 작성.
        - 본 프로젝트에 실수로 commit하여 기록이 남았다는 modify request를 받아 특이사항으로 wiki에 내용 추가
        - 문서 형식 수정 및 진행경과에 대한 부분 지속으로 추가 작성
    - **_beta testing result(version 2) updated_** by. `장윤서`
        - 지난 베타테스팅 결과에서 해결된 부분과 새로 발견된 문제에 대해 작성.
    - **Wiki comment** by. `김현주`
        - Wiki 내용에 대해 보완할 점들에 관한 의견을 제시해줌.
    - **index.html 옮기기 요청** by. `김현주`
        - commit에서 index.html을 생성하였음. by. `류성희`
    - **Readme modify request** by. `김현주`
        - Scence 화면 수정으로 인해 수정된 캡쳐 사진으로 교체할 수 있도록 함.
- **진행된 일과 commit**
    - **README.md 작성** by. `장윤서`
        - 프로젝트 소개, 게임 메뉴얼, 프로젝트의 보완해야할 부분에 대해 작성.
        - [README.md](https://github.com/18-2-SKKU-OSS/2018-2-OSS-E2/blob/master/README.md)
    - **add abstract class 'MissionManager'** by. `류성희`
        - 어떤 기능??
    - **add .gitignore** by.`김현주`
        - 유니티 내부에 너무 metadata가 많아서 이를 위해 .gitignore 파일을 커밋
    - **__Create index.html__** by. `류성희`
        - team page 제작을 위한 html로 issue의 request에 의해 생성됨.
    - **_Modify sofa area at the living room_** by.`김현주`
        - Change the position of the sofa
        - Change the sofa asset
        - Add new sofa (1 person)
        - Change the little table in front of sofa
        - Move TV and its table a bit to match the sofa position
    - **_Add living room furniture_** by. `김현주`
    - **_Change texture of floor and wall_** by. `김현주`
    - **Wiki 보완 및 수정** by.`장윤서`
        - History page를 새로 만들어서 프로젝트 진행과정에 대한 자세한 내용을 옮겨적고 Wiki Home에 링크를 걸어둠
        - Wiki Home에 새로 바뀐 게임 UI 추가
    - **_update Github page_** by. `김현주`
    - **README.md 수정** by. `장윤서`
        - 깨진 형식 및 오류, 오타 수정
        - 프로젝트 소개 부분 보완
        - contents 목차 수정
        - 사진 배치 형식 및 사이즈 변경
        - 코드 및 UI 수정으로 인한 version update를 나타냄. (이미지 수정 및 보완 설명)
        - 앞으로 해야하는 내용에 대한 부분 추가
    - **level modified by moving trashes** by. `김현주`
    - **_UI change_** by. `서유영`
    - **add annotation for CleanableDish.cs** by. `류성희`
    - **add annotation for MissionManager.cs** by. `류성희`
        - 다양한 스테이지와 미션의 확장성을 위해 생성
    - **add annotation for StageManager.cs** by. `류성희`
        - 스테이지 1만 실행 가능하게 되어 있는 StageManager 수정
    - **Catch a bug** by. `류성희`
        - TrashManager의 skill에 존재했던 버그 수정
    - **Make scalability for CleanDishManager's skill** by. `류성희`
    - **Make CleanDishProtoManager scalable** by. `류성희`

**<특이사항>**<br>
본 프로젝트인 URGS에다가 실수로 commit한 기록을 남겼습니다. 다시 새로이 repository에 반영하였습니다.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[back to Wiki home](https://github.com/18-2-SKKU-OSS/2018-2-OSS-E2/wiki)

### 작성자 `장윤서`