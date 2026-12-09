# 動態清單(垂直切片)

每節一個動態。做法: `序列圖` = 逐格生圖(有成本); `簡單` = 程式位移 / 旋轉 / 縮放 / 換圖; `不做` = 維持現狀或不需要動。影格只算序列圖, 簡單與不做寫 0。序列圖的每格尺寸、畫風、腳底對齊方式都和「素材」那一張相同(assets.md 同代號), 一律面向右(面向左由程式水平翻轉)。

判斷原則(美術): 玩家每秒都看得到的動作(三職業跑步與主攻擊)、切片畫面上會遇到的主要怪物(野豬、岩角羊、俯衝鷹、落石蜥)的移動與出招、三種巢母的移動與招式, 用序列圖; 其他現在「換姿勢圖 + 程式擺動」已經看得懂的, 用簡單; 地形、紋理、背景、介面框這類本來就不該動的, 不做(不逐條列)。

---

# 第 1 批

## sword-run — 劍士跑步
素材: hero-sword-run
做法: 序列圖
影格: 6
說明: run cycle of the chibi swordsman, facing right, 6 frames, loops seamlessly; legs alternate stride, red cape bounces, golden sword held in the right hand, helmet bobs slightly; feet stay on the same ground line
批次: 1

## sword-slash — 劍士揮砍
素材: hero-sword-slash
做法: 序列圖
影格: 4
說明: quick sword slash of the chibi swordsman, facing right, 4 frames: sword raised high behind the head, swinging down in front, sword fully extended forward at chest height, follow-through low; no slash arc effect (arc drawn by code); plays once in 0.15 s, also played reversed for the upward second swing PLAYBACK RULE (for RD): the attack animation has priority over run / idle / jump: when attacking while moving, play these attack frames while the character keeps moving, then return to the run (or idle) cycle.
批次: 1

## sword-dash — 劍士衝刺
素材: hero-sword-dash
做法: 簡單
影格: 0
說明: keep the single dash pose; code adds forward lean, speed lines and a short stretch on start (0.18 s action is too short for frames to read)
批次: 1

## sword-idle — 劍士待機
素材: hero-sword-idle
做法: 序列圖
影格: 4
說明: idle breathing loop of the chibi swordsman, facing right, 4 frames, loops seamlessly; body rises and settles slightly, red cape sways gently, golden sword held relaxed at the side; feet stay planted on the same ground line
批次: 1

## sword-jump — 劍士跳躍
素材: hero-sword-jump
做法: 簡單
影格: 0
說明: single airborne pose; code squashes on take-off, stretches while rising, squashes on landing
批次: 1

## sword-cheer — 劍士歡呼
素材: hero-sword-cheer
做法: 簡單
影格: 0
說明: single victory pose with a small hop and gold stars (already in code)
批次: 1

## hunter-run — 獵人跑步
素材: hero-hunter-run
做法: 序列圖
影格: 6
說明: run cycle of the chibi teal-hooded hunter, facing right, 6 frames, loops seamlessly; legs alternate stride, cone-shaped cloak sways and flares at the hem, bow held in one hand; feet stay on the same ground line
批次: 1

## hunter-shoot — 獵人射擊
素材: hero-hunter-shoot
做法: 序列圖
影格: 4
說明: bow shot of the chibi hunter, facing right, 4 frames: raise bow, draw the string back with an arrow nocked, release (string snaps forward, arrow gone), recoil back to ready; plays once on every auto-shot (every 0.6 s) PLAYBACK RULE (for RD): the attack animation has priority over run / idle / jump: when attacking while moving, play these attack frames while the character keeps moving, then return to the run (or idle) cycle.
批次: 1

## hunter-idle — 獵人待機
素材: hero-hunter-idle
做法: 序列圖
影格: 4
說明: idle breathing loop of the chibi teal-hooded hunter, facing right, 4 frames, loops seamlessly; body rises and settles slightly, cloak hem sways, the two glowing eyes in the hood blink once (closed on one frame), bow held relaxed; feet stay planted on the same ground line
批次: 1

## hunter-jump — 獵人跳躍
素材: hero-hunter-jump
做法: 簡單
影格: 0
說明: single airborne pose with take-off / landing squash by code
批次: 1

## hunter-cheer — 獵人歡呼
素材: hero-hunter-cheer
做法: 簡單
影格: 0
說明: single victory pose with a small hop and gold stars
批次: 1

## bomber-run — 炸彈工跑步
素材: hero-bomber-run
做法: 序列圖
影格: 6
說明: run cycle of the chibi orange barrel-bodied bomber with brass goggles, facing right, 6 frames, loops seamlessly; short legs alternate quickly, round body bounces, bomb with fuse held in one hand; feet stay on the same ground line
批次: 1

## bomber-throw — 炸彈工投擲
素材: hero-bomber-throw
做法: 序列圖
影格: 4
說明: bomb throw of the chibi bomber, facing right, 4 frames: wind up with the bomb pulled back behind the body, arm swinging forward, release with arm stretched forward and up (no bomb in hand), recover; plays once per throw (bomb itself is a separate sprite) PLAYBACK RULE (for RD): the attack animation has priority over run / idle / jump: when attacking while moving, play these attack frames while the character keeps moving, then return to the run (or idle) cycle.
批次: 1

## bomber-wave — 炸彈工爆風擊退
素材: hero-bomber-wave
做法: 簡單
影格: 0
說明: single crouched arms-spread pose; code squashes down then pops up as the blast waves push out
批次: 1

## bomber-idle — 炸彈工待機
素材: hero-bomber-idle
做法: 序列圖
影格: 4
說明: idle breathing loop of the chibi orange barrel-bodied bomber, facing right, 4 frames, loops seamlessly; round body bobs and squashes slightly, goggles glint, the fuse spark on the held bomb flickers to a different shape each frame; feet stay planted on the same ground line
批次: 1

## bomber-jump — 炸彈工跳躍
素材: hero-bomber-jump
做法: 簡單
影格: 0
說明: single airborne pose with take-off / landing squash by code
批次: 1

## bomber-cheer — 炸彈工歡呼
素材: hero-bomber-cheer
做法: 簡單
影格: 0
說明: single victory pose with a small hop and gold stars
批次: 1

## boar-walk — 野豬巡邏
素材: boar-walk
做法: 序列圖
影格: 6
說明: walk cycle of the chubby brown wild boar, facing right, 6 frames, loops seamlessly; four short legs trot in diagonal pairs, body bobs, bristly back ripples, tail flicks
批次: 1

## boar-charge — 野豬衝撞
素材: boar-charge
做法: 序列圖
影格: 4
說明: gallop cycle of the charging boar, facing right, 4 frames, loops; head lowered with tusks forward, angry brows and glowing red eyes, legs reach fully forward then fully back, small dust kick at the hind feet
批次: 1

## boar-windup-stun — 野豬預備與暈眩
素材: boar-walk
做法: 簡單
影格: 0
說明: windup = squash + shake + dust puffs on the walk sprite; stun = wobble rotation + stun stars (already in code)
批次: 1

## frog-hop — 跳蛙跳躍
素材: frog-jump
做法: 簡單
影格: 0
說明: swap crouch / jump sprites; code adds pre-jump squash on the crouch sprite, tilt along the arc and a landing squash
批次: 1

## bee-fly — 射手蜂飛行與瞄準
素材: bee
做法: 序列圖
影格: 4
說明: hover loop of the shooter bee, facing right, 4 frames, loops seamlessly; wings flap fully up, mid, fully down, mid; body bobs slightly, stinger pointing forward-down; aiming is shown by code (tilt + orange tint + glow) on these same frames
批次: 1

## thorn-whip — 刺藤花掃鞭
素材: thorn-attack
做法: 序列圖
影格: 4
說明: whip attack of the thorn flower, facing right, 4 frames: petals close and the stem coils back (windup), petals snap open with the stem leaning forward, stem lashing fully forward, recoiling back upright; roots stay fixed on the same ground line; the long vine whip is a separate sprite stretched by code
批次: 1

## ram-walk — 岩角羊巡邏
素材: ram-walk
做法: 序列圖
影格: 6
說明: walk cycle of the white woolly ram with golden curled horns, facing right, 6 frames, loops seamlessly; legs step in diagonal pairs, woolly body bobs, head nods slightly
批次: 1

## ram-butt — 岩角羊頂撞
素材: ram-butt
做法: 序列圖
影格: 4
說明: head-butt charge of the ram, facing right, 4 frames: head drops low with horns forward, hind legs push off, body lunges forward, horns at full reach; loops during the 300 px/s charge
批次: 1

## ram-windup-stagger — 岩角羊預備與踉蹌
素材: ram-walk
做法: 序列圖
影格: 4
說明: the white woolly ram with golden curled horns, facing right, 4 frames: frames 1-2 windup (head lowered, front hoof scraping the ground, then body pulled back ready to charge), frames 3-4 stagger after hitting a wall (dazed with head tilted and eyes swirled, legs wobbling); feet stay on the same ground line; stun stars drawn by code
批次: 1

## hawk-fly — 俯衝鷹盤旋
素材: hawk-fly
做法: 序列圖
影格: 6
說明: wing-flap cycle of the navy-blue hawk with cream belly and orange beak, facing right, 6 frames, loops seamlessly: wings fully up, mid, fully down, mid; body rises slightly on the downstroke; hover-windup reuses the wings-up frame held still
批次: 1

## hawk-dive — 俯衝鷹俯衝
素材: hawk-dive
做法: 簡單
影格: 0
說明: single folded-wing sprite rotated to the dive angle (already in code); return reuses it
批次: 1

## lizard-crawl — 落石蜥爬行
素材: lizard-crawl
做法: 序列圖
影格: 4
說明: upside-down crawl cycle of the small orange lizard gripping a ceiling above it, facing right, 4 frames, loops; legs step in diagonal pairs along the ceiling line, curled tail sways
批次: 1

## lizard-throw — 落石蜥丟石
素材: lizard-throw
做法: 序列圖
影格: 4
說明: the small orange lizard hanging upside-down from a ceiling above it, facing right, 4 frames: holds a rock and pulls it back with the tail curled, swings the arm down, releases (empty hand, rock is a separate sprite), tail flicks back to rest; gripping feet stay on the same ceiling line
批次: 1

## shieldman-walk — 盾兵行走
素材: shieldman
做法: 序列圖
影格: 4
說明: walk cycle of the miner shieldman with helmet and headlamp, facing right, 4 frames, loops seamlessly; legs alternate steps, body bobs, big shield held in front stays at the same height and angle, headlamp beam steady; feet stay on the same ground line; blocking sparks and the broken-shield state are handled by code / the shieldman-broken sprite
批次: 1

## beetle-crawl — 爆炸甲蟲爬行與引信
素材: beetle
做法: 序列圖
影格: 4
說明: crawl cycle of the exploding beetle, facing right, 4 frames, loops seamlessly; six short legs scuttle in alternating triples, shell bobs, the fuse on its back sparks to a different shape each frame; feet stay on the same ground line; the swelling and white blinking before it explodes are done by code
批次: 1

## bat-flap — 蝙蝠拍翅
素材: bat
做法: 序列圖
影格: 4
說明: wing-flap loop of the small cave bat, facing right, 4 frames, loops seamlessly; wings fully up, mid, fully down, mid; body bobs slightly; keep shapes bold and simple because it is drawn very small in game
批次: 1

## brood-forest-walk — 巨牙獸母巡邏
素材: brood-forest
做法: 序列圖
影格: 4
說明: heavy walk cycle of the big tusked beast mother, facing right, 4 frames, loops; hulking body sways, thick legs plant in diagonal pairs, mossy back spikes jostle, purple stripe marks stay glowing
批次: 1

## brood-forest-charge — 巨牙獸母衝撞
素材: brood-forest-charge
做法: 序列圖
影格: 4
說明: gallop cycle of the charging tusked beast mother, facing right, 4 frames, loops; head lowered with huge tusks forward, legs in full gallop reach and gather, dirt kicked up behind
批次: 1

## brood-forest-stun — 巨牙獸母暈眩
素材: brood-forest-stun
做法: 簡單
影格: 0
說明: slumped stun sprite with slow breathing scale + stun stars + yellow weak-point glow (already in code)
批次: 1

## brood-cliff-walk — 崖蜥母巡邏
素材: brood-cliff
做法: 序列圖
影格: 4
說明: heavy walk cycle of the armored rock-lizard mother, facing right, 4 frames, loops; four stubby legs step in diagonal pairs, thick tail swings side to side, shell with back spikes rocks slightly
批次: 1

## brood-cliff-spit — 崖蜥母立起噴石
素材: brood-cliff-spit
做法: 序列圖
影格: 4
說明: rear-up spit of the rock-lizard mother, facing right, 4 frames: rear back onto hind legs, mouth opening, mouth wide open with a puff of grit (stones are separate sprites), drop back toward four legs; first two frames play over the 0.7 s windup, last two at the spit
批次: 1

## brood-cliff-pant — 崖蜥母喘氣
素材: brood-cliff-pant
做法: 簡單
影格: 0
說明: panting sprite with fast breathing scale + stun stars + yellow weak-point glow
批次: 1

## brood-mine-walk — 鑽地甲后巡邏
素材: brood-mine
做法: 序列圖
影格: 4
說明: walk cycle of the indigo-shelled drill beetle queen, facing right, 4 frames, loops; six short legs scuttle, shell bobs, spiral drill horn spins (spiral grooves shift each frame)
批次: 1

## brood-mine-burrow — 鑽地甲后鑽地與竄出
素材: brood-mine-erupt
做法: 簡單
影格: 0
說明: burrow = sink into the ground clip; under = mound sprite wobble; erupt = rise out with dirt clumps; stuck = stuck sprite + weak-point glow (all already in code)
批次: 1

## colossus-move — 守門巨像各部件
素材: colossus-head
做法: 簡單
影格: 0
說明: head / fists / boulders move in stepped clunky jumps then hold (already in code); eye charge glow, phase-change shake, shoulder plates flying off, shell splitting and break-up fall are code transforms on the existing parts
批次: 1

## colossus-core-pulse — 守門巨像核心眼
素材: colossus-core
做法: 簡單
影格: 0
說明: slow scale pulse and inner glow by code
批次: 1

## chest-open — 寶箱打開
素材: chest-open
做法: 序列圖
影格: 4
說明: the treasure chest opening, facing the camera like the chest-closed sprite, 4 frames: closed chest, lid lifting slightly with golden light leaking from the gap, lid half open with bright glow, lid fully open showing the inside (matches chest-open); the chest body (bottom part) keeps exactly the same size and position in every frame; plays once
批次: 1

## goal-flag-wave — 終點旗飄動
素材: goal-flag
做法: 簡單
影格: 0
說明: pennant waves by shear (already in code); reaching swaps to goal-flag-reached with a pop scale
批次: 1

## pickup-bob — 地上素材浮動
素材: mat-wood
做法: 簡單
影格: 0
說明: all four material icons bob up and down with a sparkle twinkle; shared by mat-stone, mat-crystal, mat-core
批次: 1

## nest-gate-portal — 巢穴門光門
素材: nest-gate-open
做法: 簡單
影格: 0
說明: open gate portal light pulses in alpha and scale; sealed gate claw marks glow-pulse by code
批次: 1

## lair-egg-pulse — 巢穴卵囊
素材: lair-egg
做法: 簡單
影格: 0
說明: slow breathing squash on each egg, phase offset per egg
批次: 1

## bomb-fuse — 炸彈引信
素材: shot-bomb
做法: 簡單
影格: 0
說明: spin while flying + flickering spark drawn by code at the fuse tip
批次: 1

## dev-gear-spin — 疾時機關轉動
素材: dev-gear
做法: 簡單
影格: 0
說明: only on the device panel / notice: slow rotation of the gear sprite; other devices stay still
批次: 1

## title-warehouse-bounce — 開始畫面倉庫彈跳
素材: title-warehouse
做法: 簡單
影格: 0
說明: roof squash-bounce on every material landing (already in spec, 0.5 s beat); island bob
批次: 1

## ending-sun-rise — 結局太陽升起
素材: ending-sun
做法: 簡單
影格: 0
說明: rises along a path with halo scale pulse; night-to-dawn is a cross-fade between ending-night and ending-dawn
批次: 1

## hud-heart-lose — 愛心扣血
素材: hud-heart
做法: 簡單
影格: 0
說明: on damage the full heart shakes, scales down and swaps to hud-heart-empty
批次: 1

## sign-sway — 工程牌
素材: sign-shortcut
做法: 不做
影格: 0
說明: static sign; swaying would blur the code-drawn number
批次: 1
