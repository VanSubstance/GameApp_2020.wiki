# 기본 UI(BasicUI)
레이어 : 0
- 덱 관리 버튼 → DeckCompositionUI
- 대장간 버튼 → TowerTechManageUI

# 상단 메뉴 UI(MenuUI)
레이어 : 최상위
- 소지 재화 표시 UI(StatusUI)
- 퀵메뉴 열람 버튼 → 퀵메뉴 패널  /// 별개의 UI일 수도 있음
- 도감 버튼 → DictionaryUI
- 상점 버튼 → StoreUI /// 밖으로 빼야할 가능성?
- 설정 버튼 → SettingUI
- (계정 버튼)  /// 통합 가능?
- (도움말 버튼)

# 월드 UI(WorldUI)
레이어 : -1
- 각 레벨의 버튼 → LevelSelectionUI

# 레벨 선택 UI(LevelSelectionUI)
레이어 : 1
- 레벨 제목 패널(상단 패널)(TopPanel)
- 레벨 정보 패널(왼쪽 패널)(LeftPanel) → 맵 정보 패널(default), 적 정보 패널, 내 덱 패널
- 맵, 업적 및 버튼 패널(오른쪽 패널)(RightPanel) → DeckDetailUI, 게임시작

# 덱 편성 UI(DeckCompositionUI)
레이어 : 2
- 제목 패널(상단 패널)(TopPanel)
- 라운드 선택 패널(왼쪽 패널)(LeftPanel) → 적 정보 패널, DeckDetailUI(?)
- 타워 정보 패널(오른쪽 상단 패널)(RightTopPanel)
- 타워 목록 패널(오른쪽 하단 패널)(RightBottomPanel)

# 덱 상세 편성 UI(DeckDetailUI)
레이어 : 2 or 3  /// 덱 편성UI와의 관계에 따라 다름
- 제목 패널(상단 패널)(TopPanel)
- 타워 선택, 목록 패널(왼쪽 패널)(LeftPanel)
- 타워 정보 패널(오른쪽 패널)(RightPanel) → 돌아가기, TowerTechManageUI, 게임시작

# 대장간 UI(TowerTechManageUI)
레이어 : 3 or 4  ///덱 편성UI와의 관계에 따라 다름
- 제목 패널(상단 패널)(TopPanel)
- 타워 종류 및 선택 패널(중앙 패널)(MiddlePanel)  /// 필터링 기능 유무?
- 타워 정보 패널(왼쪽 하단 패널)(LeftBottomPanel)
- 타워 테크트리 패널(오른쪽 하단 패널)(RightBottomPanel)

# 도감 UI(DictionaryUI)
레이어 : 2
- 제목 패널(상단 패널)(TopPanel)
- 적 종류 및 선택 패널(왼쪽 패널)(LeftPanel)  /// 필터링 기능 유무?
- 적 정보 패널(오른쪽 패널)(RightPanel)