## **class DialogueUI**

### 클래스 설명
대화창을 띄워서 대화 시스템을 진행할 수 있고, 이를 보조하기 위한 기능들로 이루어진 클래스입니다.

### 클래스 변수
| 변수명 | 설명 |
| ------ | ------ |
| `public Resource resource` | 유저가 인게임에서 사용하게 되는 재화의 현재 수치입니다. |
| `public int life` | 유저가 게임오버를 막기위해 인게임에서 지켜야하는 라이프의 현재 수치입니다. |
| `public int currentTowerNumber`| 현재 배치된 타워의 개수의 수치입니다. |
| `public int maxTowerNumber`| 최대로 배치가능한 타워의 개수의 수치입니다.eeeeeeeeeeeeeeee |

### public 함수
| 함수명 | 설명 |
| ------ | ------ |
| `void Init()` | 변수들의 초기값을 설정합니다. |
| `void MakeDialogueBox()` | 기본 설정에 따라 대화상자를 만듭니다. |
| `void SetDialogueBox(int width, int height, int layer, Vector3 position)` | 대화상자의 위치, 크기와 레이어를 설정합니다. |
| `void MakeArt()` | 입력받은 정보와 이미지를 활용해 아트를 적절한 위치에 만듭니다. |
| `void PrintText()` | 입력받은 텍스트를 대화상자에 출력합니다. |