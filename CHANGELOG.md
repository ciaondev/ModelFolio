# 바뀐 점 · Changelog

버전 번호는 `modelfolio/version.py` 한곳에서 정하고 설치 파일·About·공유 파일(.mfolio)·업데이트 확인이 같이 씁니다.
릴리스 알림에는 아래에서 그 버전 칸이 그대로 나옵니다(앱 화면 언어에 맞춰 한국어 또는 English).

The version number lives in one place (`modelfolio/version.py`) and is shared by the installer, About, share files (.mfolio)
and the update check. The update notice shows the matching section below, in the app's display language.

## 0.4.6 — 2026-11-29

### 한국어
- **피규어 샷(렌더 창 맨 위 원클릭):** 렌즈 85mm·심도 0.5·입체감 조명·반광 바닥·카메라 높이 12°·거리 ×1.6을 한 번에 맞춥니다. 누르면 배경 칸으로 안내해 배경만 고르면 됩니다.
- **조명 프리셋 [부드럽게]/[입체감](스튜디오):** 부드럽게 = 앞에서 고르게(자동 맞춤), 입체감 = 옆에서 낮게 비추는 작은 주광 + 약한 보조광 + 센 윤곽광으로 한쪽에 그늘이 져 둥근 몸이 살고 바닥 그림자가 뻗습니다.

### English
- **Figure shot (one click at the top of the render window):** sets an 85mm lens, depth of field 0.5, form lighting, a semi-gloss floor, 12° camera height and ×1.6 distance at once, then points you to the background section so you only pick a background.
- **Lighting presets Soft / Form (studio):** Soft = even light from the front (auto fit); Form = a small, low key light from the side with weak fill and strong rim light, so one side falls into shade, round shapes stand out and the floor shadow stretches.

## 0.4.5 — 2026-11-29

### 한국어
- **반사 HDRI(스튜디오 조명, 기본 켬):** 단색 주변광 대신 스튜디오 사진 조명(HDRI)을 배경색으로 물들여 씁니다. 금속·광택 파츠(금 테두리 등)에 조명판 무늬가 비쳐 훨씬 입체적이고, 파스텔 배경색은 그대로 유지됩니다. 조명 칸에서 켜기·세기를 조절합니다.
- **부드럽게(Auto Smooth) 기본 켬:** 각진 면 그대로인 모델(STL 등)도 매끈하게 그리고, 35°가 넘는 모서리는 그대로 둡니다. 이미 매끈한 모델은 바뀌지 않습니다.
- **재질 '피규어 PVC'·'도색 레진(코팅)':** 피규어 느낌의 반들한 코팅. 파츠 탭 재질에서 고른 뒤 '모든 파츠에'로 한 번에 바꿀 수 있습니다.
- **'최고' 품질:** 픽셀 필터를 가우스로 바꿔 가장자리를 더 부드럽게(다른 품질은 속도를 위해 그대로).

### English
- **Reflection HDRI (studio lighting, on by default):** a studio photo lighting HDRI, tinted to the background color, replaces the flat ambient light. Metal and glossy parts (like gold trims) reflect softbox patterns and look much more three-dimensional, while pastel backgrounds keep their color. Toggle and set the strength in the lighting section.
- **Auto Smooth on by default:** faceted models (e.g. STL) render smooth while edges sharper than 35° stay crisp. Already-smooth models are unchanged.
- **Materials "Figure PVC" and "Painted resin (coated)":** a glossy figure-like coat. Pick it in the Parts tab and use "All parts" to apply it at once.
- **"Max" quality:** uses a Gaussian pixel filter for smoother edges (other qualities keep the faster filter).

## 0.4.4 — 2026-11-29

### 한국어
- **렌더 배경 [AI 배경지]:** AI가 그린 그림(파스텔 보케·그라데이션·열기구 무늬·흐린 방·모험 지도 등)을 스튜디오 배경지에 붙여 렌더합니다. 원근·심도·그림자는 렌더러가 계산해 단색처럼 안정적이고, 무늬·색은 작품에 맞게 고를 수 있습니다. 문장 입력·추천 칩 5개·후보 1~4장, 만든 그림은 라이브러리에 남아 다시 쓰고(지우기 가능), 좌우·위아래·확대·흐림을 조절합니다(AI 배경 팩 필요, 고른 그림은 조명 미리보기에도 바로 보임).
- **[장면] 소품 무늬 바로잡기:** 소품 텍스처가 위아래로 뒤집혀 붙어 탁자·선반 무늬가 엉뚱한 조각과 섞여 '뜯긴' 것처럼 보이던 것을 고쳤습니다. 너무 매끈한 상판이 창·화분을 거울처럼 비추던 것도 줄였습니다.
- **[장면] 기본값:** 장면을 고르면 렌즈 50mm, 심도 0.3 이상으로 맞춥니다(사진처럼 모델이 크게, 뒤는 흐리게).
- **AI 먼 배경 후광:** 먼 배경을 흐릴 때 모델 가장자리 색이 번져 생기던 하얀 후광을 없앴습니다.

### English
- **Render background "AI backdrop":** puts an AI-painted picture (pastel bokeh, gradient, hot-air balloons, blurred room, adventure map…) on the studio backdrop and renders it. Perspective, depth of field and shadows are computed by the renderer, so it's as stable as a plain color while the pattern and colors can match the piece. Prompt box, 5 suggestion chips, 1–4 candidates; pictures stay in the library for reuse (deletable), with left/right, up/down, zoom and blur controls (needs the AI background pack; the chosen picture also shows in the lighting preview).
- **Scene prop textures fixed:** prop textures were applied upside down, mixing wood grain from other parts so tables and shelves looked torn. Overly glossy tabletops no longer mirror windows and plants.
- **Scene defaults:** choosing a scene now sets a 50mm lens and depth of field of at least 0.3 (larger model, blurred background, like a photo).
- **AI far background halo:** removed the white halo around models caused by edge colors bleeding when the far background is blurred.

## 0.4.3 — 2026-11-29

### 한국어
- **[장면] + AI 먼 배경:** 탁자·소품·모델은 3D 렌더 그대로 두고, 그 뒤의 먼 방 풍경만 AI가 새로 그려 심도처럼 흐리게 합칩니다. 원근·바닥·그림자는 3D가 맞추고 분위기만 AI가 바꿔, 모델이 탁자 끝에 떠 보이는 일이 없습니다. 설명을 비우면 장면에 맞는 문장을 씁니다(AI 배경 팩 필요).
- **AI 배경 칸:** 원근·조명이 정확해야 하면 [장면]을 추천한다는 안내를 넣었습니다.

### English
- **Scene + AI far background:** keeps the table, props and model as the 3D render and has AI repaint only the distant room behind them, blurred like depth of field. Perspective, floor and shadows come from 3D and only the mood changes, so the model no longer floats at a table edge. Leave the description empty to use a prompt matching the scene (needs the AI background pack).
- **AI background section:** now suggests Scene when perspective and lighting must be exact.

## 0.4.2 — 2026-11-29

### 한국어
- **렌더 배경 [장면]:** 실제 3D 소품과 실내 조명(HDRI)으로 만든 장면에 작품을 실제 크기로 올려 함께 렌더합니다. 장면 8개(원목 책상·창가, 흰 스튜디오 받침대, 유리 진열장, 공방 작업대, 키보드 옆 책상, 카페 테이블, 아이 방 선반, 저녁 협탁). 소품·HDRI는 Poly Haven(CC0) 자료를 한 묶음으로 만든 '장면 팩'(약 71MB, ModelFolio 릴리스에서 받고 SHA-256 확인)으로 받습니다. 모델 자리(좌우·앞뒤)·방 방향·밝기를 조절하고, 카메라는 구도에서 정합니다. 그림자·반사·닿는 곳이 실제로 계산됩니다.
- **고품질 렌더링 창:** 크기를 정사각·세로 4:5로 고르면 결과 그림이 세로로 넘쳐 아래 버튼 줄(표지로·저장·렌더링 등)을 덮던 것 — 그림은 남은 칸 안에 비율 그대로 맞추고, 버튼 줄은 창이 좁아도 늘 보이게(좁으면 두 줄로).
- **렌더 배경의 하얀 얼룩:** 반사·반광 바닥에서 휘어 오르는 배경지까지 반짝여 앞쪽 주광이 모델 뒤 위쪽에 하얀 얼룩으로 비치던 것 — 광택은 평평한 바닥에만, 배경지는 휘어 오를수록 매끈하게 무광으로. 배경지도 모델에서 더 뒤로, 윤곽광은 더 높고 좁게.
- **조명 자동 맞춤(스튜디오·어두운 연출, 기본 켬):** 작품 모양(키 큰 피규어·납작한 물건)과 카메라 높이에 맞춰 주광 방향·높이·크기를 정합니다. 노란 점·높이·크기를 손으로 바꾸면 자동이 꺼지고 그 자리를 그대로 씁니다('자동 맞춤' 버튼으로 다시 켜기).
- **조명 미리보기:** 조명·배경·구도를 바꾸면 같은 렌더러로 작게(긴 변 480px) 빨리 그려 바로 보여 줍니다(그래픽카드에서 약 1초). '바꾸면 미리보기'로 끄고 켤 수 있습니다.
- **AI 배경 합성:** 모델이 배경 위에 따로 노는 느낌을 줄였습니다. 빈 장면을 그린 뒤 모델을 얹고 모델 자리는 남긴 채 둘레만 다시 그려(깊이 그림에 모델 모양을 넣어) 표면이 모델 밑까지 이어지게 하고, 바닥 그림자는 조명 방향 대신 실제로 바닥에 닿는 면 기준(닿는 곳이 가장 진하게)으로 바꿨습니다. 마지막에 원래 렌더를 그대로 덮어 모델 모양·색은 바뀌지 않습니다.

### English
- **Render background "Scene":** places your model at real size in a scene built from real 3D props and indoor lighting (HDRI), rendered together. Eight scenes (wooden desk by a window, white studio pedestal, glass display case, workshop bench, desk by a keyboard, café table, kid's room shelf, nightstand at evening). Props and HDRIs come from Poly Haven (CC0) as one "scene pack" bundle (about 71MB, downloaded from the ModelFolio release and checked with SHA-256). Adjust the model position (left/right, front/back), room direction and brightness; the camera follows Framing. Shadows, reflections and contact are computed for real.
- **High-quality render window:** choosing Square or Portrait 4:5 made the result overflow downward and cover the button bar (Cover, Save, Render…). The image now fits the remaining area with its aspect kept, and the button bar always stays visible (wraps to two lines in narrow windows).
- **White blotch on render backgrounds:** with a reflective or semi-gloss floor, the curved backdrop was glossy too and mirrored the front key light as a white blotch above and behind the model. Now only the flat floor is glossy and the backdrop turns smoothly matte as it curves up; the backdrop also sits further back and the rim light is higher and narrower.
- **Auto-fit lighting (Studio and Dark, on by default):** places the key light's direction, height and size to suit the model's shape (tall figure or flat object) and the camera height. Moving the yellow dot, height or size by hand turns it off and keeps your position (turn it back on with "Auto fit").
- **Lighting preview:** changing lighting, background or framing shows a small quick render (480px long side) from the same renderer right away (about 1 second on a graphics card). Toggle with "Preview on change".
- **AI background compositing:** models no longer look pasted on. After painting the empty scene, the model is placed and only a band around it is repainted (with the model's shape in the depth map), so the surface continues under the model; the floor shadow now follows where the model actually touches the floor (darkest at the contact) instead of the studio light direction. The original render is laid on top at the end, so the model's shape and colors are unchanged.

## 0.4.0 — 2026-10-24

### 한국어
첫 공개 릴리스입니다.
- **자동 칠하기:** 파츠 이름(한/영)·모양으로 역할을 정해 테마(실차·피규어·기계·장난감)별 배색으로 색·재질 칠하기. 배색마다 지금 작품 미리보기 그림, 🎲 다른 조합, 좌우 대칭·같은 원래 색 파츠는 같은 색, 미리보기 후 적용·되돌리기.
- **부위 칠하기 붓:** 한 덩어리 메시도 부위별로. 표면 클릭 → 꺾임·오목한 홈·색 경계까지 비슷한 면 자동 고르기(범위 조절, 한 겹 넓히기·좁히기), 붓으로 문질러 칠하기·지우기, 고른 곳 경계를 붓으로 다듬기, 되돌리기. 고품질 렌더·3MF(삼각형마다 색)·GLB(꼭짓점 색)·공유 파일에 반영.
- **glTF·FBX 자동 그룹:** 노드 계층(문짝·바퀴 등)으로 분해 그룹 초안, glTF 기본색 텍스처를 바르게 찾기, 가짜 그림자 판은 처음부터 숨김.
- **키 스위치:** 파츠를 눌리는 키로(청·갈·적축 소리, 키보드 키·도레미 연결, 만지기·발표에서 클릭). 키보드 플레이트 MX 구멍에 스위치 모델 꽂기, 키캡 끼우기·빼기, 키캡 그룹째 누르기, 어긋난 키캡 자동 바로잡기.
- **작품 공유 파일(.mfolio):** 작품 하나를 파일 하나로 내보내기·가져오기. 편집용(원본 포함)·보기용, 렌더·AI 기록 넣기(선택), PC 경로·사진 촬영 정보(EXIF) 지움, 가져올 때 크기·형식·내용 검사, 형식 버전·최소 앱 버전·단계별 변환.
- **모델로 내보내기:** 3MF(파츠 이름·색, Bambu Studio 부품 이름까지)·GLB·STL(파츠마다, zip). 조립 상태 또는 지금 화면 그대로. 앨범 카드 우클릭·작품 정보 탭에서. Fusion은 삽입 → 메시 삽입으로 열립니다.
- **보기용 공유 파일 보호:** 모델·사진을 AES-GCM으로 봉인해 ModelFolio에서만 열리고(압축을 풀어도 쓸 수 없음), 라이브러리에도 봉인된 채로 둡니다. 선택: 화면용 메시 거칠게(50%·25%, 원래 메시는 파일에 넣지 않음), 비밀번호(가져올 때 물음). 보기용으로 받은 작품은 모델 내보내기·다시 내보내기·고치기가 막힙니다(공유 파일 형식 1.1).
- **라이브러리 보호:** 라이브러리 형식을 바꾸기 전에 자동 백업, 더 새 앱이 만든 라이브러리는 읽기 전용으로 열기.
- **English 화면:** 설정 → 일반 → 언어.
- **간섭 검사·틈 만들기:** 겹침·틈 부족·맞닿음 찾기, 받는 쪽 구멍 넓히기·핀 줄이기, 깨진(열린) 메시도 계산.
- **부품 갈아 끼우기·합치기:** 고친 부품 파일로 그 파츠만 바꾸기, 따로 저장한 부품 파일을 한 작품으로 합치기.
- **분해 경로 편집:** 그룹·경유점·단계·자동 시간, 경로 여러 개와 버전 기록, 분해 유형 18가지, 경첩·슬라이드 동작.
- **고품질 렌더·AI 배경:** 큰 모델을 멀리서 찍을 때 뒤가 잘리던 것 고침, 반광 바닥, 반사 바닥 정리, AI 배경 후보 여러 장·기록·시드, 각도 맞춤, 물 장면.
- **앨범:** 디자인 시안 A 스튜디오·B 매거진·C 전시관·D 추천(모든 시안에서 카드 우클릭 메뉴, 창 너비에 맞춰 줄바꿈), 새 시작 화면.
- **예제 작품·문제 보고:** 처음 실행하면 곰 키링 예제를 넣을지 묻기, About의 [문제 보고]·[로그 폴더](로그 파일에서 사용자 폴더·이름은 지움).
- **이용허락서 1.3:** 개인의 비영리 사용·학교 수업·비영리 단체 무료, 대가를 받는 사용(1인 사업자·프리랜서 유료 의뢰 포함)과 근로자를 둔 사업장·공공기관의 업무용 사용은 문의, 앱 자체의 판매·유료 서비스 제공 금지, 무료 범위에서 만든 결과물은 추가 제한 없음, Ciaon의 코드·그림·문서로 AI 학습 금지. 오픈소스 고지에 AI 모델 이름·라이선스와 OCCT 교체·소스 안내를 보완.
- **라이브러리 기본 위치:** 새로 만들 때 문서 폴더가 OneDrive 안이면 사용자 폴더 아래(`C:\Users\<이름>\ModelFolio Library`)로(동기화 충돌 방지). 이미 있는 라이브러리는 그대로.
- **새 버전 알림:** 하루 한 번 확인 → [지금 설치](SHA-256 확인 후 설치)·[나중에]·[이 버전 건너뛰기], 설정 → 일반 → 업데이트에서 끄기, 인터넷이 없으면 조용히 넘어감.

### English
First public release.
- **Auto color:** assigns roles from part names (Korean/English) and shapes and paints colors and materials with theme palettes (real car, figure, machine, toy). Preview thumbnails of your work for each palette, 🎲 shuffle, matching colors for mirrored parts and parts that shared an original color, preview before applying, undo.
- **Region paint brush:** paint regions of even a single-piece mesh. Click a surface to auto-select similar faces up to creases, concave grooves and color changes (adjustable range, grow/shrink by a ring), brush to paint or erase, refine the selection edge with the brush, undo. Included in high-quality renders, 3MF (per-triangle color), GLB (vertex colors) and share files.
- **glTF/FBX auto groups:** explode group drafts from the node hierarchy (doors, wheels and so on), correct glTF base-color textures, fake shadow planes hidden from the start.
- **Key switches:** turn parts into keys you can press (blue/brown/red switch sounds, keyboard keys and do-re-mi notes, click in hands-on and presentation). Plug MX switch models into a keyboard plate, fit and remove keycaps, press grouped keycaps together, and automatic repair of misaligned keycaps.
- **Share files (.mfolio):** export and import one work as one file. Editable (with originals) or View-only, optional render/AI history, PC paths and photo capture info (EXIF) removed, size/format/content checks on import, format version, minimum app version and step-by-step upgrades.
- **Model export:** 3MF (part names and colors, including Bambu Studio part names), GLB, STL (one per part, zipped). Assembled or exactly as shown. From the album card's right-click menu or the work's Info tab. Fusion opens it via Insert → Insert Mesh.
- **View-only share protection:** the model and photos are sealed with AES-GCM so they open only in ModelFolio (unzipping the file gives nothing usable), and stay sealed in the library. Optional: coarser display mesh (50% or 25%; the original mesh is not included), password (asked on import). Works received as view-only can't be exported as models, re-exported or modified (share format 1.1).
- **Library safety:** automatic backup before the library format changes; libraries made by a newer app open read-only.
- **English UI:** Settings → General → Language.
- **Interference check and clearance fixes:** find overlaps, too-tight gaps and contacts; widen the receiving hole or shrink the pin; works on broken (open) meshes too.
- **Replace and merge parts:** swap a single part with a fixed part file, or merge separately saved part files into one work.
- **Explode path editor:** groups, waypoints, steps and auto timing, multiple paths with version history, 18 explode styles, hinges and sliders.
- **Rendering and AI backgrounds:** fixed the far side being cut off when rendering a large model from a distance, semi-gloss floor, cleaner reflective floor, multiple AI candidates with history and seeds, angle matching, water scenes.
- **Album:** design styles A Studio, B Magazine, C Exhibition, D Featured (card right-click menu in every style, rows wrap to the window width), new start screen.
- **Sample work and problem reports:** offers a Bear Keyring sample on first launch; Report a problem and Log folder in About (user folder and name are removed from the log).
- **License 1.3:** free for individuals' non-commercial use, school classes and non-profits; paid use (including freelance commissions) and business use at workplaces with employees or public institutions need permission; selling the app itself or offering it as a paid service is not allowed; no additional restrictions on output made within free use; no AI training on Ciaon's code, graphics and documents. The open-source notices now list the AI models and their licenses, and how to replace OCCT and get its source.
- **Default library location:** a new library goes under your user folder (`C:\Users\<name>\ModelFolio Library`) when Documents is inside OneDrive, to avoid sync conflicts. Existing libraries stay where they are.
- **Update notice:** checks once a day → Install now (installs after verifying SHA-256), Later or Skip this version; turn it off in Settings → General → Updates; quietly skipped when offline.

## 0.3.0 — 2026-10-18

### 한국어
내부 시험판(공개하지 않음). 아이콘·시작 화면·About, 이용허락서, 설치 파일, 새 버전 확인의 뼈대.

### English
Internal preview (not published). Icon, start screen, About, license, installer and the first update check.
