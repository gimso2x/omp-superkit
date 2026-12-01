# UX psychology — Korean quick reference (54 entries)

Condensed from [ydj515/ui-pattern-atlas](https://github.com/ydj515/ui-pattern-atlas) (MIT, snapshot f636e65, 2026-11-30) `src/entities/pattern/catalog/*/{pattern.tsx,guide.ts}` for the six "UX 심리" topics. Real-service examples from the source are deliberately omitted: they are reconstructions, not verified facts — do not cite a named company as using a pattern. Slugs are atlas catalog entries (live demo at `https://ui-pattern-atlas.pages.dev/`), not files in this skill.

Load when a screen decides *how people choose or commit*: menus and option counts, defaults and consent, pricing tables, onboarding/progress, urgency or scarcity copy, cancellation flows, or when picking a research method to validate a design. Use it as a checklist of effects and their misuse, not as visual direction. Dark patterns are review criteria: never implement them; flag them in existing UI.

Format per entry: **한글명 (English)** `slug` — 요약. 쓸 때 / 피할 때 / 대안(slug).

## UX laws — 화면 배치·선택·기억

**심미적 사용성 효과 (Aesthetic-Usability Effect)** `aesthetic-usability-effect` — 보기 좋게 정돈된 화면은 더 쓰기 쉽게 느껴진다.
- 쓸 때: 첫 화면의 여백·정렬·글자 크기 위계를 다듬을 때 / 신뢰가 중요한 결제·가입·온보딩 화면의 시각 완성도를 높일 때
- 피할 때: 장식과 시각 효과 때문에 핵심 버튼이나 오류 문구가 안 보일 때 / 실제 흐름의 결함을 고치지 않고 겉모양만 다듬어 넘기려 할 때
- 대안: 폰 레스토프 효과 `von-restorff-effect`, 사용성 테스트 `usability-test`

**선택 과부하 (Choice Overload)** `choice-overload` — 대안이 많고 비교가 어려우면 결정을 미룬다.
- 쓸 때: 상품 진열, 요금제, 템플릿 고르기 화면 / 처음 쓰는 사람에게 시작점을 줄 때
- 피할 때: 원하는 것을 정확히 아는 사람에게 선택지를 숨길 때 / 추천을 회사에 유리한 것으로만 채울 때
- 대안: 힉의 법칙 `hicks-law`, 필터 칩 `filter-chip`

**도허티 임계 (Doherty Threshold)** `doherty-threshold` — 0.4초 안에 반응해야 몰입이 끊기지 않는다.
- 쓸 때: 채팅 전송, 좋아요, 할 일 체크처럼 반복 빈도가 높은 동작 / 네트워크 응답이 0.4초를 넘길 수 있을 때 스켈레톤·진행 표시로 즉시 반응할 때
- 피할 때: 결제 승인·송금처럼 서버 확정 전 완료로 오해하면 안 되는 동작 / 실패했을 때 되돌리기 안내 없이 성공한 것처럼만 보이게 둘 때
- 대안: 낙관적 업데이트 `optimistic-ui`, 스켈레톤 `skeleton`

**피츠의 법칙 (Fitts's Law)** `fitts-law` — 크고 가까운 버튼이 누르기 쉽다.
- 쓸 때: 결제, 보내기처럼 주요 버튼의 크기와 위치를 정할 때 / 모바일에서 엄지가 닿는 영역을 고려할 때
- 피할 때: 삭제처럼 실수하면 곤란한 버튼을 크고 가깝게 둘 때 / 모든 버튼을 크게 만들어 위계가 사라질 때
- 대안: 탭 제스처 `tap`, 하단 고정 버튼 `sticky-action-bar`

**힉의 법칙 (Hick's Law)** `hicks-law` — 선택지가 많을수록 결정이 느려진다.
- 쓸 때: 메뉴, 고객센터 첫 화면처럼 첫 선택을 고르게 할 때 / 선택지를 묶을지 펼칠지 정할 때
- 피할 때: 숙련자가 많은 항목을 빠르게 훑는 도구(펼쳐 두는 편이 빠를 수 있음) / 묶음 이름이 모호해 오히려 헤맬 때
- 대안: 선택 과부하 `choice-overload`, 피츠의 법칙 `fitts-law`

**제이콥의 법칙 (Jakob's Law)** `jakobs-law` — 사람들은 익숙한 방식대로 기대한다.
- 쓸 때: 머리글, 장바구니, 검색 위치를 정할 때 / 새로운 배치가 정말 필요한지 따질 때
- 피할 때: 관습이 분명히 불편해 바꿀 근거가 있을 때(그때도 점진적으로) / 모든 화면을 다른 서비스와 똑같이 베낄 때
- 대안: 피츠의 법칙 `fitts-law`, 고정 헤더 `fixed-header`

**공통 영역의 법칙 (Law of Common Region)** `law-of-common-region` — 같은 테두리나 배경 영역 안에 담긴 요소들은 하나의 그룹으로 인식된다.
- 쓸 때: 주문 요약, 대시보드 지표, 설정 섹션처럼 서로 다른 성격의 정보 블록을 명확히 나눌 때 / 여백만으로 경계가 약한 밀도 높은 화면에서 배경색이나 얇은 테두리로 그룹을 강조할 때
- 피할 때: 상자 안에 상자를 여러 겹 중첩해 시각적 잡음만 커질 때 / 간단한 여백 조절(근접성의 법칙)만으로 충분히 구분되는 단순 레이아웃
- 대안: 근접성의 법칙 `law-of-proximity`, 카드 `card`

**근접성의 법칙 (Law of Proximity)** `law-of-proximity` — 가까이 놓인 요소일수록 서로 관련된 하나의 그룹으로 인식된다.
- 쓸 때: 폼 라벨과 입력칸, 제목과 본문처럼 서로 짝을 이루는 요소를 여백 차이만으로 분명히 묶을 때 / 구분선이나 박스를 남발하지 않고 화면을 깔끔하게 정돈하고 싶을 때
- 피할 때: 서로 관련 없는 요소를 단지 공간이 남는다는 이유로 바짝 붙여 배치할 때 / 내부 여백과 외부 여백이 비슷해 어떤 그룹에 속하는지 모호해질 때
- 대안: 공통 영역의 법칙 `law-of-common-region`, 유사성의 법칙 `law-of-similarity`

**유사성의 법칙 (Law of Similarity)** `law-of-similarity` — 모양·색·크기가 비슷한 요소는 서로 같은 기능이나 성격으로 인식된다.
- 쓸 때: 링크, 보조 버튼, 태그처럼 같은 기능을 하는 요소를 일관된 색·모양·크기로 통일할 때 / 클릭 가능한 요소와 클릭할 수 없는 배지를 시각적으로 분명히 갈라 오해를 줄일 때
- 피할 때: 일반 텍스트와 링크를 거의 같은 색으로 두어 누를 수 있는지 구분이 안 될 때 / 삭제 같은 위험 동작을 일반 보조 버튼과 똑같이 꾸며 실수를 유발할 때
- 대안: 폰 레스토프 효과 `von-restorff-effect`, 근접성의 법칙 `law-of-proximity`

**밀러의 법칙 (Miller's Law)** `millers-law` — 한 번에 기억할 수 있는 정보는 7±2개 안팎이다.
- 쓸 때: 카드 번호, 전화번호, 인증번호처럼 긴 숫자를 입력하거나 읽을 때 / 긴 폼이나 설정 목록을 주제별 묶음으로 나눌 때
- 피할 때: 항목 수를 무조건 7개 이하로 잘라 필요한 정보까지 숨길 때 / 서로 관련 없는 항목을 억지로 한 묶음에 넣을 때
- 대안: 입력 마스크 `input-mask`, 힉의 법칙 `hicks-law`

**파킨슨의 법칙 (Parkinson's Law)** `parkinsons-law` — 작업은 완료하기 위해 주어진 시간만큼 끝없이 늘어난다.
- 쓸 때: 가입, 설문, 결제처럼 사용자가 미루거나 이탈하기 쉬운 다단계 작업 / 예상 소요 시간("약 1분")과 자동 완성·기본값을 함께 제공해 완료 속도를 높일 때
- 피할 때: 긴 계약 검토나 신중한 설정처럼 시간을 충분히 들여 확인해야 하는 작업에 인위적인 카운트다운 압박을 줄 때 / 실제 소요 시간보다 과장되게 짧은 시간을 적어 신뢰를 잃을 때
- 대안: 점진적 공개 `progressive-disclosure`, 힉의 법칙 `hicks-law`

**피크엔드 법칙 (Peak-End Rule)** `peak-end-rule` — 가장 강한 순간과 끝이 기억을 정한다.
- 쓸 때: 완료 화면, 배송 완료 알림을 설계할 때 / 긴 흐름의 마지막 단계를 다듬을 때
- 피할 때: 중간의 큰 불편을 끝의 연출로 덮으려 할 때 / 끝 화면을 광고로 채울 때
- 대안: 완료 화면 `success-screen`, 축하 효과 `confetti`

**포스텔의 법칙 (Postel's Law)** `postels-law` — 받는 입력은 너그럽게 허용하고 내보내는 출력은 엄격하게 일관성을 유지한다.
- 쓸 때: 전화번호, 카드번호, 우편번호, 날짜처럼 사람이 하이픈·공백을 섞어 입력하기 쉬운 폼 / 대소문자나 앞뒤 공백 때문에 불필요한 오류를 내지 않고 자동으로 다듬어 줄 때
- 피할 때: 보안 토큰·비밀번호처럼 한 글자라도 임의로 변형하면 안 되는 민감한 입력 / 의도가 모호한 입력을 사용자 확인 없이 과도하게 추측해 잘못 저장할 위험이 있을 때
- 대안: 텍스트 필드 `text-field`, 점진적 공개 `progressive-disclosure`

**점진적 공개 (Progressive Disclosure)** `progressive-disclosure` — 지금 필요한 것만 보여 주고 나머지는 필요할 때 연다.
- 쓸 때: 자주 쓰는 기본 설정과 가끔 쓰는 고급 옵션을 분리할 때 / 특정 조건을 고르기 전에는 아직 쓸 일이 없는 하위 옵션을 숨길 때
- 피할 때: 결제 금액·수수료·해지 방법처럼 꼭 봐야 하는 중요 정보를 감출 때 / 단계를 너무 깊게 숨겨 자주 쓰는 기능까지 찾기 어려울 때
- 대안: 디스클로저 `disclosure`, 힉의 법칙 `hicks-law`, 테슬러의 법칙 `teslers-law`

**계열 위치 효과 (Serial Position Effect)** `serial-position-effect` — 목록에서 맨 처음과 맨 마지막 항목이 가장 잘 기억된다.
- 쓸 때: 하단 탭 바나 상단 내비게이션에서 가장 중요한 목적지를 맨 앞과 맨 끝에 배치할 때 / 온보딩 슬라이드나 랜딩 페이지에서 핵심 메시지를 첫 화면과 마지막 요약에 둘 때
- 피할 때: 연대순, 알파벳순, 단계별 순서처럼 고유한 논리 순서가 우선인 목록 / 항목이 너무 많아 가운데 항목을 아예 찾을 수 없게 될 때(그룹화·검색 제공)
- 대안: 하단 탭 바 `bottom-tab-bar`, 밀러의 법칙 `millers-law`

**테슬러의 법칙 (Tesler's Law)** `teslers-law` — 줄일 수 없는 복잡성은 시스템이 대신 떠안는다.
- 쓸 때: 출발지·우편번호·시간대처럼 시스템이 자동으로 추론할 수 있는 입력 / 파일 형식 변환이나 이미지 크기 조정처럼 기술적 설정을 감출 때
- 피할 때: 자동 추론이 틀렸을 때 사용자가 수정할 길을 막아 둘 때 / 중요한 권한·결제 조건까지 숨겨 통제감을 잃게 할 때
- 대안: 기본값 효과 `default-effect`, 배송지 입력 `address-form`

**폰 레스토프 효과 (Von Restorff Effect)** `von-restorff-effect` — 튀는 하나가 기억에 남는다.
- 쓸 때: 요금제, 옵션 중 추천을 알릴 때 / 중요한 경고나 새 기능을 목록에서 드러낼 때
- 피할 때: 여러 개를 동시에 강조할 때(아무것도 튀지 않음) / 사용자에게 불리한 선택지를 튀게 만들 때
- 대안: 앵커링 `anchoring`, 배지 `badge`

**자이가르닉 효과 (Zeigarnik Effect)** `zeigarnik-effect` — 끝내지 못한 일이 계속 떠오른다.
- 쓸 때: 프로필, 설정 체크리스트처럼 단계가 있는 일 / 남은 일이 무엇인지 보여 줄 때
- 피할 때: 필요 없는 정보를 채우게 하려고 진행률을 띄울 때 / 100%를 일부러 늦게 만들 때
- 대안: 설정 체크리스트 `setup-checklist`, 프로그레스 바 `progress-bar`

## Cognitive bias — 판단을 기울이는 경향

**편승 효과 (Bandwagon Effect)** `bandwagon-effect` — 많은 사람이 선택했다는 이유만으로 같은 선택을 따르려는 편향.
- 쓸 때: 인기 상품·베스트셀러·추천 요금제를 보여 줄 때 실제 어떤 사용자층에 적합한지 맥락을 함께 밝힐 때 / 선택지가 많아 막막한 신규 사용자에게 검증된 출발점을 안내할 때
- 피할 때: 근거 없는 "가장 인기" 배지를 비싼 상품에 붙여 무리한 업셀을 유도할 때 / 개인의 조건(예산, 인원, 용도)이 훨씬 중요한 선택에서 인기 순위만 앞세울 때
- 대안: 사회적 증거 `social-proof`, 프레이밍 효과 `framing-effect`

**기본값 효과 (Default Effect)** `default-effect` — 미리 정해 둔 옵션을 그대로 선택하는 경향.
- 쓸 때: 설정, 금액, 요금제의 기본 선택을 정할 때 / 개인정보 기본 설정을 검토할 때
- 피할 때: 회사에만 유리한 값을 기본으로 둘 때 / 개인정보 공유를 기본으로 켤 때
- 대안: 미리 체크된 동의 `pre-checked-opt-in`, 라디오 그룹 `radio-group`

**프레이밍 효과 (Framing Effect)** `framing-effect` — 같은 정보도 표현 방식에 따라 판단이 달라진다.
- 쓸 때: 수치, 확률, 성분을 알릴 때 / 같은 정보를 어떻게 말할지 정할 때
- 피할 때: 불리한 사실을 좋은 틀로만 감출 때 / 비교 기준을 바꿔 가며 유리하게 보이게 할 때
- 대안: 손실 회피 `loss-aversion`, 앵커링 `anchoring`

**후광 효과 (Halo Effect)** `halo-effect` — 한 가지 두드러진 장점이 전체 품질까지 높게 평가하게 만드는 편향.
- 쓸 때: 상품·서비스 비교 화면에서 브랜드나 별점 하나의 인상에 휩쓸리지 않도록 핵심 조건을 함께 표기할 때 / 첫인상(시각적 완성도, 깔끔한 타이포)이 제품 전반의 신뢰도에 미치는 영향을 설계에 반영할 때
- 피할 때: 화려한 이미지나 단일 수상 배지로 수수료·배송 지연 같은 중요 제약을 감추려 할 때
- 대안: 심미적 사용성 효과 `aesthetic-usability-effect`, 사회적 증거 `social-proof`

**손실 회피 (Loss Aversion)** `loss-aversion` — 같은 크기의 이득보다 손실을 더 크게 받아들인다.
- 쓸 때: 혜택 문구의 말투를 정할 때 / 저장하지 않은 작업이 사라진다는 경고처럼 실제 손실을 알릴 때
- 피할 때: 사라지지 않는 혜택을 사라진다고 말할 때 / 거절하면 손해라는 압박으로 가입을 유도할 때
- 대안: 프레이밍 효과 `framing-effect`, 컨펌셰이밍 `confirmshaming`

**희소성 (Scarcity)** `scarcity` — 수량이나 시간 제약이 선택에 영향을 준다.
- 쓸 때: 좌석, 재고처럼 실제로 한정된 것을 알릴 때 / 마감이 있는 신청
- 피할 때: 제약이 없는데 한정이라고 할 때 / 숫자를 바꿔 가며 압박할 때
- 대안: 가짜 희소성 `fake-scarcity`, 가짜 긴급함 `fake-urgency`

**사회적 증거 (Social Proof)** `social-proof` — 다른 사람의 행동이나 평가를 판단 근거로 참고.
- 쓸 때: 상품, 요금제 선택을 도울 때 / 리뷰와 평점을 보여 줄 때
- 피할 때: 숫자를 부풀리거나 꾸밀 때 / 출처를 알 수 없는 후기를 보여 줄 때
- 대안: 평점 배지 `rating-badge`, 가짜 희소성 `fake-scarcity`

**현상 유지 편향 (Status Quo Bias)** `status-quo-bias` — 더 나은 대안이 있어도 익숙한 현재 상태를 그대로 유지하려는 경향.
- 쓸 때: 새 UI 전환, 요금제 개편, 설정 마이그레이션처럼 사용자가 더 나은 선택으로 옮겨야 할 때 / 바뀌는 점과 그대로 유지되는 점을 나란히 비교하고 언제든 되돌릴 수 있음을 안내할 때
- 피할 때: 사용자에게 불리한 유료 옵션이나 약관을 기존 유지처럼 보이게 숨길 때 / 안내 없이 강제로 기본 설정을 뒤집어 혼란을 줄 때
- 대안: 기본값 효과 `default-effect`, 손실 회피 `loss-aversion`

## Habit & motivation — 지속·재방문

**보유 효과 (Endowment Effect)** `endowment-effect` — 이미 내 것이라고 느끼면 더 높은 가치를 매긴다.
- 쓸 때: 무료 체험이나 온보딩에서 사용자가 자신의 데이터 1~2건을 직접 올려 보게 할 때 / 위시리스트, 즐겨찾기, 나만의 컬렉션처럼 개인 저장 공간을 제공할 때
- 피할 때: 해지 시 사용자 데이터를 인질처럼 묶어 두고 내보내기를 막을 때 / 자동 유료 전환을 숨겨 무료 체험을 함정으로 만들 때
- 대안: 손실 회피 `loss-aversion`, 몰래 자동 결제 `forced-continuity`

**목표 경사 효과 (Goal-Gradient Effect)** `goal-gradient-effect` — 목표에 가까워질수록 행동 속도가 빨라진다.
- 쓸 때: 운동·학습 목표, 무료 배송 진행 바, 스탬프 적립처럼 완료 목표가 분명할 때 / 전체 목표 대비 지금 어디까지 왔는지와 남은 양을 함께 보여 줄 때
- 피할 때: 달성 직전에 조건을 갑자기 올려 허탈감을 줄 때 / 실제 가치가 없는 허위 진행률로 과소비를 부추길 때
- 대안: 자이가르닉 효과 `zeigarnik-effect`, 무료배송 진행 바 `free-shipping-progress`

**이케아 효과 (IKEA Effect)** `ikea-effect` — 직접 손대어 만든 결과물에 더 큰 애착을 느낀다.
- 쓸 때: 대시보드 위젯 배치, 온보딩 관심사 선택, 테마·프로필 꾸미기 / 기본 템플릿에서 1~2단계만 손대도 내 결과물이 완성되도록 도울 때
- 피할 때: 처음부터 빈 화면에 복잡한 설정을 강요해 시작 전에 포기하게 만들 때 / 빠른 처리가 목적인 결제·신고 화면에 불필요한 꾸미기 단계를 넣을 때
- 대안: 프로필 설정 `profile-setup`, 기본값 효과 `default-effect`

**매몰 비용 효과 (Sunk Cost Effect)** `sunk-cost-effect` — 이미 들인 시간과 노력이 아까워 행동을 계속 이어 간다.
- 쓸 때: 학습·운동·코딩처럼 사용자가 스스로 꾸준히 이어 가고 싶은 습관 기록 / 누적 노력과 성장 이력을 달력·그래프로 시각화해 동기를 부여할 때
- 피할 때: 하루만 쉬어도 모든 기록을 0으로 초기화해 과도한 불안을 줄 때 / 연속 기록을 유지하려면 유료 결제를 강요하는 구조
- 대안: 연속 기록 `streak`, 달력 히트맵 `calendar-heatmap`

**가변 보상 (Variable Reward)** `variable-reward` — 예측할 수 없는 새 보상이 반복 탐색을 유도한다.
- 쓸 때: 콘텐츠 발견 피드, 오늘의 추천, 영감 탐색 화면 / 새로고침이나 다음 탐색에서 다양한 주제를 균형 있게 제안할 때
- 피할 때: 사용자가 멈추기 어렵게 끝없는 무한 스크롤로 체류 시간만 늘리려 할 때 / 업무 도구나 결제처럼 예측 가능성과 일관성이 최우선인 화면
- 대안: 모두 완료 `all-caught-up`, 당겨서 새로고침 `pull-to-refresh`

## Pricing psychology — 가격·요금제 표시

**앵커링 (Anchoring)** `anchoring` — 처음 본 숫자가 이후 판단 기준이 된다.
- 쓸 때: 할인 전 가격, 비교 가격을 보여 줄 때 / 요금제 순서를 정할 때
- 피할 때: 판매한 적 없는 부풀린 정가를 보여 줄 때 / 기준 가격의 출처를 숨길 때
- 대안: 취소선 가격 `strikethrough-price`, 미끼 효과 `decoy-effect`

**타협 효과 (Compromise Effect)** `compromise-effect` — 옵션 구성에 따라 중간 선택지가 합리적으로 느껴지는 경향.
- 쓸 때: 같은 요금제가 비교 대상의 구성에 따라 어떻게 보이는지 확인할 때
- 피할 때: 추천 표시 하나만 보고 요금제의 실제 선택 비율을 단정할 때
- 대안: 미끼 효과 `decoy-effect`, 요금제 비교 `pricing-plan-comparison`

**미끼 효과 (Decoy Effect)** `decoy-effect` — 한 선택지에 밀리는 대안이 추가되면 상대적 선호가 달라질 수 있는 경향.
- 쓸 때: 선택지를 더했을 때 기존 옵션의 상대적 매력이 어떻게 달라 보이는지 설명할 때
- 피할 때: 구매자가 이용할 수 없는 허위 옵션을 노출하거나 특정 요금제를 고르도록 오도할 때
- 대안: 타협 효과 `compromise-effect`

**왼쪽 숫자 효과 (Left-Digit Effect)** `left-digit-effect` — 맨 앞 숫자가 달라질 때 같은 금액 차이가 크게 느껴질 수 있는 효과.
- 쓸 때: 표시 숫자가 가격 지각에 주는 영향을 설명할 때
- 피할 때: 표시 방식 때문에 실제 가격이나 차액을 확인하기 어렵게 만들 때
- 대안: 취소선 가격 `strikethrough-price`

## Dark patterns — 쓰지 말 것(리뷰 체크리스트)

**컨펌셰이밍 (Confirmshaming)** `confirmshaming` — 거절 버튼에 죄책감을 씌우기.
- 쓸 때: 팝업과 배너의 거절 문구를 검토할 때 / 다크 패턴을 피하는 기준을 팀에 설명할 때
- 피할 때: 실제 거절 버튼에 감정적인 말을 쓰고 싶을 때(그대로 쓰지 않기) / 사용자의 선택을 존중하지 않는 지표 목표를 정당화할 때
- 대안: 미리 체크된 동의 `pre-checked-opt-in`, 반복 요청 `nagging`

**위장 광고 (Disguised Ads)** `disguised-ads` — 콘텐츠처럼 보이는 광고.
- 쓸 때: 광고 지면과 기능 버튼이 한 화면에 있을 때 / 광고 표시 기준을 정할 때
- 피할 때: 광고를 진짜 버튼과 같은 모양으로 만들 때 / 광고 표시를 아주 작게 숨길 때
- 대안: 버튼 `button`, 카드 그리드 `card-grid`

**가짜 희소성 (Fake Scarcity)** `fake-scarcity` — 실제와 다른 재고·조회 수로 구매 압박.
- 쓸 때: 재고, 조회 수 표시를 검토할 때 / 희소성 표시에 쓰는 데이터 출처를 확인할 때
- 피할 때: 무작위나 고정된 숫자를 재고처럼 보여 줄 때 / 모든 상품에 같은 경고를 붙일 때
- 대안: 희소성 `scarcity`, 가짜 긴급함 `fake-urgency`

**가짜 긴급함 (Fake Urgency)** `fake-urgency` — 끝난 뒤에도 초기화되는 가짜 마감.
- 쓸 때: 할인, 이벤트 배너의 시간 표시를 검토할 때 / 타이머가 실제 마감과 맞는지 확인할 때
- 피할 때: 마감이 없는데 타이머를 띄울 때 / 끝난 타이머를 다시 시작할 때
- 대안: 희소성 `scarcity`, 가짜 희소성 `fake-scarcity`

**몰래 자동 결제 (Forced Continuity)** `forced-continuity` — 전환 조건을 숨긴 채 체험을 유료 결제로 넘기기.
- 쓸 때: 무료 체험, 자동 갱신 구독을 설계할 때 / 결제 전 알림 시점을 정할 때
- 피할 때: 결제 조건을 작은 회색 글씨로만 둘 때 / 결제 전 알림 없이 바로 청구할 때
- 대안: 해지 미로 `roach-motel`, 숨은 비용 `hidden-costs`

**숨은 비용 (Hidden Costs)** `hidden-costs` — 마지막 단계에서 붙는 요금.
- 쓸 때: 상품 목록, 상세, 결제의 가격 표시를 맞출 때 / 수수료와 배송비를 언제 보여 줄지 정할 때
- 피할 때: 처음 가격을 낮아 보이게 하려고 필수 비용을 빼 둘 때 / 마지막 단계에서 비용을 더할 때
- 대안: 영수증 요약 `receipt-summary`, 장바구니 몰래 담기 `sneak-into-basket`

**반복 요청 (Nagging)** `nagging` — 닫아도 계속 뜨는 요청.
- 쓸 때: 권한, 평가, 업그레이드 요청의 빈도를 정할 때 / 거절을 얼마 동안 기억할지 정할 때
- 피할 때: 나중에만 있고 거절이 없을 때 / 닫을 때마다 다른 화면에서 다시 띄울 때
- 대안: 권한 요청 안내 `permission-priming`, 컨펌셰이밍 `confirmshaming`

**미리 체크된 동의 (Pre-checked Opt-in)** `pre-checked-opt-in` — 마케팅 동의를 기본으로 켜 두기.
- 쓸 때: 가입, 결제 폼의 동의 항목을 검토할 때 / 필수와 선택 동의를 구분하는 기준을 정할 때
- 피할 때: 선택 동의를 미리 켜 두고 싶을 때 / 필수와 선택을 같은 모양으로 섞을 때
- 대안: 약관 동의 `terms-agreement`, 기본값 효과 `default-effect`

**해지 미로 (Roach Motel)** `roach-motel` — 가입은 쉽고 해지는 어렵게.
- 쓸 때: 구독 해지, 회원 탈퇴 흐름을 검토할 때 / 가입과 해지의 단계 수를 비교할 때
- 피할 때: 해지를 전화나 상담으로만 받을 때 / 해지 버튼을 여러 단계 뒤에 숨길 때
- 대안: 몰래 자동 결제 `forced-continuity`, 확인 다이얼로그 `confirmation-dialog`

**장바구니 몰래 담기 (Sneak into Basket)** `sneak-into-basket` — 동의 없이 상품이나 옵션을 장바구니에 추가.
- 쓸 때: 장바구니, 결제 화면의 추가 상품을 검토할 때 / 부가 상품을 권할 때의 기준을 정할 때
- 피할 때: 추가 상품을 미리 담아 둘 때 / 자동 추가를 작은 글씨로만 알릴 때
- 대안: 숨은 비용 `hidden-costs`, 미리 체크된 동의 `pre-checked-opt-in`

## UX research — 검증 방법 고르기

**A/B 테스트 (A/B Test)** `ab-test` — 무작위로 나눠 정한 지표를 비교.
- 쓸 때: 두 시안 중 지표가 나은 쪽을 고를 때 / 방문자가 충분히 많을 때
- 피할 때: 방문자가 적어 표본을 채울 수 없을 때 / 왜 그런지 이유를 알고 싶을 때(사용자 인터뷰 사용)
- 대안: 퍼널 분석 `funnel-analysis`, 사용성 테스트 `usability-test`

**행동 히트맵 (Behavioral Heatmap)** `behavioral-heatmap` — 클릭과 스크롤 위치의 분포 비교.
- 쓸 때: 방문자가 많은 페이지의 배치를 점검할 때 / 눌리지 않는 버튼이나 잘못 눌리는 요소를 찾을 때
- 피할 때: 왜 그곳을 눌렀는지 알아야 할 때(사용성 테스트 사용) / 방문자가 적을 때
- 대안: 퍼널 분석 `funnel-analysis`, 사용성 테스트 `usability-test`

**카드 소팅 (Card Sorting)** `card-sorting` — 사용자가 항목을 묶는 방식을 관찰.
- 쓸 때: 메뉴나 카테고리를 새로 짤 때 / 항목이 많아 어디에 둘지 정하기 어려울 때
- 피할 때: 이미 만든 구조에서 찾을 수 있는지 볼 때(트리 테스트 사용) / 항목이 열 개도 안 될 때
- 대안: 트리 테스트 `tree-testing`, 사용자 인터뷰 `user-interview`

**다이어리 스터디 (Diary Study)** `diary-study` — 일정 기간 실제 경험을 참가자가 기록.
- 쓸 때: 쓰는 시점과 상황이 날마다 다를 때 / 습관이나 반복 행동을 알고 싶을 때
- 피할 때: 바로 답이 필요할 때 / 참가자에게 매일 기록할 여유가 없을 때
- 대안: 사용자 인터뷰 `user-interview`, 행동 히트맵 `behavioral-heatmap`

**퍼널 분석 (Funnel Analysis)** `funnel-analysis` — 단계별 진행률과 이탈 지점 확인.
- 쓸 때: 가입, 결제처럼 순서가 정해진 흐름 / 어디부터 고칠지 정할 때
- 피할 때: 단계가 정해지지 않은 탐색 흐름 / 왜 빠지는지 이유를 알아야 할 때(사용성 테스트 사용)
- 대안: A/B 테스트 `ab-test`, 행동 히트맵 `behavioral-heatmap`

**설문 (Survey)** `survey` — 같은 문항으로 여러 응답의 분포를 파악.
- 쓸 때: 인터뷰에서 들은 내용이 얼마나 흔한지 확인할 때 / 만족도를 같은 척도로 꾸준히 잴 때
- 피할 때: 이유를 깊이 알아야 할 때(사용자 인터뷰 사용) / 실제 행동을 알아야 할 때(행동 기록 분석)
- 대안: 사용자 인터뷰 `user-interview`, NPS 점수 `nps-scale`

**트리 테스트 (Tree Testing)** `tree-testing` — 글자로 된 구조에서 항목을 찾을 수 있는지 확인.
- 쓸 때: 카드 소팅으로 짠 구조를 검증할 때 / 메뉴 이름을 바꾸기 전후를 비교할 때
- 피할 때: 화면의 시각적 문제를 찾을 때(사용성 테스트 사용) / 분류 기준을 처음 정할 때(카드 소팅 사용)
- 대안: 카드 소팅 `card-sorting`, 사용성 테스트 `usability-test`

**사용성 테스트 (Usability Test)** `usability-test` — 과제를 하는 모습을 보고 막히는 곳을 찾기.
- 쓸 때: 시안이나 완성된 화면이 쓰기 쉬운지 확인할 때 / 출시 전에 주요 흐름을 점검할 때
- 피할 때: 무엇을 만들지 아직 모를 때(사용자 인터뷰 사용) / 두 시안 중 지표가 나은 쪽을 고를 때(A/B 테스트 사용)
- 대안: 트리 테스트 `tree-testing`, 행동 히트맵 `behavioral-heatmap`

**사용자 인터뷰 (User Interview)** `user-interview` — 행동의 이유를 물어 맥락을 파악.
- 쓸 때: 문제를 아직 잘 모를 때 / 숫자로 보이는 행동의 이유를 알고 싶을 때
- 피할 때: 얼마나 많은 사람이 그런지 알아야 할 때(설문 사용) / 화면에서 어디가 막히는지 볼 때(사용성 테스트 사용)
- 대안: 사용성 테스트 `usability-test`, 다이어리 스터디 `diary-study`
