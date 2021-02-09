# 기본 UI(BasicUI)
레이어 : 0
- 레벨 기본 설정 버튼 → LevelSettingUI /// 몇 챕터-라운드-레벨 설정과 스테이지의 크기 설정
- 타일 종류 선택 버튼 → TileSelectionUI /// 특정 타일을 어떤 종류의 타일로 설정할 것인가?
- 경로 관리 버튼 → PathManagementUI /// 경로는 어떤 것이 있고 해당 경로는 어떻게 설정돼있는가?
- 웨이브 관리 버튼 → WaveManagementUI /// 적 웨이브는 어떻게 구성돼있고, 적들에 대한 각종 설정이 어떻게 돼있는가?
- 레벨 저장, 불러오기 버튼 → FileManagementUI

# 스테이지 UI(StageUI)
레이어 : -1
레벨에 대해 설정한 스테이지의 크기에 맞춰 타일이 스테이지에 깔려있다. /// 타일에 대한 정의, 스테이지 설계 후 내용 추가 필요

# 레벨 기본 설정 UI(LevelSettingUI)
레이어 : 1
- 챕터, 라운드, 레벨 입력 기능 /// 테마가 챕터에 따라 달라짐?
- 스테이지 크기 설정 기능

# 타일 종류 선택 UI(TileSelectionUI)
레이어 : 1
- 타일의 종류가 나열되어 있는 인터페이스
- 인터페이스에서 원하는 종류의 타일을 선택후 StageUI의 타일을 선택하면 해당 타일의 종류를 바꿔주는 기능

# 경로 관리 UI(PathManagementUI)
레이어 : 1
- 경로를 추가/수정/제거하는 기능
- 추가한 경로를 선택 시 StageUI의 타일 중 경로를 설정할 수 있는 타일의 클릭이 활성화되며 해당 타일 클릭 시 경로를 이어나갈 수 있음.
- (경로를 선택 시 현재 설정된 경로의 상태를 시각적으로 보여줄 수 있음)

# 웨이브 관리 UI(WaveManagementUI)
레이어 : 1
- 각 레벨의 버튼 → LevelSelectionUI

# 레벨 저장, 불러오기 UI(FileManagementUI)
레이어 : 1
- 각 레벨의 버튼 → LevelSelectionUI