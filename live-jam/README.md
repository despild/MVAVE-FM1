# JIANT로 FM-1 두 대 라이브 잼하기

왼쪽 FM-1에 드럼과 베이스를 맡기고 오른쪽 FM-1의 건반과 필터를 연주한다. **JIANT FM V10.8.74**를 설치한 두 대를 기준으로 한 **100 BPM, 4/4박자, 16마디** 실습이다. [웹 가이드 열기](https://despild.github.io/MVAVE-FM1/live-jam/)

[준비](#setup) · [연결](#connect) · [소리 확인](#soundcheck) · [패턴 입력](#patterns) · [16마디 연주](#performance) · [문제 해결](#trouble) · [참고 자료](#sources)

<!-- chapters -->

<a id="setup"></a>

## 영상에서 손이 하는 일부터 보기

Oleg Makbeat의 영상에는 밝은색 FM-1과 검은색 FM-1이 나란히 놓여 있다. **0:20**에 왼손은 밝은 기기의 건반을 누르고 오른손은 검은 기기의 상단 노브를 돌린다. **2:25**에는 오른쪽 기기의 건반을 누른다. 먼저 한 손이 소리를 유지하는 동안 다른 손이 무엇을 바꾸는지 보자. [0:20 건반과 노브](https://www.youtube.com/watch?v=lniY6FfsZDY&t=20s) · [2:25 오른쪽 건반](https://www.youtube.com/watch?v=lniY6FfsZDY&t=145s)

영상에는 펌웨어 이름이나 케이블의 도착지가 나오지 않는다. 아래의 음색, 배선, 템포와 마디표는 같은 손동작을 연습하도록 **JIANT용으로 만든 예제**다.

| 놓을 자리 | 이번 실습에서 맡을 소리 | 연주 중 손이 할 일 |
|---|---|---|
| 왼쪽 **A** | T1 드럼과 T4 베이스를 한 마디로 반복 | 베이스를 빼고 넣어 곡의 구간을 나눈다. |
| 오른쪽 **B** | T2의 짧은 ANALOG / PLUCK 음색 | 건반으로 도·미·솔을 연주하고 필터로 음색을 바꾼다. |

처음에는 충전된 두 대와 각 기기의 내장 스피커만 있으면 된다. A의 시퀀서만 돌리고 B는 건반으로 연주하므로 두 기기를 동기화할 필요가 없다. 기존 프로젝트를 보관하고 양쪽에 빈 작업을 준비한다. 아래 트랙과 음색은 JIANT의 새 프로젝트 기본값이다. [기존 작업을 저장하고 빈 루프 준비하기](https://despild.github.io/MVAVE-FM1/#start)

<a id="connect"></a>

## 소리를 모으고 두 루프의 박자 맞추기

내장 스피커로 첫 합주를 할 때는 케이블 없이 바로 [A와 B의 소리 확인](#soundcheck)으로 넘어간다.

**헤드폰 한 개로 두 대 듣기.** A와 B의 헤드폰 표시가 있는 **3.5mm 스테레오 출력**에서 각각 케이블을 빼서 믹서의 서로 다른 스테레오 라인 입력에 꽂는다. 헤드폰은 믹서의 PHONES에 연결한다. 각 FM-1은 헤드폰 단자에 플러그를 꽂으면 내장 스피커가 꺼진다. [FM-1 단자 사양](https://www.cuvave.com/product?id=fm-1)

| 가지고 있는 입력 | 연결 방법 |
|---|---|
| 스테레오 라인 입력 2개 | A 출력 → 믹서의 첫 번째 스테레오 입력. B 출력 → 두 번째 스테레오 입력. 각 입력 단자에 맞는 스테레오 케이블을 쓴다. |
| 모노 라인 입력 4개 | 기기마다 3.5mm 스테레오 TRS → 모노 TS 두 갈래 케이블을 쓴다. A의 L/R을 1·2번, B의 L/R을 3·4번에 넣고 각 쌍을 좌우로 팬한다. |

**두 시퀀서를 함께 돌릴 때.** B에도 반복할 음표를 입력할 때 쓰는 구성이다. USB는 박자와 재생·정지 신호를 보내고, 소리는 위에서 연결한 믹서로 계속 듣는다. FM-1의 3.5mm **MIDI IN은 입력 전용**이어서 두 MIDI IN 사이에 케이블을 꽂아도 클록을 보낼 기기가 없다. [JIANT의 MIDI 연결표](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MIDI.md)

1. 두 FM-1을 각각 **USB 데이터 케이블**로 컴퓨터에 연결한다. JIANT의 기본 USB 모드인 `MENU → SYSTEM → USB = AUDIO`에서 MIDI도 함께 작동한다. 두 포트의 이름이 같으면 A만 먼저 꽂아 출력 목록에서 확인한 뒤 B를 추가한다.
2. 재생을 멈추고 양쪽에서 `GLO` → `SELECT`로 **GLOBAL** → `K3 CLOCK = USB +BT`를 고른다. 여기서 K1–K4는 본체 오른쪽 위 네 노브다.
3. 컴퓨터의 음악 프로그램(DAW)을 유일한 클록 송신기로 두고 템포를 **100 BPM**으로 맞춘다. Ableton Live라면 **Settings → Link, Tempo & MIDI → MIDI Ports**에서 A와 B **출력**의 `Sync`를 켜고 양쪽 **입력**의 `Sync`는 끈다. 클록만 보낼 때는 두 출력의 `Track`도 끈다. 출력의 클록 종류를 고를 수 있으면 **Pattern**을 선택한다.
4. 두 기기에 한 마디씩 입력한 뒤 DAW의 처음 위치에서 재생한다. 두 기기의 1번 스텝이 함께 출발하는지, DAW에서 잠깐 템포를 내리면 둘 다 느려지는지, 정지하면 둘 다 멈추는지 확인한다. 다시 100 BPM으로 돌린다. [Ableton의 MIDI 동기화 설정](https://help.ableton.com/hc/en-us/articles/209071149-Synchronizing-Live-via-MIDI) · [JIANT가 받는 클록과 Start·Continue·Stop](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MIDI.md#5-clock-and-sync)

**컴퓨터 없이 두 루프를 동기화하려면** MIDI Clock과 Start/Stop을 보내는 외부 시퀀서의 MIDI OUT을 두 기기의 MIDI IN에 각각 공급한다. 출력이 하나면 MIDI THRU 분배기를 사용한다. 각 FM-1에서 `GLO → GLOBAL → K3 CLOCK = TRS`를 고르고 외부 시퀀서에서 재생한다. DIN–TRS 변환이 필요하면 송신기와 FM-1에 호환되는 어댑터를 확인한다. JIANT 개발자는 FM-1의 TRS A/B 배선을 미확인으로 표기한다. [JIANT의 TRS 단자 안내](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MIDI.md#2-the-trs-jack-type-a-or-type-b)

**컴퓨터에 연결한 채 A의 PLAY로 두 대를 시작하려면** A를 `CLOCK = INT`로 두고 `HOME`을 길게 눌러 `MENU → CONTROL → MIDI OUT = CLOCK`을 고른다. B는 `CLOCK = USB +BT`로 둔다. 컴퓨터의 MIDI 라우팅 프로그램에서 **A → B 한 방향으로 Clock·Start·Stop만** 전달하고 DAW 자체 클록 송신은 끈다. JIANT의 `MIDI OUT = CLOCK`에는 직접 친 건반 음도 포함되므로 노트는 걸러야 B의 음색이 A를 따라 울리지 않는다. [JIANT의 클록 송신 설정](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MIDI.md#jiant-leads)

<a id="soundcheck"></a>

## A와 B를 한 대씩 들어 보기

1. **기본 실습으로 시작한다.** A에서 `GLO → GLOBAL → K3 CLOCK = INT`를 선택한다. `GLO`를 누른 채 `SELECT`를 돌려 **100 BPM**으로 맞춘다. B는 `HOME`에서 재생과 녹음을 모두 꺼 둔다. 두 루프 동기화 실습을 할 때만 위의 외부 클록 설정을 적용한다.
2. **A만 듣는다.** 양쪽 `MASTER`와 믹서 음량을 낮춘 뒤 A에서 `HOME → ALGORITHM`으로 **T1 DRUM-X**를 선택한다. 건반을 두드리며 A와 믹서 음량을 조금씩 올린다. 믹서를 쓰면 A 채널의 미터가 움직이는지 본다.
3. **B를 더한다.** B에서 `HOME → ALGORITHM`으로 **T2 ANALOG / PLUCK**를 선택하고 흰 건반을 누른다. B의 음이 또렷하면서 A의 킥도 들리도록 두 채널의 음량을 맞춘다. 마지막으로 동시에 울렸을 때 믹서의 피크 표시가 켜지면 입력 게인을 내린다.

<a id="patterns"></a>

## A에 한 마디를 만들고 B에서 대답하기

**A의 드럼.** `HOME → ALGORITHM`으로 **T1 DRUM-X**를 고른 뒤 `SEQ`를 누르고 `SELECT`로 **STEP**을 연다. `REC`는 끈다. 건반 번호는 색깔별로 왼쪽부터 센다. 검은 건반으로 소리를 고르고 흰 건반으로 그 소리가 날 스텝을 찍는다. 한 마디가 맞지 않으면 `SEQ → LENGTH`에서 `K1 LEN = 16`, `K2 DIV = 1/16`을 확인한다.

| 소리 | 고를 검은 건반 | 찍을 흰 건반 |
|---|---|---|
| 킥 BD | 1번 | 1, 9 |
| 스네어 SD | 2번 | 5, 13 |
| 닫힌 하이햇 CH | 4번 | 1, 3, 5, 7, 9, 11, 13, 15 |

**A의 베이스.** A에서 `PLAY`로 드럼을 틀고 `HOME → ALGORITHM`으로 **T4 FM6 / FM BASS**를 고른다. `REC`를 짧게 누른다. 다음 마디 첫 킥에 **도**(흰 5번), 세 번째 박의 킥에 **솔**(흰 9번)을 한 박씩 친다. 한 바퀴 뒤 `REC`를 짧게 눌러 끈다. 손을 떼고도 킥 두 번에 저음이 돌아오면 A의 준비가 끝났다. 재생을 멈춘다.

**B의 멜로디.** B에서 **T2 ANALOG / PLUCK**를 고르고 `HOME → SELECT`로 **BEING** 화면을 연다. 선택한 음색과 네 노브의 기능이 보인다. 흰 건반 **5·7·9번**이 **도·미·솔**이다. 첫 마디에 도–미, 다음 마디에 솔 하나로 대답해 보자. 솔을 반복해서 누르며 **CUT**에 대응하는 `K1`을 천천히 열었다 닫으면 같은 음이 밝아졌다 어두워진다. `REC`를 끈 상태라서 다음 마디에 다른 대답을 해도 된다. [JIANT의 트랙과 노브 조작](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MANUAL.md)

**오른손을 노브에 계속 두고 싶을 때.** 공통 클록을 연결하고 재생을 멈춘다. B의 T2에서 `SEQ → STEP → REC`로 들어간다. **KEYS WRITE STEPS**가 뜨면 건반을 놓은 상태에서 `SELECT`로 **3번 스텝**을 골라 도를, **11번**을 골라 솔을 눌렀다 놓는다. `REC`를 끄고 `HOME`으로 돌아간다. 클록을 보내는 장치에서 처음부터 재생하면 B가 박자 사이에 두 음을 반복한다. 이제 오른손은 B의 `K1 CUT`에 두고 왼손으로 A의 베이스를 빼거나 되살릴 수 있다.

<a id="performance"></a>

## 16마디 라이브 잼

시작 전에 A에서 **`GLO`를 누른 채 왼쪽 네 번째 검은 건반**을 눌러 T4 베이스를 음소거한다. 화면에서 **T4 MUTED**를 확인한다. 기본 실습에서는 A만 `PLAY`하고 첫 킥부터 마디를 센다. B는 손으로 연주한다. **두 루프를 쓸 때**는 클록을 보내는 장치에서 재생·정지한다. B의 `GLO + 검은 2번`으로 T2를 미리 음소거했다가 3마디에 켜면 아래 표처럼 늦게 들어올 수 있다.

| <span class="jam-bars">마디</span> | A · 왼손 | B · 오른손 |
|---|---|---|
| 1–4 · 도입 | 드럼을 시작하고 킥에 맞춰 넷까지 센다. | 첫 두 마디는 쉰다. 3마디에 도–미, 4마디에 솔로 대답한다. |
| 5–8 · 베이스 진입 | 5마디 첫 박에 `GLO + 검은 4번`으로 T4를 켠다. | 같은 도–미–솔을 반복한다. 베이스가 잘 들리도록 음 사이를 비운다. |
| 9–12 · 브레이크 | 9마디 첫 박에 같은 조작으로 T4를 뺀다. 드럼은 계속 간다. | 솔을 길게 누른다. 왼손을 잠깐 B 건반에 옮겨 음을 유지하고 오른손으로 `K1 CUT`을 천천히 돌린다. |
| 13–16 · 마무리 | 13마디에 T4를 켠다. 16마디 네 박이 끝나는 다음 첫 박에 정지한다. | 13마디에 멜로디를 다시 치고 16마디에는 도 한 음을 남긴 뒤 손을 뗀다. |

한 번 완주하면 약 **38.4초**다. 녹음하려면 믹서의 스테레오 출력을 레코더나 오디오 인터페이스의 라인 입력에 연결한다. USB 오디오 믹서라면 컴퓨터에서 그 믹서의 스테레오 출력을 녹음 입력으로 고른다. 연주 전에 5초만 녹음해 A의 킥과 B의 건반이 모두 담겼는지 듣는다. 패턴을 다음에 이어 쓰려면 A와 B에서 각각 빈 프로젝트 슬롯에 저장한다. [JIANT 프로젝트 저장 순서](https://despild.github.io/MVAVE-FM1/#save)

<a id="trouble"></a>

## 소리와 박자가 어긋날 때

| 들리거나 보이는 증상 | 먼저 해 볼 일 |
|---|---|
| 한 대만 들린다 | 조용한 쪽 FM-1의 헤드폰 출력에 이어폰을 꽂아 직접 듣는다. 여기서는 들리면 믹서의 해당 라인 입력, 음소거, 게인을 차례로 확인한다. |
| 두 루프가 처음엔 맞다가 밀린다 | 두 대가 각자 `INT`로 돌고 있는지 본다. 두 패턴에는 공통 클록을 보내고 처음부터 다시 시작한다. 단독 연습에서는 B의 시퀀서를 멈추고 손으로 친다. |
| USB 연결 후 한쪽만 멈춰 있다 | DAW의 해당 **출력 Sync**, 해당 기기의 **CLOCK = USB +BT**, 데이터 케이블을 확인한다. DAW에서 정지 후 첫 마디부터 다시 재생한다. |
| 빠르기는 같은데 첫 박이 다르다 | DAW를 곡 처음으로 돌려 **Start**를 보낸다. JIANT의 **Continue**는 각 기기가 멈췄던 스텝부터 이어 간다. |
| B에서 친 음이 다음 바퀴에도 붙거나 두 겹으로 들린다 | 반복해서 새 음이 쌓이면 B의 `REC`를 끈다. 누르는 즉시 두 겹이면 DAW에서 두 FM-1으로 되돌아가는 노트 경로와 오디오 이중 모니터링을 확인한다. |
| B의 건반이 음 대신 스텝을 바꾼다 | B에서 `HOME`을 누르고 `ALGORITHM`으로 T2를 고른다. A 드럼 입력에 쓴 `SEQ / STEP`과 B의 연주 화면을 구분한다. |

<a id="sources"></a>

## 다시 볼 영상과 매뉴얼

- **원본 연주** · Oleg Makbeat, 7분 47초. [M - VAVE FM1(first track)](https://www.youtube.com/watch?v=lniY6FfsZDY)
- **본체 조작** · 이 실습에서 사용하는 버전의 트랙, 음소거, 녹음과 MIDI 설정. [JIANT FM V10.8.74 매뉴얼](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MANUAL.md)
- **연결** · 클록 입력 종류, 재생·정지 메시지와 DAW의 출력 설정. [JIANT MIDI 가이드](https://github.com/juanjiant-bit/JIANT/blob/e13c7338408c8938796edad8585e29d98d949117/docs/MIDI.md) · [Ableton Live의 MIDI 포트 설정](https://help.ableton.com/hc/en-us/articles/209774205-Live-s-MIDI-Settings)
- **한 대로 먼저 연습하기** · 버튼 위치 사진, 드럼 격자, 베이스 녹음과 섹션 저장. [JIANT로 한 곡 만들기](https://despild.github.io/MVAVE-FM1/)

<!-- end chapters -->
