<div align="center">

# XXD Panel 439｜문답 지평선

**사진 속 사람과 사물을 말하는 간결한 선으로 모아, 물결 지평선 위에서 묻고 답하게 합니다.**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 439 · 01 · 밀짚모자 손들기"><br><sub>01 · 밀짚모자 손들기</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 439 · 02 · 벤치에서 독서"><br><sub>02 · 벤치에서 독서</sub></td>
  </tr>
</table>

<p align="center"><sub>위는 원본 사진, 아래는 이 스타일로 다시 그린 모습입니다.</sub></p>

## 무엇인가요

Claude Code, Codex 같은 AI 에이전트용 Skill입니다. 사진 한 장을 주면 Panel 439의 원본 프롬프트대로 완성된 PNG를 그립니다.

- **어떤 그림이 되나요:** 위쪽은 원래 사진 그대로라 빛과 색과 현장은 남고, 여기에 글자를 더하지 않습니다. 아래쪽은 순백 바탕의 단선 낙서 그림책으로, 사람과 사물은 말하는 간결한 기호가 되어 손으로 그린 물결 지평선 위에 놓이고, 선은 굵기가 고른 소박한 단선이며, 일부는 검게 평칠하고, 말풍선에는 흰색으로 뺀 글자가 있으며, 색은 흑백뿐이고 흰색이 주도이며 검정은 포인트이고, 느낌은 느긋하고 들뜹니다. 지평선은 아래쪽의 낮은 자리에서 가느다란 가로띠가 되고, 좌우가 서로를 보며 대칭이지 않고, 위 여백이 분명히 더 크며, 빈칸이 그림과 글자보다 많고, 가장자리 여백은 고르며, 그림과 글자는 끝에 닿지 않고, 빈칸에는 장식이 없습니다. 각자의 곁에 작은 말풍선이 있어 질문과 대답이 짧은 이야기가 되고, 지평선 바로 아래 가운데에는 따옴표 작은 글이 사진 속 구체적인 물건이나 동작을 적으며, 감상은 쓰지 않고, 글자와 선은 같은 펜이며, 언어는 가리지 않고, 중국어는 간체로 씁니다.
- **키워드:** 굵기 고른 소박한 단선 · 순백 바탕의 흑백 · 물결 지평선 위의 간결한 선 · 묻고 답하는 작은 말풍선 · 지평선 아래 따옴표 작은 글 · 검은 평칠과 흰 글자
- **만들 수 있는 것:** 위아래 비교(위 사진, 아래 디자인), 좌우 비교, 디자인만, 또는 휴대폰·태블릿·PC·워치 배경화면 세트. 여러 개를 함께 고를 수 있고 비율과 픽셀도 자유입니다.
- **이런 것은 아닙니다:** 필터도 템플릿도 아닙니다. 매번 사진에서 새로 그리며, 사진 한 장이 하나의 독립된 작업입니다.

## 세 단계로 시작하기

**1. 설치.** Claude Code, Codex 등 Skills를 지원하는 에이전트에서 쓸 수 있습니다:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-439 --skill xxd-panel-439
```

설치 후 에이전트 세션을 다시 시작하세요. 이 저장소를 `git clone`한 뒤 `~/.claude/skills/xxd-panel-439` 또는 `~/.codex/skills/xxd-panel-439`에 링크해도 됩니다.

**2. 에이전트가 이미지를 생성할 수 있는지 확인.** 이 Skill에는 자체 이미지 모델이 없고, 에이전트의 이미지 생성(GPT Image 2 권장)을 사용합니다.

- Codex는 내장 이미지 생성이 켜져 있으면 바로 쓸 수 있습니다.
- Claude Code처럼 내장 이미지 생성이 없는 에이전트는 OpenAI 호환 이미지 API가 필요합니다. 5분 정도면 됩니다: [이미지 생성 설정](#이미지-생성-설정).

잘 모르겠다면 그냥 써 보세요. 생성할 수 없으면 작업을 시작하기 전에 Skill이 멈추고 알려 줍니다.

**3. 사진을 보내고 한 문장으로 말하기:**

> xxd-panel-439으로 이 사진을 3:4 위아래 비교 포스터로 만들고 한국어 제목을 붙여 줘.

요청이 충분하면 바로 생성하고, 빠진 것(레이아웃, 비율, 글자)은 보통 한두 가지만 묻습니다. 결과 PNG는 `~/Desktop/xxd/xxd-panel-439/` 아래 새 폴더에 저장됩니다.

## 잘 맞는 사진

**잘 맞아요**

- 마주 보고 말할 수 있는 조합: 커튼과 안락의자, 고양이와 개, 나란한 커피, 아이스크림
- 사물, 작은 건물, 꽃, 탈것도 말할 수 있음: 늘어선 작은 집, 열기구, 튤립과 컵
- 동작이 분명해 짧은 인용으로 뽑히는 장면: 손을 들고 비눗방울, 의자에 드는 햇살

**잘 맞지 않아요**

- 아래쪽에 사진 색, 회색조, 무늬를 채우고 싶은 경우(여기는 흑백만 쓰고 빈칸은 꾸미지 않습니다)
- 북적이는 인파, 간판과 작은 글자가 가득한 거리(마주 보는 간결한 선으로 모이지 않습니다)
- 감상, 철학, 장면과 무관한 긴 문장을 원하는 경우(인용은 구체적인 물건이나 동작만 적습니다)
- 물건이 안 보이는 안개, 밤, 먼 풍경(묻고 답할 상대가 없습니다)

## 샘플

아래 이미지는 모두 이 Skill이 사진 한 장으로 만든 완성작입니다. 위아래 비교와 좌우 비교는 서로 다른 사진을 썼습니다.

### 위아래 비교: 위 사진, 아래 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 439 · 01 · 밀짚모자 손들기"><br><sub>01 · 밀짚모자 손들기</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 439 · 02 · 벤치에서 독서"><br><sub>02 · 벤치에서 독서</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 439 · 03 · 강아지를 맡는 고양이"><br><sub>03 · 강아지를 맡는 고양이</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 439 · 04 · 연못가 흰 거위"><br><sub>04 · 연못가 흰 거위</sub></td>
  </tr>
</table>

<details>
<summary>16장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 439 · 05 · 풀밭의 산토끼"><br><sub>05 · 풀밭의 산토끼</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 439 · 06 · 데이지 초원"><br><sub>06 · 데이지 초원</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 439 · 07 · 해바라기밭"><br><sub>07 · 해바라기밭</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 439 · 08 · 창가 초록식물"><br><sub>08 · 창가 초록식물</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 439 · 09 · 나란한 커피"><br><sub>09 · 나란한 커피</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 439 · 10 · 소풍 과일"><br><sub>10 · 소풍 과일</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 439 · 11 · 햇살 속 의자"><br><sub>11 · 햇살 속 의자</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 439 · 12 · 바닥 길이 커튼"><br><sub>12 · 바닥 길이 커튼</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 439 · 13 · 나무탁자 스탠드"><br><sub>13 · 나무탁자 스탠드</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 439 · 14 · 파스텔 오두막"><br><sub>14 · 파스텔 오두막</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 439 · 15 · 호숫가 통나무집"><br><sub>15 · 호숫가 통나무집</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 439 · 16 · 하늘의 풍선"><br><sub>16 · 하늘의 풍선</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 439 · 17 · 바닷가 자전거"><br><sub>17 · 바닷가 자전거</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 439 · 18 · 호수 위 카약"><br><sub>18 · 호수 위 카약</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 439 · 19 · 비탈의 무지개"><br><sub>19 · 비탈의 무지개</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 439 · 20 · 아침안개 낀 호수"><br><sub>20 · 아침안개 낀 호수</sub></td>
  </tr>
</table>

</details>

### 좌우 비교: 왼쪽 사진, 오른쪽 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 439 · 21 · 우산 쓴 행인"><br><sub>21 · 우산 쓴 행인</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 439 · 22 · 손에 든 꽃다발"><br><sub>22 · 손에 든 꽃다발</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 439 · 23 · 창턱 치즈고양이"><br><sub>23 · 창턱 치즈고양이</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 439 · 24 · 앉은 골든리트리버"><br><sub>24 · 앉은 골든리트리버</sub></td>
  </tr>
</table>

<details>
<summary>15장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 439 · 25 · 가지 위 작은새"><br><sub>25 · 가지 위 작은새</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 439 · 26 · 화병 속 튤립"><br><sub>26 · 화병 속 튤립</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 439 · 27 · 외줄기 해바라기"><br><sub>27 · 외줄기 해바라기</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 439 · 28 · 병 속 유칼립투스"><br><sub>28 · 병 속 유칼립투스</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 439 · 29 · 양손의 아이스크림"><br><sub>29 · 양손의 아이스크림</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 439 · 30 · 딸기 케이크"><br><sub>30 · 딸기 케이크</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 439 · 31 · 컵케이크"><br><sub>31 · 컵케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 439 · 32 · 소박한 흰 컵"><br><sub>32 · 소박한 흰 컵</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 439 · 33 · 등나무 손바구니"><br><sub>33 · 등나무 손바구니</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 439 · 34 · 황동 방울"><br><sub>34 · 황동 방울</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 439 · 35 · 정원 나무헛간"><br><sub>35 · 정원 나무헛간</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 439 · 36 · 나무문 현관"><br><sub>36 · 나무문 현관</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 439 · 37 · 목선 이물"><br><sub>37 · 목선 이물</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 439 · 38 · 창유리 빗자국"><br><sub>38 · 창유리 빗자국</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 439 · 39 · 눈 속 소나무"><br><sub>39 · 눈 속 소나무</sub></td>
  </tr>
</table>

</details>

## 이렇게 말하면 됩니다

파라미터를 외울 필요 없이 그대로 말하세요:

| 원하는 것 | 이렇게 말하기 |
|---|---|
| 위아래 비교 | 3:4 위아래 비교로 만들어 줘 |
| 좌우 비교 | 16:9 좌우 비교, 왼쪽에 사진 |
| 디자인만 | 사진 없이 디자인만, 9:16 세로 |
| 배경화면 세트 | 휴대폰, 태블릿, PC, 워치 배경화면을 통일된 세트로 |
| 여러 비율 | 같은 사진으로 1:1, 3:4, 16:9 한 장씩 |
| 내 글자 그대로 | 제목은 「바람이 지나가는 곳」, 한 글자도 바꾸지 마 |
| 글자 없음 | 글자는 하나도 넣지 마 |
| 글자 언어 | 글자는 일본어로 |
| 폴더 전체 | 이 폴더의 사진을 전부 위아래 비교로 |
| 지난번과 같이 | 지난번 설정 그대로 |

명령줄이 편하다면 파라미터가 위와 일대일로 대응합니다:

```text
/xxd-panel-439 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ko-KR
/xxd-panel-439 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-439 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

전체 파라미터는 [파라미터 목록](#파라미터-목록)에 있습니다.

## 자주 묻는 질문

**원본 사진이 꼭 들어가나요?** 아니요. "디자인만"이나 배경화면을 고르면 화면 전체가 디자인입니다.

**글자는 누가 쓰나요?** 기본적으로 이미지 모델이 사진을 보고 쓰고, 여러분은 언어만 고릅니다. 직접 쓴 글자를 주면 한 글자도 바꾸지 않고, 글자 없이도 만들 수 있습니다. 사실처럼 보이는 정보(지명, 날짜, 숫자)는 여러분이 준 것이나 사진에 보이는 것만 쓰고 지어내지 않습니다.

**마음에 들지 않으면요?** "한 장 더"라고 하세요. 이전 결과를 고치는 대신 원본 사진에서 다시 그리므로 매번 결과가 다릅니다.

**여러 장을 한꺼번에 하면 섞이지 않나요?** 섞이지 않습니다. 사진마다 따로 생성하고 다른 사진의 색, 글자, 구도를 빌리지 않습니다. 설정은 한 번만 묻습니다.

**제 사진은 어디로 가나요?** 에이전트가 쓰는 이미지 모델로만 갑니다. Skill은 다른 곳에 올리지 않고 접속 주소나 키도 표시하지 않습니다.

**다른 Panel과는 어떤 관계인가요?** XXD Panel은 번호마다 스타일이 하나씩인 독립된 모음입니다. 마음에 드는 것만 설치해도 됩니다. 사진에 맞는 스타일을 AI가 추천하게 하거나 여러 개를 비교하려면 카탈로그 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)을 쓰세요.

## 원본 프롬프트

이 스타일은 샤오샤오둥이 쓴 [원본 프롬프트](references/original-prompt/zh-CN.md)(중국어)만으로 정해집니다. Skill은 여러분이 고른 레이아웃, 크기, 글자 설정을 뒤에 덧붙일 뿐, 요약하거나 번역하거나 고쳐 쓰지 않습니다.

참고 번역(읽기용이며 이미지 생성에는 쓰지 않음): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 이미지 생성 설정

`gpt-image-2`(또는 호환 모델)를 제공하는 OpenAI 호환 API와 그 API 키가 필요합니다. 아래 방법은 별도 설정을 만들어 Codex 자체 설정에는 영향을 주지 않습니다:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 또는 호환 엔드포인트
env_key = "XXD_IMAGE_API_KEY"
EOF

# ~/.zshrc 또는 ~/.bashrc에 넣어 에이전트도 읽을 수 있게
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=내-키' >> ~/.zshrc
```

터미널과 에이전트를 다시 연 뒤, 이 Skill 폴더에서 한 번 확인하세요:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true`가 나오면 성공입니다. 사용 가능 여부만 보여 주고 주소나 키는 출력하지 않습니다. Codex가 이미 호환 API로 이미지를 만들고 있다면 이 단계는 필요 없습니다.

## 파라미터 목록

| 파라미터 | 값 |
|---|---|
| `--mode` | `top-bottom` 위아래 비교 · `left-right` 좌우 비교 · `design-only` 디자인만 · `wallpaper-pack` 4종 배경화면; 여러 개 선택 가능 |
| `--size` | `auto` 추천 · `source` 사진 비율 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 정확한 픽셀(예 `2160x3840`); 여러 개 선택 가능 |
| `--text` | `prompt` 사진을 보고 작성 · `exact` 내 글자 그대로(`--copy "…"`와 함께) · `none` 글자 없음 |
| `--locale` | 글자 언어. 예: `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 통일된 세트 · `independent` 네 장 각각 독립 |
| `--wallpaper-size` | 기기별 픽셀. 예: `phone=1440x3200,desktop=3840x2160` |
| `--out` | 출력 루트 변경(기본 `~/Desktop/xxd/xxd-panel-439/`) |
| `--prefs` | `last` 지난번 그대로 · `edit` 지난번에서 수정 · `new` 새로 고르기 · `off` 이번엔 기억 안 함 · `clear` 기록 삭제 |

- 값이 모두 있으면 묻지 않고, 빠진 것만 묻습니다. `photo.jpg` 대신 폴더를 주면 일괄 처리합니다.
- 조합은 한 장씩 생성합니다. 모드 2개 × 크기 3개 = 6장이며, 잘라 낸 것이 아니라 캔버스마다 구도를 새로 잡습니다.
- 비교 이미지는 정확히 50:50입니다. 보통 모델은 디자인 쪽만 그리고 스크립트가 원본 사진을 그대로 옆에 붙이므로, 경계는 가운데이고 사진은 바뀌지 않습니다.
- 파일 이름은 `source-001-street-top-bottom-3x4-1152x1536.png` 형식이며 모두 작업 폴더 하나에 평평하게 저장됩니다.
- 레이아웃, 크기, 글자 방식과 언어만 기억하고 사진, 문구, 키는 저장하지 않습니다.

<!-- xxd-readme-ads:start -->
## XXD 소개

XXD는 Xiaoxiaodong 브랜드 이름의 약자입니다. 이 프로젝트는 [@xiaoxiaodong01](https://x.com/xiaoxiaodong01)이 만들고 관리합니다.

## Xiaoxiaodong 멀티플랫폼 멤버십 · CNY 699/년

> **광고 안내:** 아래 QR 코드와 멤버십·유료 서비스 링크는 XXD의 홍보 정보입니다. 스캔이나 구매는 선택 사항이며 이 프로젝트 이용에는 영향을 주지 않습니다.

연간 멤버십 하나로 **Knowledge Planet + XXD 회원 프롬프트 라이브러리 + 모든 General Skills 멤버십**을 함께 이용할 수 있습니다. 각각 따로 구매할 필요가 없습니다.

<!-- xxd-panel-command-system:start -->

### Skills가 함께 작동하는 방식

| 등급 | 포함 내용 | 역할 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 사용 가능한 번호형 Skills를 찾고, 이미지·주제·용도에 맞춰 추천하며, 여러 스타일과 일괄 작업을 정리합니다. |
| **Soldier** | `xxd-panel-NNN` | 각 번호가 고유한 원본 프롬프트와 미학에 따라 General이 배정한 구체적인 작업을 완성합니다. |

<!-- xxd-panel-command-system:end -->

### 회원 혜택

1. **WeChat 일대일 AI 학습·프로젝트 상담**
   아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 AI 학습, 도구, 실제 프로젝트를 일대일로 상담하고 실용적인 답변과 안내를 받을 수 있습니다. 대표적인 질문은 회원 자료로 정리됩니다.
2. **계속 업데이트되는 회원 프롬프트 라이브러리**
   [XXD 회원 프롬프트 라이브러리](https://vip.xiaoxiaodong.ai/)에는 현재 약 14만 개의 프롬프트가 있으며, 계속 정리하고 확장합니다.
3. **모든 General Skills와 사용 지원**
   하나의 멤버십으로 모든 General Skills를 이용하고, 사용 중 도움이 필요할 때 안내와 Q&A를 받을 수 있습니다.
4. **필요성이 높은 요청을 우선 검토**
   회원이 제안한 수요가 높고 꼭 필요한 프롬프트와 Skills는 우선 검토하고 개발합니다.

### 가입 방법

- [회원 웹사이트에서 직접 가입](https://vip.xiaoxiaodong.ai/)할 수 있습니다.
- 또는 아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 일대일 가입 지원을 받을 수 있습니다.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodong 연락처" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 라이선스

**비상업적 이용은 무료이며, 상업적 이용은 별도 허가가 필요합니다.** 이 프로젝트(Skill, 원본 프롬프트, 스크립트, 문서)는 [PolyForm Noncommercial 1.0.0](LICENSE)을 따릅니다. 소스는 공개되어 있지만 OSI가 정의한 오픈 소스는 아닙니다.

- **무료:** 개인 학습과 취미 창작, 내 사진으로 만든 이미지를 보관하거나 개인 계정에 공유하는 것(광고, 협찬, 상품 홍보 제외), LICENSE를 함께 제공하는 비상업적 수정과 재배포.
- **개인의 상업적 이용은 허가 필요:** 의뢰받은 유료 작업, 광고·상품 홍보 콘텐츠, 소량 굿즈 판매, 유료 강의나 커뮤니티. 대체로 협의할 수 있으며 작성자의 서면 확인을 기준으로 합니다.
- **기관 이용은 계약 필수:** 회사, 스튜디오, MCN, 브랜드 등의 모든 상업적 이용(내부 이용 포함)과 앱, 웹사이트, SaaS, API로의 통합.
- **허가하지 않음:** Skill, 프롬프트, 샘플의 재판매, 이름 변경, 재포장 배포.
- Xiaoxiaodong 멤버십에는 상업 라이선스가 포함되지 않습니다. 샘플의 원본 사진은 각 촬영자에게 권리가 있으며 효과를 보여 주기 위해서만 싣습니다.

신청하려면 Xiaoxiaodong의 WeChat을 추가하고 "상업 라이선스"라고 적어 주세요. 전체 조건과 QR 코드는 [상업 라이선스 안내](COMMERCIAL.md)(중국어·영어)에 있습니다.
