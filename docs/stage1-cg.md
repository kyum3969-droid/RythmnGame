# 1스테이지 스토리 컷 (만화컷) · 위치와 나노바나나 프롬프트 (2026-12-13)

대본은 `docs/stage1-story.md`(2판). 게임과 별개로, 레벨과 레벨 사이에 이야기만 보여 주는 만화컷을 넣는다. 고해상도 애니메이션 그림 한 장이 화면을 채우고, 게임은 그 위에 글자(지문·대사)만 얹는다.

## 나누는 기준
- **게임**: 택배와 노래로만 말한다. 벨트 위에서, 곡이 도는 동안 일어나는 일. 플레이 중 대사, 벨트 컷씬(1-4 만남·받아 내기), 1-3 기억 속 골목, 1-5 귀갓길과 방(비트 쌓기).
- **만화컷**: 벨트 밖에서, 곡이 없을 때 일어나는 일. 출근, 휴게 시간, 퇴근, 새벽의 방, 종료 벨 뒤의 대화, 추석 뒤.
- 그래서 지금 게임 데이터의 인트로·엔딩 대화는 대부분 만화컷으로 옮겨 간다. 게임 인트로에는 조작을 알려 주는 줄만 남긴다(1-1 "장갑 껴." "내가 상자 올리면…", 1-4 "지우는 위에 싣고, 신입은 둘 다 찍어. 닿는 쪽.").
- **만화컷은 깼을 때의 이야기만 그린다.** 다음 레벨로 넘어갈 때 앞 레벨의 '뒤' 컷과 다음 레벨의 '앞' 컷을 이어서 보여 준다. 실패 대사("…내일 또 하자.", "…오늘은 그냥 자자." 등)는 게임 안 짧은 글로 남긴다.

## 흐름

| 묶음 | 자리 | 컷 수 | 우선 |
|---|---|---|---|
| 프롤로그 | 1-1 앞 | 2 | 선택 |
| 1-2 앞 · 꿈 / 1-2 뒤 | | 3 / 2 | 선택 |
| 1-3 앞 / 1-3 뒤 · 샘플 | | 1 / 2 | 선택 |
| 1-4 앞 · 지원 | 하은 첫 등장 | 4 | 권장 |
| 1-4 뒤 · 퇴근 | 이름, 이어폰 | 3 | 권장 |
| **1-5 앞 · 자판기** | 하은이 문을 연다 | 7 | **필수** |
| **1-5 뒤 · 새벽 다섯 시** | 파일 이름 | 3 | **필수** |
| 1-6 앞 · 약속 | | 4 | 권장 |
| **1-6 뒤 · 종료 벨** | 지우의 결심 | 6 | **필수** |
| **에필로그 · 추석이 지나고** | 빈자리, 이어폰 | 7 | **필수** |

- **필수**는 게임이 택배와 노래로는 도저히 말할 수 없는 부분이다(23컷). 권장은 하은과 지우 줄기를 또렷하게 하고(11컷), 선택은 고정된 1-1~1-3을 같은 그림체로 맞출 때(10컷).
- 1-4 퇴근 인사(지금 곡 끝 컷씬)와 1-5 자판기 커피(대본에서 '컷씬, 조작 없음')는 게임에서 빼고 만화컷으로 옮긴다. 그러면 1-5의 게임은 귀갓길과 방뿐이다(`stage1-story.md` '정할 것'의 1-5 길이와 같은 문제).
- 1-4 받아 내기(곡 중 슬로 모션)는 벨트 위의 일이라 게임에 둔다. 만화컷 그림을 게임 안 컷인으로 한 장 쓰고 싶어지면 여기 하나가 후보.

## 그림 규칙
1. **16:9 한 장이 화면 전체.** 아래 1/4은 어둡게 비워 둔다(대화창 자리). 그림 위에 글자·숫자·말풍선은 없다.
2. **화면이 담긴 글은 게임이 그린다.** 5b-2 파일 이름 칸('하은' → 지움 → '새 비트'), E-3 쪽지 손글씨, E-4 '한 번 더.mp3'는 그림을 빈칸으로 두고 게임이 써 넣는다(타자 치듯 움직이면 좋다).
3. **하은의 눈은 모든 컷에서 모자 그늘.**
4. **신입(플레이어)은 중심에 두지 않는다.** 뒷모습, 어깨, 소매, 스캐너 정도.
5. **샷 크기를 섞는다.** 넓게(장소) → 중간(사람) → 가까이(손·시계·폰·이어폰). 손, 시계, 동전, 이어폰 줄 같은 가까운 컷이 대사를 대신한다.
6. **짝 구도**: 4b-3(하은이 이어폰을 본다)과 E-5(이어폰을 꽂는다)는 같은 앵글. E-5는 4b-3을 편집해서 만든다. 기둥과 이어폰은 4b-3, 6a-4, 6b-4, E-2, E-5에 계속 나온다.
7. **웃긴 컷**(지우의 착각: 4a-3, 4b-2, 5a-1, 5a-6)은 홍조·반짝이·땀방울 정도만. SD 캐릭터로 바꾸지 않는다.
8. 연출은 컷마다 천천히 밀거나 당기는 정도(느린 팬·줌)와 페이드. 글이 여러 줄인 컷은 그림 한 장에 글이 차례로 바뀐다.

## 만드는 순서
1. **캐릭터 시트 네 장**(1단계): `docs/art/`의 도트 시안을 붙여 넣고 애니 시트로 다시 그린다.
2. **장소 판 세 장**(2단계): 사람 없이 3라인, 사무실 복도, 지우의 방. 컷마다 해당 판을 장소 참고로 붙인다.
3. **4b-3을 먼저** 뽑고, E-5는 그걸 붙여 넣어 편집한다.
4. 묶음마다 Gemini 대화를 새로 연다. 첫 메시지에 STYLE과 캐릭터 시트 네 장(+장소 판)을 붙이고, 그다음부터는 컷 문단만 하나씩 보낸다. 얼굴이 시트와 달라지기 시작하면 그 인물 시트를 다시 붙인다.
5. AI Studio나 API로 한 장씩 뽑을 때는 STYLE의 규칙 문단을 컷 문단 앞에 붙이고, 비율을 16:9로 둔다. Nano Banana Pro를 쓸 수 있으면 2K 이상.

**자주 고칠 것(후속 지시)**
- 글자가 생기면: "Remove all text, letters and numbers from the image. Keep everything else the same."
- 하은 눈이 보이면: "Hide her eyes completely in the shadow of the cap brim. Keep everything else the same."
- 얼굴이 시트와 달라지면: 시트를 다시 붙이고 "Make [Jiwoo/Haeun/the foreman] match the attached character sheet exactly. Keep everything else the same."
- 정사각으로 나오면: "Extend this image to a 16:9 widescreen composition, keeping the characters unchanged."
- 아래가 꽉 차면: "Move the characters up and keep the bottom quarter of the image dark and empty."

## 1단계: 캐릭터 시트

각 프롬프트에 해당 도트 시안을 붙인다. 게임은 4등신 도트지만 만화컷은 보통 비율(약 7등신)로 그린다.

**반장** (`docs/art/foreman-concept.png`)
```
Redraw the attached pixel-art character as a high-resolution anime character reference sheet: full-body front view, three-quarter view, side view and back view of the same man, plus two head close-ups (calm neutral, a faint smile). Keep the design exactly: a 54-year-old Korean warehouse foreman with a solid build, short grey hair, a grey mustache, a navy baseball cap, an orange reflective safety vest with a white reflective stripe and chest pockets over a dark grey long-sleeve work shirt, dark grey cargo work pants, black work boots. Realistic adult proportions, about 7 heads tall. Clean thin line art, soft cel shading, plain light grey background. No text or labels.
```

**지우** (`docs/art/jiwoo-proportion-concept.png`)
```
Redraw the attached pixel-art character as a high-resolution anime character reference sheet: full-body front view, three-quarter view, side view and back view of the same young man, plus two head close-ups (a bright eager grin, a flustered blush). Keep the design exactly: a 21-year-old Korean university student working a night-shift part-time job, slim and tall, messy dark brown hair with bangs, a burgundy hoodie with the hood up, a neon yellow-green safety vest with a white reflective stripe, a clip-on ID badge and a pocket, charcoal jeans, white sneakers, a white wireless earbud in his ear. Add one extra full-body view of him without the vest: just the burgundy hoodie, hood up, white wired earphones. Realistic proportions, about 7 heads tall. Clean thin line art, soft cel shading, plain light grey background. No text or labels.
```

**하은** (`docs/art/haeun-concept.png`)
```
Redraw the attached pixel-art character as a high-resolution anime character reference sheet: full-body front view, three-quarter view, side view and back view of the same young woman, plus two head close-ups. Keep the design exactly: a 23-year-old Korean woman on the night shift, a red baseball cap with a small white patch on the front, pulled low so that the shadow of the brim always hides her eyes completely (only her nose, lips and chin are visible, never draw her eyes), long straight black hair falling down her back past her shoulders, a sky-blue short-sleeve T-shirt with a white band near the hem layered over black long sleeves, a silver wristwatch on her left wrist, dark charcoal cargo work pants, black work boots. Calm, quiet posture. Realistic proportions, about 7 heads tall. Clean thin line art, soft cel shading, plain light grey background. No text or labels.
```

**신입** (`docs/art/rookie-approved.png`)
```
Redraw the attached pixel-art character as a high-resolution anime character reference sheet: full-body front view, three-quarter view, side view and back view of the same young man, plus one head close-up. Keep the design exactly: a young Korean man, a new hire at a logistics warehouse, messy black hair, a dark teal hoodie with the hood down, a neon yellow-green safety vest with a white reflective stripe, an ID badge and a pocket, dark work pants, holding a black handheld barcode scanner gun. A plain, calm, ordinary face. Realistic proportions, about 7 heads tall. Clean thin line art, soft cel shading, plain light grey background. No text or labels.
```

## 2단계: 장소 판 (사람 없음)

앞에 아래 STYLE의 규칙 문단을 붙여서 뽑는다.

**L1 · 3라인**
```
Location plate, no people. The "line 3" area of the warehouse at night: two long conveyor belts running left to right, the upper one raised behind the lower one; steel racks of cardboard boxes behind them; hanging fluorescent tubes. At the left end of the lower belt stands a grey steel support pillar with a small metal hook at shoulder height; on the hook hangs an old pair of white wired earphones, the cord mended with layers of black tape. Eye-level, medium-wide shot. Cool white light with a few warm patches.
```

**L2 · 사무실 복도**
```
Location plate, no people. The narrow office corridor of the warehouse at night, right outside the heavy steel door to the conveyor line: a punch-card time clock on the wall, a paper-cup instant-coffee vending machine of the kind common in Korea next to a glowing drink vending machine, a cork notice board with blank papers pinned to it, a small trash can. Eye-level wide shot. Cold fluorescent light and the warm glow of the machines.
```

**L3 · 지우의 방**
```
Location plate, no people. The tiny bedroom-studio of a 21-year-old music student at night: a cluttered desk with an open laptop, a small pad controller, two small speakers, a mug and a desk lamp; a rolling chair with a neon safety vest hung over its back; warm string lights along the ceiling, abstract music posters taped to the wall, a shelf with a small clock, an acoustic guitar leaning in the corner, an unmade bed, a curtained window. Medium-wide side view, cozy.
```

## STYLE (묶음마다 첫 메시지)

캐릭터 시트 네 장을 이 순서로 붙이고 보낸다. 그 묶음에서 쓰는 장소 판도 같이 붙인다.
```
I'm making full-screen story panels for a game, like stills from a Japanese TV anime; subtitles will be added later by the game. Attached: character sheets in this order: 1 the foreman, 2 Jiwoo, 3 Haeun, 4 the rookie (a new hire); and the location plates I will refer to. Every image in this chat follows these rules:
- 16:9 widescreen landscape, high resolution.
- Modern anime look: clean thin line art, soft cel shading, painterly detailed backgrounds, cinematic lighting, subtle film grain. Grounded slice-of-life realism with realistic proportions (about 7 heads tall). Comic moments may use light anime expressions (a blush, sparkles, a sweat drop) in the same art style, never chibi.
- Setting: the night shift at a Korean logistics warehouse in autumn, between 2 and 5 a.m.: rubber conveyor belts on metal rollers, steel racks of cardboard boxes, hanging fluorescent tubes, bare concrete floor.
- Characters must match the attached character sheets exactly: face, hair, outfit and colors. Haeun's eyes are never visible: the brim of her red cap always shades them, so only her nose, mouth and chin show.
- No text, letters, numbers, speech bubbles, captions, logos or watermarks anywhere. Screens, signs, labels and papers are blank.
- The bottom quarter of every image is darker and free of important detail, for the subtitle box.
Reply "OK" and wait for the first panel.
```

## 3단계: 컷

컷마다 위에 얹을 글, 아래에 그림 프롬프트. 글은 대본 그대로다.

### 프롤로그 (1-1 앞, 선택)

**P-1** · (지문) 새벽 2시 50분. 물류센터 B동. 첫 출근.
```
Exterior of a huge logistics warehouse at 2:50 a.m., seen from the parking lot: a long grey building with a large blank sign panel, loading docks with lit shutters, a few trucks backed in, tall street lights, thin autumn mist. The rookie, small in the frame and seen from behind, walks toward the staff entrance. Wide establishing shot. Cold blue night, warm orange dock lights.
```

**P-2** · 반장 "네가 신입이냐? 나는 3라인 반장이다." / "이리 따라와. 바로 작업할 수 있지?"
```
Use the office corridor plate. The foreman stands in front of the steel door to the line, facing the viewer, arms loosely at his sides, sizing up a newcomer with a calm, slightly stern look under his navy cap. Eye-level shot from the rookie's point of view, medium-full shot. Faintly flickering fluorescent light mixed with the warm glow of the vending machines. A little intimidating, not hostile.
```

### 1-2 앞 · 꿈 (선택)

**2a-1** · 지우 "안녕하세요! 지우예요. 오늘은 반장님 오실 때까지 제가 페어예요."
```
Use the line 3 plate. Jiwoo stands behind the conveyor belt, waving at the viewer with a big friendly grin, white wireless earbuds in his hand. Medium shot from the rookie's point of view, across the belt. Bright and cheerful, a little too energetic for 2:40 a.m.
```

**2a-2** · 지우 "형은 꿈 있어요? 저는 있어요." / "언젠가 제 곡으로 페스티벌 무대 서는 게 꿈이에요."
```
Jiwoo leans on the stopped conveyor belt, looking up and away with shining eyes, talking about his dream. In the dark gaps between the racks behind him floats a translucent daydream: festival stage lights, a crowd of silhouettes with raised hands, drifting confetti, clearly imagination, soft and see-through. Medium close-up, slightly low angle. Pink and cyan glow from the imagined stage on his face. Hopeful: someday.
```

**2a-3** · (지문) 지우가 이어폰을 양쪽에 꽂았다. / 지우 "반장님한테 말하시면 안 돼요. 이게 있어야 업무 효율이 늘거든요!"
```
Close-up: Jiwoo pushes white wireless earbuds into both ears and holds a finger to his lips with a mischievous wink, asking the viewer to keep a secret. The belt and boxes blurred behind him. Playful.
```

### 1-2 뒤 (선택)

**2b-1** · 지우 "반장님, 어땠어요? 드롭 좋았죠?" / 반장 "…시끄럽다."
```
End of the shift. Jiwoo leans toward the foreman, eager, eyes sparkling, waiting for praise. The foreman stands with his arms crossed, face stern, looking away. Medium two-shot. Warm end-of-night light. Comic timing.
```

**2b-2** · (지문) 그런데 반장님 발끝이 아직 까딱이고 있었다.
```
Low close-up of the foreman's black work boots on the concrete floor by the belt: the toe of one boot is still tapping, with small motion lines. Jiwoo's white sneakers blurred in the background. Quiet and funny.
```

### 1-3 앞 (선택)

**3a-1** · 반장 "…오늘도 이어폰이냐." / 지우 "네! 신곡 나왔거든요." / "한번 들어보실래요?" / (지문) 반장님은 대답 대신 벨트 뒤로 가서 팔짱을 꼈다.
```
Use the line 3 plate. Jiwoo holds out one white wireless earbud toward the foreman with a hopeful grin. The foreman, without answering, has walked behind the belt and stands with his arms folded, face unreadable. Medium two-shot across the belt. Cool light.
```

### 1-3 뒤 · 샘플 (선택)

**3b-1** · 지우 "반장님 기타, 제 곡에 샘플로 써도 돼요?" / 반장 "…샘플이 뭔데." / 지우 "반장님 박자를 제 곡에 넣는 거요." / 반장 "…마음대로 해."
```
End of the shift, the belt stopped. Jiwoo leans in toward the foreman, phone in hand, asking for something with an earnest face. The foreman wipes his hands on a small towel, looking away, gruff but not refusing. Medium two-shot, side view. Warm amber light with faint rain-blue reflections on the concrete floor, like an echo of a rainy night alley.
```

**3b-2** · (지문) 반장님은 지우 이어폰 한쪽을 다시 귀에 꽂아봤다. 이번엔 빼지 않았다.
```
The foreman stands with one of Jiwoo's white wireless earbuds in his ear, eyes closed, listening, the corner of his mouth almost a smile under the grey mustache. Jiwoo stands next to him with the other earbud in his own ear, watching him with surprised delight. Two-shot from the side, the stopped belt running diagonally through the frame. Warm amber light. Two generations sharing one song.
```

### 1-4 앞 · 지원 (권장)

**4a-1** · (지문) 명절 물량 첫 주. 3라인에 벨트가 하나 더 열렸다.
```
Use the line 3 plate. The holiday rush: towers of cardboard boxes stacked everywhere, both conveyor belts now running, extra carts in the aisle, a few distant workers. High wide shot from above the racks. Busy, cold fluorescent light.
```

**4a-2** · (지문) 아래 벨트에 처음 보는 사람이 서 있다. 모자를 깊게 눌러쓰고, 시계를 본다.
```
From Jiwoo's place at the upper belt, looking down the line: at the far end of the lower belt stands Haeun, a stranger, slim, her red cap pulled low, glancing at the silver watch on her left wrist, her long black hair down her back. She is small in the frame but sharp; the foreground (the edge of the upper belt, a box) is blurred. Cool light, a single warm tube above her. Quiet, distant, a little mysterious.
```

**4a-3** · 지우 "형, 형. …저 누나는…" / 반장 "2라인에서 지원 나왔다. 하은이다."
```
Comic panel. In the foreground Jiwoo grabs the rookie's sleeve and whispers urgently, wide-eyed and blushing, glancing toward the lower belt. The foreman stands beside them with a flat, unimpressed face, answering without looking. Haeun blurred far in the background. Medium three-shot. Light comedic expressions.
```

**4a-4** · 지우 "아, 넵! 지우예요! 잘 부탁드려요!" / (지문) 하은은 고개만 한 번 까딱했다.
```
Jiwoo bows deeply toward Haeun across the belts, far too eager, a sweat drop by his head. Haeun answers with only a small nod, her face hidden under the red cap, her hands on her belt. Medium-wide side view with the two belts between them. Comic contrast between his energy and her calm.
```

### 1-4 뒤 · 퇴근 (권장)

**4b-1** · 하은 "수고했어, 지우."
```
After the shift, the belts stopped. Haeun walks toward the exit with a small bag on her shoulder and raises one hand slightly without fully turning around; only the corner of her mouth shows under the cap. Jiwoo in the foreground, out of focus, turning to watch her go. Medium shot. Warm, tired end-of-night light.
```

**4b-2** · 지우 "…형. 방금 제 이름 불렀어요." / "아까 그 손 봤어요? 하나도 안 보고 잡았어요."
```
Comic panel. Jiwoo, frozen and bright red, clutches the rookie's arm with both hands and stares at him with trembling, sparkling eyes, overwhelmed; the rookie looks back at him blankly. Small sparkles and a pink glow around Jiwoo. Medium close-up two-shot. Light comedic expressions.
```

**4b-3** · (지문) 하은이 나가다 말고, 기둥 고리에 걸린 낡은 이어폰을 한 번 봤다. *(E-5와 짝, 먼저 뽑는다)*
```
Use the line 3 plate, with half the fluorescent tubes switched off. Haeun, on her way out with a small bag on her shoulder, has stopped a few steps past the pillar and looks back over her shoulder at the old taped earphones hanging on the hook, seen mostly from behind, her long black hair down her back. The pillar and the earphones are sharp in the left third of the foreground. Medium-wide shot from behind and slightly to the side. Dim, cool blue-grey light, one tube still lit above the pillar. A door she has kept closed.
```

### 1-5 앞 · 자판기 (필수)

**5a-1** · (지문) 다음 날 밤, 휴게 시간. 하은이 라인 끝에서 지우를 불렀다. / 하은 "지우. 잠깐 나와 봐." / 지우 "(작게) 형… 같이 가요. 저 혼자 못 가요."
```
Use the line 3 plate. Break time. At the far end of the line Haeun tilts her head once toward the corridor, calling Jiwoo over. In the foreground Jiwoo, stiff with nerves, grips the rookie's sleeve and pleads with him to come along. Medium-wide shot with depth from the pair in front to Haeun at the back. Light comedic expression on Jiwoo.
```

**5a-2** · (지문) 사무실 앞 자판기. 하은이 동전을 세어 넣는다. 커피 셋.
```
Use the office corridor plate. Close-up of Haeun's hands at the paper-cup coffee vending machine: her left hand holds a few coins in the palm, her right hand feeds one into the coin slot; the silver wristwatch on her left wrist catches the light. Shallow depth of field, warm glow from the machine. Every coin counts.
```

**5a-3** · 하은 "어제 그거. 흥얼거린 거. 네 곡이야?" / 지우 "네! 아직 반밖에 없는데…"
```
Use the office corridor plate. The three stand by the vending machine with small paper cups of coffee, thin steam rising. Haeun leans against the wall and asks something casually; Jiwoo answers far too eagerly, almost spilling his cup; the rookie stands quietly holding his. Medium-wide three-shot. Cold fluorescent light and the warm glow of the machines.
```

**5a-4** · 하은 "(컵을 한참 본다) …나도 옛날에 뭐 좀 썼었어." / 지우 "노래요?" / 하은 "(시계를 본다) …가사. 비트 위에 얹는 거."
```
Use the office corridor plate. Haeun leans against the wall holding her paper cup in both hands, head bowed, looking down into the coffee for a long moment; her silver wristwatch catches the light. Jiwoo stands across from her gripping his cup, suddenly serious, watching her. In the near foreground, out of focus, the rookie's shoulder in the neon vest. Medium shot over the rookie's shoulder. The vending machine glow is the only warm light. A quiet confession.
```

**5a-5** · 하은 "그거 다 만들면, 한 번만 들려줘."
```
Close-up of Haeun in three-quarter profile against the corridor wall, cup lowered, mouth calm, saying something quietly toward Jiwoo off-frame; her eyes hidden under the cap brim. Soft warm light on her chin and lips, the corridor dark behind her. Tender and restrained.
```

**5a-6** · 지우 "…!! 네!!! 오늘 만들게요!!"
```
Comic panel. Close-up of Jiwoo's face lighting up with overwhelming joy: huge shining eyes, mouth open, red cheeks, the paper cup squeezed in his hand, sparkles bursting around him. Background simplified to a soft glowing gradient. Light comedic anime expression.
```

**5a-7** · (지문) 하은은 빈 컵을 구겨 버리고 먼저 들어갔다. 지우는 한참 거기 서 있었다.
```
Use the office corridor plate. Haeun walks away toward the steel door to the line, seen from behind, having just tossed a crumpled paper cup into the trash can. Jiwoo stands alone by the vending machine in the foreground, holding his cup, steam still rising, staring after her. Wide shot down the long corridor. Quiet afterglow.
```

### 1-5 뒤 · 새벽 다섯 시 (필수)

**5b-1** · (지문) 새벽 다섯 시. 지우는 노트북을 덮지 못했다.
```
Use Jiwoo's room plate. 5 a.m. Jiwoo (the hoodie version without the vest, hood up, white wired earphones) sits on the rolling chair, hunched toward the open laptop, unable to close it. Through the curtained window the sky is turning from night to pale dawn blue. Side view, medium-wide, a cozy cross-section feeling. Blue screen light on his face, warm string lights, cool dawn from the window.
```

**5b-2** · (지문) 파일 이름 칸에 '하은'이라고 썼다가, 지우고, '새 비트'라고 저장했다. *(빈칸에 게임이 글자를 쳤다 지운다)*
```
Close-up over Jiwoo's shoulder of the laptop screen: a plain save-file dialog box with one empty name field and a blinking cursor, no readable text and no logos, the field large and clearly visible in the upper middle of the frame. His finger hovers over the keyboard, hesitating. Shallow depth of field, blue screen glow, the dawn window blurred at the edge.
```

**5b-3** · 지우 "…다 만들었다고 하면, 진짜 해 주려나."
```
Use Jiwoo's room plate. Jiwoo leans back in the rolling chair, head tipped back, looking up at the string lights on the ceiling, the wired earphones hanging loose around his neck, a tired, nervous, hopeful half-smile. Dawn light growing in the window. Medium shot from slightly above.
```

### 1-6 앞 · 약속 (권장)

**6a-1** · (지문) 다음 날 밤. 지우가 평소보다 일찍 와 있다. / 지우 "누나! 다 만들었어요! 밤새서요!"
```
Use the line 3 plate, before the shift, only some tubes lit. Jiwoo is already there, bouncing on his toes and waving, his phone held up in his other hand; his eyes are red and tired but his grin is huge. In the foreground, seen from behind, Haeun has just arrived. Medium shot.
```

**6a-2** · 하은 "…밤샜어? 눈 빨갛다." / 지우 "괜찮아요! 약속했잖아요."
```
Haeun leans a little closer to Jiwoo, looking at his tired face, her head tilted with mild worry, her eyes hidden by the cap. Jiwoo grins back proudly, rubbing one red eye. Close two-shot, side view. Soft warm light.
```

**6a-3** · 반장 "…볼륨은 줄여라." / 하은 "(작게 웃는다) 일하면서 들어 볼게."
```
The foreman walks past behind them with a paper cup of vending-machine coffee, deadpan, glancing at Jiwoo's phone. In the foreground Haeun's mouth curves into a small smile, the first one. Medium shot: the foreman slightly out of focus behind, Haeun's smile in focus.
```

**6a-4** · (지문) 지우가 폰을 기둥에 세웠다. 화면에 빨간 녹음 표시가 켜진다. / 지우 "현장음도 같이 딸 거예요!"
```
Use the line 3 plate. Close-up of the steel pillar: Jiwoo's phone propped against it at the edge of the lower belt, its blank screen showing only a small red recording dot. Above it, on the hook, hang the old taped earphones. Jiwoo's hand is just letting go of the phone. Shallow depth of field, the belt behind about to move.
```

### 1-6 뒤 · 종료 벨 (필수)

**6b-1** · (지문) 종료 벨이 울린다. 지우 폰의 녹음 시간이 멈춘다.
```
Close-up of Jiwoo's phone propped against the pillar after the end-of-shift bell: the small recording dot on its blank screen has turned grey. The belt behind has come to a halt; the light is dimmer. Stillness after the music.
```

**6b-2** · 지우 "…누나, 진짜였네요." / 하은 "…옛날 얘기야."
```
The stopped line. Jiwoo stares at Haeun in awe, mouth slightly open. Haeun stands half turned away from him, looking down at the belt, her face hidden under the cap. Medium two-shot with the pillar between them. Warm fluorescent light, the edges of the warehouse going dark.
```

**6b-3** · 지우 "근데 왜 그만뒀어요?" / 하은 "(시계를 본다) …무거워서."
```
Close-up of Haeun's left wrist with the silver wristwatch, her hand resting on the edge of the stopped belt. Her lowered face is blurred at the top of the frame. Heavy and quiet.
```

**6b-4** · 하은 "(이어폰 줄을 한 번 만지고, 손을 뗀다) 너는 내려놓지 마. 그 비트, 끝까지 가."
```
Haeun stands by the pillar; her fingers have just touched the taped cord of the old earphones on the hook and are letting go. She is half turned toward Jiwoo, saying something quietly, her mouth calm. Jiwoo faces her, stunned, hands hanging at his sides. His phone is still propped against the pillar. Medium two-shot with the pillar between them; her hand and the earphones in sharp focus. Warm fluorescent light. "Don't put yours down."
```

**6b-5** · (지문) 지우는 한참 말이 없었다. / 지우 "…반장님. 저 야간, 이번 주까지만 할게요."
```
Jiwoo alone in the frame by the stopped belt, head lowered, fists clenched, now lifting his eyes with a new resolve toward someone off-frame to the right. Medium close-up. Cool light from above, a warm edge light on his face.
```

**6b-6** · 반장 "…명절 물량 한창인데." / "…가라. 신입 있다."
```
The foreman stands at the stopped belt in profile, one hand resting flat on the belt, not looking at Jiwoo, his face set but soft. Jiwoo stands a few steps behind him, head slightly bowed, holding his breath. In the near foreground, out of focus, the rookie's shoulder in the neon vest and his hand holding the black barcode scanner. Medium shot. Warm, low, end-of-night light. "Go. We have the rookie."
```

### 에필로그 · 추석이 지나고 (필수)

**E-1** · (지문) 추석 연휴가 끝나고 첫 밤. 위 벨트 자리가 비어 있다.
```
Use the line 3 plate. A night some days later, after the autumn holiday. The upper belt stands empty where Jiwoo used to work; the lower belt is about to start. No one in focus. Wide shot. All tubes on; calm and a little lonely.
```

**E-2** · (지문) 기둥 고리, 하은의 낡은 이어폰 줄에 쪽지가 감겨 있다.
```
Extreme close-up of the hook on the pillar: a small folded paper note is wound around the taped cord of the old earphones. Shallow depth of field, the belts blurred behind, one fluorescent tube glowing above. Quiet and tender.
```

**E-3** · (쪽지) "반장님 기타, 누나 목소리 한 줄, 형 삑 소리. 다 넣어서 갈게요. 끝까지 가 볼게요. — 지우" *(빈 종이에 게임이 손글씨를 얹는다)*
```
Close-up of Haeun's hands holding a small unfolded note of lined paper facing the viewer; the paper is completely blank and fills the middle of the frame, with room for handwriting to be added later. The pillar and the taped earphones blurred behind. Warm light.
```

**E-4** · (지문) 하은 폰에 지우가 보낸 파일 하나. '한 번 더.mp3' *(화면 카드에 게임이 파일 이름을 얹는다)*
```
Close-up of Haeun's hand holding her phone; the screen shows a single plain blank audio-file card with a simple play-button shape and no readable text. Her thumb hovers over it. The belt blurred behind.
```

**E-5** · (지문) 하은이 고리에서 이어폰을 내려, 처음으로 귀에 꽂았다. *(4b-3 결과를 붙여 넣고 편집)*
```
Edit the attached image (the line with the pillar and the hanging earphones). Keep exactly the same camera angle, composition, pillar, hook, belts and art style, 16:9, no text anywhere. Change only this: all the fluorescent tubes are on and the light is a little warmer. Haeun now stands at the pillar, same outfit; she has taken the old taped earphones off the hook and is putting one into her ear for the first time, the unfolded note in her other hand. The hook is empty. The upper belt behind is empty. The corner of her mouth has softened; her eyes stay hidden under the red cap.
```

**E-6** · (지문) 반장님은 아무 말 없이 벨트를 한 번 두드렸다.
```
Close-up of the foreman's hand tapping the edge of the lower belt once, the rubber belt just starting to move. Haeun blurred in the background by the pillar. Warm light. A silent go-ahead.
```

**E-7** · (지문) 벨트가 돈다. 첫 상자.
```
Low angle at belt level: the first cardboard box of the night rolls along the conveyor toward the viewer. Behind it, out of focus, the foreman, Haeun with one earphone in, and the rookie with his scanner take their places. Warm, hopeful light. The line goes on.
```

## 게임 쪽에서 바뀌는 것 (메모, 아직 안 함)
- 만화컷을 보여 주는 장면(레벨 사이, 깼을 때 '뒤' → 다음 '앞')과, 16:9 그림 + 대화창 + 빈칸 글 쓰기(5b-2, E-3, E-4)가 필요하다.
- 레벨 `intro`·`outro`에서 만화컷으로 옮긴 줄은 빼고, 조작 안내와 실패 대사만 남긴다.
- 1-4의 퇴근 인사 컷씬과 1-5 커피 컷씬은 게임 데이터에서 빠진다.
- 1-6 엔딩의 `note16` 그림은 E-1~E-7로 바뀐다.
