# 素材清單(垂直切片)

共 **156** 個素材, 其中「多」**19** 個(四個關卡背景、大地圖 / 開始畫面 / 結局夜空三張背景、三職業的待機姿勢、第一隻會遇到的野豬與切片畫面上的羊 / 鷹 / 蜥、三種巢母、守門巨像的頭、開始畫面的倉庫), 其餘 137 個「單」(照已定案的示意圖風格直接產 1 張)。

畫風共通(每一節的說明都隱含這句): 角色、怪物、物件 = chunky pixel-art sprite with dark outlines(同 `mockup/current-level.png`); 背景 = soft painterly watercolor / paper-craft backdrop; 介面 = hand-painted storybook gouache, honey-brown wood + cream parchment, dark-brown ink outlines(同 `hud/final-level.png`)。所有尺寸都是 1280×720 畫布上實際畫出的像素(照 `game/game/art/style.md` 尺寸表); 角色類圖片畫布比判定框稍大時, 一律「腳底中點對齊判定框底邊中點」。

批次: 1 = 切片畫面上已經出現、決定整體風格的東西(高崖主題、劍士、高崖怪、素材、HUD、大地圖); 2 = 其他主題與其他怪物、職業、Boss、裝置; 3 = 面板紋理、開始畫面、結局。

**保留程式繪製(不出圖)**:
- 文字與數字: HUD 持有數 / 產量 / 時間、所有面板與卡片上的字、工程牌號碼、「+N」浮字、連鎖字、教學提示板的字; 按鍵外觀(keycap: Z / X / 方向鍵 / Esc / M)
- 會變長短或形狀的條與線: 怪物血條 / 盾值段、巨像血條、技能冷卻環、獵人射程圈、炸彈範圍圈、回放進度條、地圖連線、教學大箭頭(貝茲曲線); 刺藤花的藤鞭是圖片(`thorn-vine`), 長短由程式拉伸
- 預警與提示: 預備投影(衝撞道、瞄準線、俯衝軌跡、落石柱、爆炸圈、掃區、落點圈、石彈軌跡、裂縫、巨拳落點、光束路線、碎岩落點)、施工藍圖虛線、工程框選、選取金框 + 吊牌三角、卡片的可解鎖金虛線框
- 粒子與特效: 刀光、衝刺速度線、爆炸火球、爆風擊退、擊倒煙、火花、金星、暈眩星、死亡碎片 / 重生碎片、盾碎碎片、巨像崩解碎塊、光束、浮動閃星、旗頂慶祝星、甲蟲引信閃爍
- 遮罩與轉場: 迷霧(主題霧色 + 推霧圓)、過關光圈(圓外鋪 `ui-board` 紋理)、死亡 / 重生暗幕、教學聚光燈、卡片修復灰幕、面板暗幕
- 狀態疊加(用程式改既有圖片, 不另出一張): 受擊閃白、無敵閃爍、潛行半透明 + 虛線殼、受傷紅色調、炸彈工 / 劍士 / 獵人在縮圖裡的職業小記號(盾 / 三角 / 圓)、**巢穴怪記號**(紫色外光描邊 + 頭頂小紫爪印, 不另出巢穴版怪物)、破綻黃光(巢母 / 巨像弱點發黃光圈)、射手蜂瞄準轉橘、卡片木框的主題染色與「修好處數」彩度、商店售完的縮圖壓暗、封鎖卡片壓暗
- 只是位移 / 翻轉 / 縮放 / 旋轉的動作: 面向左右(水平翻轉)、跑步上下晃、翅膀拍動與飄浮(程式縮放擺動)、旗子飄動(程式斜切)、擊飛(旋轉)、俯衝鷹依角度旋轉、預備蓄力(壓扁)、施工落下 / 翻厚 / 炸開、甲蟲膨脹
- 關卡卡片縮圖、教學總結板小圖、開始畫面關卡窗內的小畫面: 都是遊戲本身用這份清單的素材縮小重畫, 不另出圖
- 開始畫面的金色環道與掃描光點、結局的燈火亮起(光暈)

---

## bg-cliff — 高崖關卡背景
類型: 背景
尺寸: 1280x720
透明: 否
說明: pale icy-blue painterly watercolor sky with soft white clouds and a sun glow in the top-left corner, distant misty light-blue jagged rock pillars and spires along the lower half, cold and open; no platforms, no characters, no items, no text
方案: 多
參考: elements/level-bg.png, mockup/current-level.png
批次: 1

## bg-forest — 翠林關卡背景
類型: 背景
尺寸: 1280x720
透明: 否
說明: bright warm forest valley backdrop in soft painterly watercolor: rounded green hills, lollipop-shaped round trees, tall tree trunks framing both sides, warm sunlight and faint floating pollen; same painterly paper texture as the cliff backdrop; no platforms, no characters, no items, no text
方案: 多
參考: elements/level-bg.png, mockup/current-map.png
批次: 1

## bg-mine — 礦坑關卡背景
類型: 背景
尺寸: 1280x720
透明: 否
說明: dark underground mine backdrop in soft painterly watercolor: deep brown rock cavern, vertical mine shafts, wooden scaffolding, three hanging warm orange mine lamps with soft glow, dusty air; no cyan crystals, no platforms, no characters, no items, no text
方案: 多
參考: elements/level-bg.png, mockup/current-map.png
批次: 1

## bg-salt — 鹽原斷門(Boss 關)背景
類型: 背景
尺寸: 1280x720
透明: 否
說明: dusk salt-flat arena backdrop in soft painterly watercolor: sky gradient from deep purple at top to peach pink at the horizon, a few stars, long streaky clouds, white salt plain on the horizon, two huge broken ancient gate pillars standing left and right with an empty gap in the upper center (the boss hangs there, drawn separately); no platforms, no boss, no characters, no text
方案: 多
參考: elements/level-bg.png, mockup/current-map.png
批次: 1

## map-bg — 大地圖背景
類型: 背景
尺寸: 1280x720
透明: 否
說明: world map backdrop, paper-craft felt style: left strip (x 0~300) is a warm cobblestone camp at night with small wooden houses with lit windows in the corners, four glowing street lanterns, grass tufts and a dirt T-shaped path; a wavy dark-blue river runs top to bottom around x 330 (width about 44px) with white wave marks; a short wooden plank bridge crosses the river at y 337~361; right of the river is a dark teal blueprint grid map with faint contour ripples, felt clouds and a full moon in the top-right corner, a faint pink-purple glow around (1200,360); no cards, no lines, no text
方案: 多
參考: elements/map-bg.png, mockup/current-map.png
批次: 1

## title-bg — 開始畫面背景
類型: 背景
尺寸: 1280x720
透明: 否
說明: title screen backdrop: deep night-blue radial burst with soft light rays from the center (640,300), subtle watercolor paper grain, faint stars at the edges, darker vignette at the bottom; empty center (warehouse and ring are drawn on top); no text
方案: 多
參考: mockup/current-map.png
批次: 1

## ending-night — 結局背景(破曉前)
類型: 背景
尺寸: 1280x720
透明: 否
說明: ending vista before dawn, soft painterly watercolor: the player stands on a wind-eroded snowy cliff top in the foreground (flat ledge across the lower-left third), deep blue pre-dawn sky above a sea of clouds, a valley below with a winding path dotted with 8 unlit lantern posts from far to near ending at a small wooden warehouse; cold blue palette; no characters, no text
方案: 多
參考: elements/level-bg.png, elements/cliff-ground.png
批次: 1

## ending-dawn — 結局背景(日出)
類型: 背景
尺寸: 1280x720
透明: 否
說明: exactly the same composition as ending-night (same cliff ledge, valley, path, lantern posts, warehouse, same positions), but at sunrise: golden-orange sky, warm light on the cloud sea, long shadows on the cliff; the sun itself is NOT painted (drawn separately); no characters, no text
方案: 單
參考: elements/level-bg.png
依據: ending-night
批次: 1

## ending-sun — 結局太陽
類型: 圖片
尺寸: 120x120
透明: 是
說明: painterly rising sun disc, warm gold-orange with a soft glowing halo, storybook watercolor style, isolated
方案: 單
參考: mockup/current-level.png
批次: 1

## cliff-tex — 高崖地形紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: interior rock texture for cliff terrain: blue-gray (#5d6680) layered rock with horizontal wavy strata, painterly brush texture, no edges, no outline, no snow, evenly lit
方案: 單
參考: elements/cliff-ground.png
批次: 1

## cliff-top — 高崖頂部雪蓋
類型: 圖片
尺寸: 40x16
透明: 是
說明: snow cap strip for the top edge of one 40px cliff tile: white jagged snow layer with sawtooth lower edge, dark outline on the top side only, tiles seamlessly left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## cliff-side — 高崖側邊
類型: 圖片
尺寸: 12x40
透明: 是
說明: left side edge of one 40px cliff tile: blue-gray rock rim with dark outline on the outer (left) side, tiles seamlessly top-bottom (right side = mirrored by code)
方案: 單
參考: elements/cliff-ground.png
批次: 1

## cliff-bottom — 高崖底部
類型: 圖片
尺寸: 40x12
透明: 是
說明: underside edge of one 40px cliff tile: darker blue-gray rock rim with dark outline on the bottom side, tiles seamlessly left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## cliff-corner-top — 高崖頂部外轉角
類型: 圖片
尺寸: 16x16
透明: 是
說明: top-left outer corner of a cliff tile: sharp chamfered (diagonally cut) corner with snow cap wrapping over it, dark outline (top-right = mirrored by code)
方案: 單
參考: elements/cliff-ground.png
批次: 1

## cliff-corner-bottom — 高崖底部外轉角
類型: 圖片
尺寸: 12x12
透明: 是
說明: bottom-left outer corner of a cliff tile: sharp chamfered rock corner, dark outline, no snow
方案: 單
參考: elements/cliff-ground.png
批次: 1

## forest-tex — 翠林地形紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: interior soil texture for forest terrain: warm brown earth (#73502f) with small pebbles and root bits, painterly, no edges, no outline, no grass
方案: 單
參考: elements/cliff-ground.png, mockup/current-map.png
批次: 1

## forest-top — 翠林頂部草緣
類型: 圖片
尺寸: 40x16
透明: 是
說明: grass top strip for one 40px forest tile: bright green (#5cbf45) moss with a scalloped wavy lower edge, dark outline on top, tiles seamlessly left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## forest-side — 翠林側邊
類型: 圖片
尺寸: 12x40
透明: 是
說明: left side edge of one 40px forest soil tile: brown earth rim with dark outline on the left, tiles top-bottom
方案: 單
參考: elements/cliff-ground.png
批次: 1

## forest-bottom — 翠林底部
類型: 圖片
尺寸: 40x12
透明: 是
說明: underside edge of one 40px forest tile: darker brown earth rim with a few tiny dangling roots, dark outline on the bottom, tiles left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## forest-corner-top — 翠林頂部外轉角
類型: 圖片
尺寸: 16x16
透明: 是
說明: top-left outer corner of a forest tile: fully rounded corner with the green moss cap wrapping around it, dark outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## forest-corner-bottom — 翠林底部外轉角
類型: 圖片
尺寸: 12x12
透明: 是
說明: bottom-left outer corner of a forest tile: rounded brown earth corner, dark outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## mine-tex — 礦坑地形紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: interior rock texture for mine terrain: dark brown-gray rock (#463b35) with blocky square cracks and a few half-buried dull blue-violet (#6f7de8) ore chips, painterly, no edges, no outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## mine-top — 礦坑頂部坑木
類型: 圖片
尺寸: 40x16
透明: 是
說明: top strip for one 40px mine tile: a horizontal wooden mine-timber beam with nail heads over a dusty tan rock lip (#76664f), dark outline on top, tiles left-right
方案: 單
參考: elements/wood-bridge.png
批次: 1

## mine-side — 礦坑側邊
類型: 圖片
尺寸: 12x40
透明: 是
說明: left side edge of one 40px mine rock tile: straight dark rock rim, dark outline on the left, tiles top-bottom
方案: 單
參考: elements/cliff-ground.png
批次: 1

## mine-bottom — 礦坑底部
類型: 圖片
尺寸: 40x12
透明: 是
說明: underside edge of one 40px mine tile: straight dark rock rim, dark outline on the bottom, tiles left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## mine-corner-top — 礦坑頂部外轉角
類型: 圖片
尺寸: 16x16
透明: 是
說明: top-left outer corner of a mine tile: square right-angle corner with the end of the timber beam and a metal bracket, dark outline
方案: 單
參考: elements/wood-bridge.png
批次: 1

## mine-corner-bottom — 礦坑底部外轉角
類型: 圖片
尺寸: 12x12
透明: 是
說明: bottom-left outer corner of a mine tile: square right-angle rock corner, dark outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## salt-tex — 鹽原地形紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: interior texture for salt-plain terrain: dusty mauve-pink stone (#ad8299) with fine white salt crystal speckles, painterly, no edges, no outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## salt-top — 鹽原頂部鹽殼
類型: 圖片
尺寸: 40x16
透明: 是
說明: top strip for one 40px salt tile: thick white salt crust (#fbf3ec) with a thin pink lining underneath, slightly lumpy, dark outline on top, tiles left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## salt-side — 鹽原側邊
類型: 圖片
尺寸: 12x40
透明: 是
說明: left side edge of one 40px salt-stone tile: mauve stone rim, dark outline on the left, tiles top-bottom
方案: 單
參考: elements/cliff-ground.png
批次: 1

## salt-bottom — 鹽原底部
類型: 圖片
尺寸: 40x12
透明: 是
說明: underside edge of one 40px salt-stone tile (floating pillar capitals): darker mauve rim, dark outline on the bottom, tiles left-right
方案: 單
參考: elements/cliff-ground.png
批次: 1

## salt-corner-top — 鹽原頂部外轉角
類型: 圖片
尺寸: 16x16
透明: 是
說明: top-left outer corner of a salt tile: small rounded corner with the white salt crust wrapping over it, dark outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## salt-corner-bottom — 鹽原底部外轉角
類型: 圖片
尺寸: 12x12
透明: 是
說明: bottom-left outer corner of a salt-stone tile: small rounded mauve corner, dark outline
方案: 單
參考: elements/cliff-ground.png
批次: 1

## lair-tex — 巢穴岩地形紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: interior texture for lair rock: dark purple bumpy rock (#2d1a38) with thin glowing magenta-violet crack lines, painterly, no edges, no outline
方案: 單
參考: elements/lair-rock.png
批次: 1

## lair-top — 巢穴岩頂部
類型: 圖片
尺寸: 40x16
透明: 是
說明: top strip for one 40px lair tile: bumpy lighter purple (#5a2d6e) rock lip with a faint violet glow line, dark outline on top, tiles left-right
方案: 單
參考: elements/lair-rock.png
批次: 1

## lair-side — 巢穴岩側邊
類型: 圖片
尺寸: 12x40
透明: 是
說明: left side edge of one 40px lair tile: bumpy dark purple rock rim, dark outline on the left, tiles top-bottom
方案: 單
參考: elements/lair-rock.png
批次: 1

## lair-bottom — 巢穴岩底部(鐘乳石)
類型: 圖片
尺寸: 40x20
透明: 是
說明: underside edge of one 40px lair tile: dark purple rock rim with two small hanging purple stalactites, dark outline, tiles left-right
方案: 單
參考: elements/lair-rock.png
批次: 1

## lair-corner-top — 巢穴岩頂部外轉角
類型: 圖片
尺寸: 16x16
透明: 是
說明: top-left outer corner of a lair tile: rounded bumpy purple rock corner, dark outline
方案: 單
參考: elements/lair-rock.png
批次: 1

## lair-corner-bottom — 巢穴岩底部外轉角
類型: 圖片
尺寸: 12x12
透明: 是
說明: bottom-left outer corner of a lair tile: rounded dark purple rock corner, dark outline
方案: 單
參考: elements/lair-rock.png
批次: 1

## lair-back — 巢穴室挖空底
類型: 紋理
尺寸: 160x160
透明: 否
說明: dark hollow cave interior backdrop for the lair chamber: very dark purple, softly shaded, faint glowing violet vein lines, a few organic bumps; darker and flatter than lair-tex so it reads as background, not solid ground
方案: 單
參考: elements/lair-rock.png, mockup/current-level.png
批次: 1

## lair-egg — 巢穴卵囊
類型: 圖片
尺寸: 20x24
透明: 是
說明: small glossy purple egg sac with a soft violet highlight, pixel art, sitting on the ground, decoration inside the lair
方案: 單
參考: mockup/current-level.png
批次: 1

## spike-rock — 岩刺(高崖 / 鹽原)
類型: 圖片
尺寸: 40x20
透明: 是
說明: row of three gray stone floor spikes with bright red (#e5484d) tips, sitting on the ground, hazard, dark outline
方案: 單
參考: elements/spikes.png
批次: 1

## spike-forest — 荊棘(翠林)
類型: 圖片
尺寸: 40x20
透明: 是
說明: clump of brown thorny bramble with three sharp thorns tipped bright red, sitting on the ground, hazard, dark outline
方案: 單
參考: elements/spikes.png
批次: 1

## spike-mine — 鐵釘板(礦坑)
類型: 圖片
尺寸: 40x20
透明: 是
說明: wooden board with three iron nails pointing up, nail tips bright red, sitting on the ground, hazard, dark outline
方案: 單
參考: elements/spikes.png
批次: 1

## crack-wall-3 — 裂岩牆(完好)
類型: 圖片
尺寸: 40x40
透明: 否
說明: breakable wall block: warm tan-brown (#c99a6c) flat slab bricks with a single thin dark crack line, dark outline, fills the 40x40 tile; must look clearly different from cold gray round rubble
方案: 單
參考: elements/stone-stairs.png
批次: 1

## crack-wall-2 — 裂岩牆(受損)
類型: 圖片
尺寸: 40x40
透明: 否
說明: same warm tan slab wall block as crack-wall-3 but the crack branches into a forked network across the face
方案: 單
參考: elements/stone-stairs.png
批次: 1

## crack-wall-1 — 裂岩牆(快碎)
類型: 圖片
尺寸: 40x40
透明: 是
說明: same warm tan slab wall block but fully cracked all over with two chipped-off missing corners (transparent where chipped)
方案: 單
參考: elements/stone-stairs.png
批次: 1

## bridge-plank — 已修木橋
類型: 圖片
尺寸: 40x40
透明: 是
說明: one 40px repaired bridge segment: horizontal new orange wooden planks with rows of dark rivet heads forming a deck in the upper 16px, rest transparent, tiles seamlessly left-right
方案: 單
參考: elements/wood-bridge.png
批次: 1

## bridge-rail — 已修木橋(礦坑鐵軌版)
類型: 圖片
尺寸: 40x40
透明: 是
說明: same repaired wooden bridge deck as bridge-plank but with two iron mine-cart rails running along the top, tiles left-right
方案: 單
參考: elements/wood-bridge.png
批次: 1

## bridge-stub — 斷橋殘樁
類型: 圖片
尺寸: 40x40
透明: 是
說明: broken bridge end: a short splintered wooden post with a snapped dangling plank at the edge of a gap, pixel art, dark outline
方案: 單
參考: elements/wood-bridge.png
批次: 1

## stair-block — 已修切石階
類型: 圖片
尺寸: 40x40
透明: 否
說明: one 40px repaired stair block of pale beige (#cbc1ae) cut sandstone bricks in a square tile pattern, clean man-made look, dark outline, tiles in all directions
方案: 單
參考: elements/stone-stairs.png
批次: 1

## stair-debris — 崩梯碎石堆
類型: 圖片
尺寸: 40x40
透明: 是
說明: small pile of broken beige cut-stone chunks lying on the ground in the lower half of the tile (collapsed stairs), dark outline
方案: 單
參考: elements/stone-stairs.png
批次: 1

## rubble — 堵塞隧道亂石
類型: 圖片
尺寸: 40x40
透明: 否
說明: tunnel blockage tile: cold slate-gray (#4e5868) round boulders heaped tightly, no cracks, looks heavy and unbreakable, dark outline, tiles in all directions
方案: 單
參考: mockup/current-level.png
批次: 1

## nest-gate-sealed — 巢穴門(封印)
類型: 圖片
尺寸: 80x80
透明: 否
說明: sealed lair gate: gray stone door frame with a small purple orb on the lintel and a purple claw emblem, the opening blocked by a gray-purple stone slab with three glowing violet claw-scratch marks and a faint seal ring
方案: 單
參考: elements/lair-door.png
批次: 1

## nest-gate-open — 巢穴門(打開)
類型: 圖片
尺寸: 80x80
透明: 是
說明: open lair gate: only the gray stone door frame (8px thick) with a small purple orb on top, the 64x72 opening filled with soft glowing magenta-purple portal light fading to transparent
方案: 單
參考: elements/lair-door.png
批次: 1

## sign-shortcut — 工程牌(捷徑)
類型: 圖片
尺寸: 36x48
透明: 是
說明: construction sign: wooden post holding a sky-blue (#6fb0ff) board with a white double-arrow shortcut emblem, a round metal pin at the top (number drawn by code), pixel art, dark outline
方案: 單
參考: mockup/current-level.png
批次: 1

## sign-treasure — 工程牌(藏寶處)
類型: 圖片
尺寸: 36x48
透明: 是
說明: construction sign: wooden post holding a gold (#ffc83d) board with a small treasure-chest emblem, round metal pin at the top, pixel art, dark outline
方案: 單
參考: mockup/current-level.png
批次: 1

## sign-nest — 工程牌(巢穴)
類型: 圖片
尺寸: 36x48
透明: 是
說明: construction sign: wooden post holding a purple (#c264ff) board with a claw-print emblem, round metal pin at the top, pixel art, dark outline
方案: 單
參考: mockup/current-level.png
批次: 1

## mat-wood — 木材
類型: 圖片
尺寸: 24x24
透明: 是
說明: pickup icon: three stacked brown wooden log ends with round cut faces and rings, small white sparkle, dark outline; also used as HUD / flying / drop icon
方案: 單
參考: elements/lumber.png, hud/final-level.png
批次: 1

## mat-stone — 石頭
類型: 圖片
尺寸: 24x24
透明: 是
說明: pickup icon: small gray-white stone cube in isometric view with three shaded faces, small white sparkle, dark outline
方案: 單
參考: elements/stone.png, hud/final-level.png
批次: 1

## mat-crystal — 水晶
類型: 圖片
尺寸: 24x24
透明: 是
說明: pickup icon: cyan-teal (#3fd6ea) faceted crystal shard cluster with a soft glow and white sparkle, dark outline; the only cyan thing in the game
方案: 單
參考: elements/crystal.png, hud/final-level.png
批次: 1

## mat-core — 魔核
類型: 圖片
尺寸: 24x24
透明: 是
說明: icon: glowing magenta (#d94bc6) soul-fire orb with a single yellow beast eye in the center, soft pink glow, dark outline
方案: 單
參考: hud/final-level.png
批次: 1

## chest-closed — 寶箱(關)
類型: 圖片
尺寸: 40x36
透明: 是
說明: closed golden-orange treasure chest with gold bands and a dark keyhole lock plate, small sparkle, pixel art, dark outline
方案: 單
參考: elements/chest.png
批次: 1

## chest-open — 寶箱(開)
類型: 圖片
尺寸: 40x36
透明: 是
說明: the same chest but opened and used up: dull gray-brown, lid standing up open, empty inside, no glow, no sparkle
方案: 單
參考: elements/chest.png
批次: 1

## goal-flag — 終點旗(未到)
類型: 圖片
尺寸: 40x80
透明: 是
說明: goal flag: thin white-gray pole with a gold ball top on a small dark base, a yellow pennant with a red star pointing right, pixel art, dark outline
方案: 單
參考: elements/goal-flag.png
批次: 1

## goal-flag-reached — 終點旗(已到)
類型: 圖片
尺寸: 40x80
透明: 是
說明: same goal flag pole, but the pennant is raised high and turned green (#3ccf6e) with a white check mark instead of the star
方案: 單
參考: elements/goal-flag.png
批次: 1

## hero-sword-idle — 劍士 待機
類型: 圖片
尺寸: 40x40
透明: 是
說明: small chibi pixel-art swordsman (body about 28x36): blue full-face square helmet with a white visor slit, blue trapezoid shield-shaped armor body with red trim and a short red cape, holding a short golden sword raised in the right hand, standing, facing right, white outline around the dark outline so the player pops from enemies
方案: 多
參考: elements/hero.png
批次: 1

## hero-sword-run — 劍士 跑步
類型: 圖片
尺寸: 40x40
透明: 是
說明: same swordsman as hero-sword-idle, running pose mid-stride with legs apart, leaning slightly forward, facing right
方案: 單
參考: elements/hero.png
依據: hero-sword-idle
批次: 1

## hero-sword-jump — 劍士 跳躍
類型: 圖片
尺寸: 40x40
透明: 是
說明: same swordsman, airborne pose with knees tucked, cape fluttering up, facing right
方案: 單
參考: elements/hero.png
依據: hero-sword-idle
批次: 1

## hero-sword-slash — 劍士 揮砍
類型: 圖片
尺寸: 40x40
透明: 是
說明: same swordsman, attack pose: sword held straight out forward at chest height, body twisted into the swing, facing right (slash arc effect is drawn by code)
方案: 單
參考: elements/hero.png
依據: hero-sword-idle
批次: 1

## hero-sword-dash — 劍士 衝刺
類型: 圖片
尺寸: 40x40
透明: 是
說明: same swordsman, dash pose: strongly leaning forward, sword pointed ahead, cape streaming behind, facing right
方案: 單
參考: elements/hero.png
依據: hero-sword-idle
批次: 1

## hero-sword-cheer — 劍士 歡呼
類型: 圖片
尺寸: 40x40
透明: 是
說明: same swordsman, victory pose: sword raised straight up overhead with both arms, facing the viewer slightly
方案: 單
參考: elements/hero.png
依據: hero-sword-idle
批次: 1

## hero-hunter-idle — 獵人 待機
類型: 圖片
尺寸: 40x40
透明: 是
說明: small chibi pixel-art hunter (body about 28x36): teal-green (#1fbf9a) pointed cone-shaped hooded cloak, two glowing eyes inside the dark hood, holding a wooden bow, standing, facing right, white outline around the dark outline; same proportions as the swordsman
方案: 多
參考: elements/hero.png
批次: 1

## hero-hunter-run — 獵人 跑步
類型: 圖片
尺寸: 40x40
透明: 是
說明: same hunter as hero-hunter-idle, running mid-stride, cloak swaying, facing right
方案: 單
參考: elements/hero.png
依據: hero-hunter-idle
批次: 1

## hero-hunter-jump — 獵人 跳躍
類型: 圖片
尺寸: 40x40
透明: 是
說明: same hunter, airborne pose with knees tucked, cloak flaring, facing right
方案: 單
參考: elements/hero.png
依據: hero-hunter-idle
批次: 1

## hero-hunter-shoot — 獵人 射擊
類型: 圖片
尺寸: 40x40
透明: 是
說明: same hunter, bow drawn and aimed forward with an arrow nocked, facing right
方案: 單
參考: elements/hero.png
依據: hero-hunter-idle
批次: 1

## hero-hunter-cheer — 獵人 歡呼
類型: 圖片
尺寸: 40x40
透明: 是
說明: same hunter, victory pose with the bow raised overhead
方案: 單
參考: elements/hero.png
依據: hero-hunter-idle
批次: 1

## hero-bomber-idle — 炸彈工 待機
類型: 圖片
尺寸: 40x40
透明: 是
說明: small chibi pixel-art bomber (body about 28x36): round orange (#f28c28) barrel-shaped body, big brass goggles, holding a small black round bomb with a fuse in one hand, standing, facing right, white outline around the dark outline; same proportions as the swordsman
方案: 多
參考: elements/hero.png
批次: 1

## hero-bomber-run — 炸彈工 跑步
類型: 圖片
尺寸: 40x40
透明: 是
說明: same bomber as hero-bomber-idle, running mid-stride, facing right
方案: 單
參考: elements/hero.png
依據: hero-bomber-idle
批次: 1

## hero-bomber-jump — 炸彈工 跳躍
類型: 圖片
尺寸: 40x40
透明: 是
說明: same bomber, airborne pose with legs tucked, facing right
方案: 單
參考: elements/hero.png
依據: hero-bomber-idle
批次: 1

## hero-bomber-throw — 炸彈工 投擲
類型: 圖片
尺寸: 40x40
透明: 是
說明: same bomber, throwing pose: arm stretched forward and up having just released a bomb (no bomb in hand), facing right
方案: 單
參考: elements/hero.png
依據: hero-bomber-idle
批次: 1

## hero-bomber-wave — 炸彈工 爆風擊退
類型: 圖片
尺寸: 40x40
透明: 是
說明: same bomber, crouched low with both arms spread wide to the sides (casting a blast wave), facing right
方案: 單
參考: elements/hero.png
依據: hero-bomber-idle
批次: 1

## hero-bomber-cheer — 炸彈工 歡呼
類型: 圖片
尺寸: 40x40
透明: 是
說明: same bomber, victory pose with both arms raised overhead
方案: 單
參考: elements/hero.png
依據: hero-bomber-idle
批次: 1

## boar-walk — 野豬 巡邏
類型: 圖片
尺寸: 48x32
透明: 是
說明: chubby brown wild boar enemy with small white tusks, bristly back, white eyes with red pupils, walking, facing right, round cute pixel art, dark outline
方案: 多
參考: elements/ram.png
批次: 1

## boar-charge — 野豬 衝撞
類型: 圖片
尺寸: 48x32
透明: 是
說明: same boar, charging pose: head lowered, angry brows, glowing red eyes, legs stretched mid-gallop, facing right
方案: 單
參考: elements/ram.png
依據: boar-walk
批次: 1

## frog-crouch — 跳蛙 蹲伏
類型: 圖片
尺寸: 32x28
透明: 是
說明: round leaf-green frog enemy squatting flat on the ground, white eyes with red pupils, facing right, cute pixel art, dark outline
方案: 單
參考: elements/ram.png
批次: 1

## frog-jump — 跳蛙 跳躍
類型: 圖片
尺寸: 32x28
透明: 是
說明: same frog mid-leap: round body, back legs stretched straight out behind, front legs forward, facing right
方案: 單
參考: elements/ram.png
批次: 1

## bee — 射手蜂
類型: 圖片
尺寸: 32x32
透明: 是
說明: round yellow-and-black striped bee enemy with small translucent wings and a sharp stinger pointing back-down, white eyes with red pupils, hovering, facing right, pixel art, dark outline
方案: 單
參考: elements/hawk.png
批次: 1

## thorn-idle — 刺藤花 待機
類型: 圖片
尺寸: 40x48
透明: 是
說明: rooted thorny vine plant enemy with a closed red-pink flower bud on top, coiled green vine with thorns, white eyes with red pupils on the bud, standing in the ground, facing right, pixel art, dark outline
方案: 單
參考: mockup/current-level.png
批次: 1

## thorn-attack — 刺藤花 張開
類型: 圖片
尺寸: 40x48
透明: 是
說明: same thorn plant with the flower petals wide open showing red thorn tips, vine pulled back ready to whip, facing right
方案: 單
參考: mockup/current-level.png
批次: 1

## thorn-vine — 刺藤花 藤鞭
類型: 圖片
尺寸: 140x16
透明: 是
說明: horizontal green thorny vine whip lying flat, thorns along it, thicker at the left (root side) and tapering to a pointed tip at the right; code stretches and sweeps it
方案: 單
參考: mockup/current-level.png
批次: 1

## ram-walk — 岩角羊 巡邏
類型: 圖片
尺寸: 44x36
透明: 是
說明: white woolly ram enemy with golden-tan curled horns and a dark face, white eyes with red pupils, walking, facing right, chunky pixel art, dark outline
方案: 多
參考: elements/ram.png
批次: 1

## ram-butt — 岩角羊 頂撞
類型: 圖片
尺寸: 44x36
透明: 是
說明: same ram, head-butt charge: head lowered with horns forward, hind legs kicking, body leaning forward, facing right
方案: 單
參考: elements/ram.png
依據: ram-walk
批次: 1

## hawk-fly — 俯衝鷹 盤旋
類型: 圖片
尺寸: 40x28
透明: 是
說明: navy-blue hawk enemy with a pale cream belly and orange beak, wings spread in a gliding pose, white eye with red pupil, facing right, chunky pixel art, dark outline
方案: 多
參考: elements/hawk.png
批次: 1

## hawk-dive — 俯衝鷹 俯衝
類型: 圖片
尺寸: 40x28
透明: 是
說明: same hawk with wings folded tight into an arrow shape, beak pointing right (code rotates it toward the dive angle), talons tucked
方案: 單
參考: elements/hawk.png
依據: hawk-fly
批次: 1

## lizard-crawl — 落石蜥 爬行
類型: 圖片
尺寸: 36x24
透明: 是
說明: small orange lizard enemy hanging upside down, feet gripping a ceiling above it, curled tail, white eyes with red pupils, facing right, chunky pixel art, dark outline
方案: 多
參考: elements/lizard.png
批次: 1

## lizard-throw — 落石蜥 丟石
類型: 圖片
尺寸: 36x24
透明: 是
說明: same upside-down lizard with its tail swung down, curled around a small rock about to drop it
方案: 單
參考: elements/lizard.png
依據: lizard-crawl
批次: 1

## shieldman — 盾兵(有盾)
類型: 圖片
尺寸: 40x40
透明: 是
說明: stocky mine-guard enemy (body 32x40) holding a big blue tower shield in front on the facing side, helmet, white eyes with red pupils, walking, facing right, pixel art, dark outline
方案: 單
參考: mockup/current-level.png
批次: 1

## shieldman-broken — 盾兵(盾已破)
類型: 圖片
尺寸: 40x40
透明: 是
說明: same mine-guard with the shield gone: orange body exposed, only a broken shield handle in hand, angry brows, facing right
方案: 單
參考: mockup/current-level.png
批次: 1

## beetle — 爆炸甲蟲
類型: 圖片
尺寸: 32x24
透明: 是
說明: indigo-shelled round beetle enemy with a glowing orange belly seam and a short fuse sticking out of its back, white eyes with red pupils, crawling, facing right, pixel art, dark outline
方案: 單
參考: mockup/current-level.png
批次: 1

## bat — 蝙蝠
類型: 圖片
尺寸: 24x20
透明: 是
說明: small purple-gray bat enemy with wings spread, white eyes with red pupils, facing right, pixel art, dark outline
方案: 單
參考: elements/hawk.png
批次: 1

## brood-forest — 巨牙獸母 巡邏
類型: 圖片
尺寸: 64x56
透明: 是
說明: big tusked beast mother boss-monster: hulking dark-green and brown boar-like beast with huge curved tusks, mossy spiky back with glowing purple stripe marks, purple pupils in white eyes, walking, facing right, chunky pixel art, dark outline
方案: 多
參考: elements/cliff-brood.png
批次: 1

## brood-forest-charge — 巨牙獸母 衝撞
類型: 圖片
尺寸: 64x56
透明: 是
說明: same tusked beast mother, charging: head lowered tusks forward, legs in full gallop, facing right
方案: 單
參考: elements/cliff-brood.png
依據: brood-forest
批次: 1

## brood-forest-stun — 巨牙獸母 暈眩(破綻)
類型: 圖片
尺寸: 64x56
透明: 是
說明: same tusked beast mother, dazed and slumped low, tongue out, spiral eyes, back exposed (the yellow weak-point glow is added by code)
方案: 單
參考: elements/cliff-brood.png
依據: brood-forest
批次: 1

## brood-cliff — 崖蜥母 巡邏
類型: 圖片
尺寸: 64x56
透明: 是
說明: big armored rock-lizard mother: slate-purple heavy shell body, a row of white bone/rock spikes along the back, thick tail, four stubby legs, glowing violet crack lines and purple stripe marks on the shell, purple pupils, walking, facing right, chunky pixel art, dark outline
方案: 多
參考: elements/cliff-brood.png
批次: 1

## brood-cliff-spit — 崖蜥母 立起噴石
類型: 圖片
尺寸: 64x56
透明: 是
說明: same rock-lizard mother rearing up on its hind legs, mouth wide open to spit stones, facing right
方案: 單
參考: elements/cliff-brood.png
依據: brood-cliff
批次: 1

## brood-cliff-pant — 崖蜥母 喘氣(破綻)
類型: 圖片
尺寸: 64x56
透明: 是
說明: same rock-lizard mother slumped and panting, tongue hanging out, sweat drops, spiral eyes (yellow weak-point glow added by code)
方案: 單
參考: elements/cliff-brood.png
依據: brood-cliff
批次: 1

## brood-mine — 鑽地甲后 巡邏
類型: 圖片
尺寸: 64x56
透明: 是
說明: big indigo-shelled beetle queen with a spiral drill horn on its head, purple glowing stripe marks on the shell, purple pupils, walking, facing right, chunky pixel art, dark outline
方案: 多
參考: elements/cliff-brood.png
批次: 1

## brood-mine-erupt — 鑽地甲后 竄出
類型: 圖片
尺寸: 64x56
透明: 是
說明: same drill beetle queen bursting upward vertically, drill horn pointing up, legs flailing, clumps of dirt around its lower body
方案: 單
參考: elements/cliff-brood.png
依據: brood-mine
批次: 1

## brood-mine-stuck — 鑽地甲后 卡地(破綻)
類型: 圖片
尺寸: 64x56
透明: 是
說明: same drill beetle queen stuck diagonally with its drill horn jammed into the ground, rear in the air, spiral eyes (yellow weak-point glow added by code)
方案: 單
參考: elements/cliff-brood.png
依據: brood-mine
批次: 1

## brood-mine-mound — 鑽地甲后 地下土堆
類型: 圖片
尺寸: 64x28
透明: 是
說明: small moving dirt mound on the ground with loose soil clumps and the tip of a drill horn poking out (the queen tunneling underground)
方案: 單
參考: elements/cliff-brood.png
依據: brood-mine
批次: 1

## colossus-head — 守門巨像 頭(第 1 階段)
類型: 圖片
尺寸: 200x160
透明: 是
說明: final boss: giant floating ancient sandstone (#e2c99c) machine head, stone crown on top, carved glowing red runes, one huge round eye in the center, grilled stone mouth, heavy shoulder armor plates on both sides, symmetric, front view, chunky pixel art with dark outline
方案: 多
參考: mockup/current-level.png
批次: 1

## colossus-head-cracked — 守門巨像 頭(第 2 階段)
類型: 圖片
尺寸: 200x160
透明: 是
說明: same colossus head but shoulder armor gone, face cracked with lines and a glowing red seam across the forehead
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## colossus-shell-top — 守門巨像 頭殼上半(第 3 階段)
類型: 圖片
尺寸: 200x90
透明: 是
說明: upper half of the split colossus head: the stone crown and brow, broken jagged edge along the bottom, red runes
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## colossus-shell-bottom — 守門巨像 頭殼下半(第 3 階段)
類型: 圖片
尺寸: 200x80
透明: 是
說明: lower half of the split colossus head: grilled mouth and jaw, broken jagged edge along the top, red runes
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## colossus-core — 守門巨像 核心眼
類型: 圖片
尺寸: 90x90
透明: 是
說明: glowing core eye of the colossus exposed between the split shells: a round red eye orb in a sandstone socket ring, inner light
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## colossus-fist — 守門巨像 巨拳
類型: 圖片
尺寸: 110x100
透明: 是
說明: giant floating sandstone fist, knuckles facing down, carved red runes on the side, chunky pixel art with dark outline (left/right mirrored by code)
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## colossus-boulder — 守門巨像 浮石
類型: 圖片
尺寸: 70x60
透明: 是
說明: floating chunk of broken sandstone (from the shattered fist) with a single glowing red rune
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## colossus-shoulder — 守門巨像 肩甲碎片
類型: 圖片
尺寸: 80x60
透明: 是
說明: one broken sandstone shoulder armor plate flying off, red rune lines, jagged broken edge
方案: 單
參考: mockup/current-level.png
依據: colossus-head
批次: 1

## shot-bee — 蜂彈
類型: 圖片
尺寸: 12x12
透明: 是
說明: small red-orange round projectile ringed with dark spikes, pixel art
方案: 單
參考: mockup/current-level.png
批次: 1

## shot-arrow — 箭
類型: 圖片
尺寸: 24x6
透明: 是
說明: player arrow pointing right: cream shaft, gray tip, green fletching, pixel art
方案: 單
參考: mockup/current-level.png
批次: 1

## shot-bomb — 炸彈
類型: 圖片
尺寸: 16x16
透明: 是
說明: player bomb: black round ball with white rim highlight and a short fuse with a spark at the top, pixel art
方案: 單
參考: mockup/current-level.png
批次: 1

## shot-rock — 落石
類型: 圖片
尺寸: 20x20
透明: 是
說明: irregular brown-gray falling rock with a thin red danger outline, pixel art
方案: 單
參考: mockup/current-level.png
批次: 1

## shot-spit — 石彈(崖蜥母)
類型: 圖片
尺寸: 20x20
透明: 是
說明: irregular blue-gray spat stone with a thin red danger outline, pixel art
方案: 單
參考: mockup/current-level.png
批次: 1

## dev-bag-wood — 聚木機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: device icon, wall-mounted disc machine: square gray-purple (#4a4652) stone base with four corner rivets, brown wood-colored outer ring with four inward notches, dark recessed dish (#1d1a24), a stack of log ends in the center; must still read at 17px
方案: 單
參考: hud/final-map.png
批次: 1

## dev-bag-stone — 聚石機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, gray stone-colored outer ring with four notches, a gray stone cube in the center
方案: 單
參考: hud/final-map.png
批次: 1

## dev-bag-crystal — 聚晶機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, cyan crystal-colored outer ring with four notches, a cyan crystal cluster in the center
方案: 單
參考: hud/final-map.png
批次: 1

## dev-core-lamp — 聚核機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, magenta outer ring with four notches, a magenta soul-fire orb with a yellow eye in the center
方案: 單
參考: hud/final-map.png
批次: 1

## dev-glove — 拾遺機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, gold (#f2c94c) outer ring, a white U-shaped magnet with small gold stars in the center
方案: 單
參考: hud/final-map.png
批次: 1

## dev-horn — 驅獸機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, orange (#e0843a) outer ring, an ivory hunting horn in the center
方案: 單
參考: hud/final-map.png
批次: 1

## dev-heart — 巢心機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, glowing purple (#c264ff) outer ring with a faint purple outer glow, a purple heart with a gold rim in the center
方案: 單
參考: hud/final-map.png
批次: 1

## dev-gear — 疾時機關
類型: 圖片
尺寸: 150x150
透明: 是
說明: same device template, copper (#c98a3a) toothed gear ring, a white fast-forward symbol (two right-pointing triangles) in the center
方案: 單
參考: hud/final-map.png
批次: 1

## hud-bar — 資訊列木板
類型: 圖片
尺寸: 1280x40
透明: 否
說明: full-width top HUD bar: long hand-painted honey-brown wooden signboard plank with visible grain, darker brown lower edge, a painted nail head at each end; empty (tags and text drawn on top)
方案: 單
參考: hud/final-level.png, hud/final-map.png
批次: 1

## hud-tag — 資訊列羊皮紙牌
類型: 圖片
尺寸: 162x32
透明: 是
說明: blank cream parchment tag with rounded corners and dark-brown ink outline, soft paper grain; empty (icon, number and rate drawn by code); also stretched horizontally for the hearts and timer tags
方案: 單
參考: hud/final-level.png
批次: 1

## hud-heart — 愛心(滿)
類型: 圖片
尺寸: 22x20
透明: 是
說明: painted bright red heart with a dark red outline and a small white highlight, storybook gouache
方案: 單
參考: hud/final-level.png
批次: 1

## hud-heart-empty — 愛心(空)
類型: 圖片
尺寸: 22x20
透明: 是
說明: empty heart: brown ink outline only, faint cream fill
方案: 單
參考: hud/final-level.png
批次: 1

## hud-clock — 時鐘圖示
類型: 圖片
尺寸: 20x20
透明: 是
說明: small ink-drawn round clock icon, dark brown, storybook style
方案: 單
參考: hud/final-level.png
批次: 1

## sound-on — 聲音開關(開)
類型: 圖片
尺寸: 36x36
透明: 是
說明: square cream parchment button with ink outline and a soft painted shadow, dark speaker icon with two sound-wave arcs, a tiny letter M in the lower-right corner
方案: 單
參考: hud/final-level.png
批次: 1

## sound-off — 聲音開關(關)
類型: 圖片
尺寸: 36x36
透明: 是
說明: same button but grayed out parchment, dark speaker icon with a gray X instead of waves (no red), tiny letter M in the lower-right corner
方案: 單
參考: hud/final-level.png
批次: 1

## ui-board — 面板木板紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: hand-painted dark wooden board texture (#3a2a1f) made of horizontal planks with darker seams every ~26px and visible grain, storybook gouache; used for all panels, tutorial bubbles and the level-clear iris
方案: 單
參考: hud/final-level.png
批次: 1

## ui-parch — 羊皮紙紋理
類型: 紋理
尺寸: 160x160
透明: 否
說明: cream parchment paper texture (#efe3c6) with soft fibers and faint stains, storybook watercolor; used for list rows, cards and scrolls
方案: 單
參考: hud/final-level.png
批次: 1

## ui-nail — 面板角釘
類型: 圖片
尺寸: 10x10
透明: 是
說明: small painted brass nail head (#d9b47a) with a dark outline, for panel corners
方案: 單
參考: hud/final-level.png
批次: 1

## ui-roller — 卷軸木軸
類型: 圖片
尺寸: 284x14
透明: 是
說明: horizontal wooden scroll roller with rounded knob ends, honey-brown with dark ink outline; top and bottom rods of the controls scroll and the ending scroll
方案: 單
參考: hud/final-level.png
批次: 1

## badge-alert — 「!」提示章
類型: 圖片
尺寸: 22x22
透明: 是
說明: round gold badge with a dark exclamation mark and dark outline, storybook style
方案: 單
參考: elements/upgrade-card.png
批次: 1

## lock-gray — 灰鎖
類型: 圖片
尺寸: 24x28
透明: 是
說明: gray iron padlock, closed, dark outline, painted storybook style (locked / not yet available)
方案: 單
參考: mockup/current-map.png
批次: 1

## lock-gold — 金鎖
類型: 圖片
尺寸: 24x28
透明: 是
說明: shiny gold padlock, closed, dark outline, small sparkle (can be unlocked now)
方案: 單
參考: mockup/current-map.png
批次: 1

## card-frame — 關卡卡片框(一般)
類型: 圖片
尺寸: 176x136
透明: 是
說明: empty level card: rounded rectangle honey-brown wooden frame with dark ink outline around an empty transparent 160x90 picture window at the top (8px margin), a cream parchment label strip at the bottom (y 104~132); no device slots, no text
方案: 單
參考: elements/level-card.png
批次: 1

## card-frame-cleared — 關卡卡片框(已過關)
類型: 圖片
尺寸: 176x136
透明: 是
說明: same card frame as card-frame but the frame is soft green (#2f8f55) with a faint glow, meaning cleared
方案: 單
參考: elements/level-card.png
批次: 1

## card-frame-final — 關卡卡片框(第 8 關)
類型: 圖片
尺寸: 176x136
透明: 是
說明: same card layout but a pink-purple double frame with a broken-gate pattern carved in the corners, marking the final level
方案: 單
參考: elements/level-card.png, mockup/current-map.png
批次: 1

## card-slot — 卡片裝置格
類型: 圖片
尺寸: 21x24
透明: 是
說明: small recessed tan square device slot with a dark-brown outline, empty
方案: 單
參考: elements/level-card.png
批次: 1

## upgrade-card — 升級所卡片
類型: 圖片
尺寸: 176x136
透明: 是
說明: camp card with a dark purple-brown wooden frame, deep purple interior showing a gray iron anvil with an orange-handled hammer, a warm forge glow and small gold plus sparkles, blank cream label strip at the bottom; no badge, no text
方案: 單
參考: elements/upgrade-card.png
批次: 1

## shop-card — 商店卡片
類型: 圖片
尺寸: 176x136
透明: 是
說明: camp card with a warm brown wooden frame, dark interior showing a small wooden market stall with a red-and-white striped scalloped awning, a counter and warm light, blank cream label strip at the bottom; no text
方案: 單
參考: elements/shop-card.png
批次: 1

## plaque-done — 「全解鎖」掛牌
類型: 圖片
尺寸: 140x40
透明: 是
說明: blank cream parchment plaque with a gold border and two short hanging ropes at the top, storybook style; text drawn by code
方案: 單
參考: elements/upgrade-card.png
批次: 1

## plaque-sold — 「已售完」掛牌
類型: 圖片
尺寸: 140x40
透明: 是
說明: blank dusty gray-red (#a8786e) plaque with a dark red border and two short hanging ropes; text drawn by code
方案: 單
參考: elements/shop-card.png
批次: 1

## title-warehouse — 開始畫面倉庫
類型: 圖片
尺寸: 250x290
透明: 是
說明: big friendly wooden workshop warehouse with a pitched roof and wide-open double doors, a small pile of logs, stone cubes, cyan crystals and magenta orbs at the doorway, standing on a small floating grassy island with rocks hanging underneath, chunky pixel art with dark outline, front view
方案: 多
參考: mockup/current-map.png
批次: 1

## title-window — 開始畫面關卡窗框
類型: 圖片
尺寸: 70x70
透明: 是
說明: round porthole window frame, golden-brass ring with small rivets and a dark outline, transparent center (a tiny level scene is drawn inside by code)
方案: 單
參考: mockup/current-map.png
批次: 1
