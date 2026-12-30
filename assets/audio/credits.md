# 音效素材

成品由 `dev/sounds.mjs` 切片、分层、对齐和混音。素材有两类。

**实录**（Freesound，作者均标注 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)，取自网站提供的预览文件）

| 用在哪里 | 作者与录音 |
| --- | --- |
| 弹匣、枪机释放、拉机柄 | wadaltmon，[AR15 Various Sounds](https://freesound.org/s/263513/)；jackthemurray，[AR15 M4 Gun Hardware](https://freesound.org/s/393732/) |
| 手枪套筒 | jackthemurray，[Glock 19 Slide](https://freesound.org/s/393734/) |
| 栓动 | AugustSandberg，[Bolt Action Rifle Reload](https://freesound.org/s/508747/)（毛瑟 K98） |
| 泵动 | Zott820，[Pump Action Shotgun Cycle](https://freesound.org/s/370344/) |
| 枪声的密度层 | michorvath，[AR15 rifle shot](https://freesound.org/s/427596/) |
| 枪声主体 | 见 [guns/credits.md](guns/credits.md) |
| 弹壳 | GrayJoy，[Brass shell casing on concrete](https://freesound.org/s/210102/) |
| 脚步 混凝土 | YannSauvin，[Boots run on asphalt](https://freesound.org/s/777606/)；Nox_Sound，[Boots on gritty ground](https://freesound.org/s/530589/)；Vrymaa，[Wet boots](https://freesound.org/s/770085/)；kyles，[Wet gritty concrete](https://freesound.org/s/454023/) |
| 脚步 木板 | jb_stems，[Boots on wooden surface](https://freesound.org/s/614291/)；alec_mackay，[Loose wood planks](https://freesound.org/s/463670/) |
| 脚步 钢板 | RFCaldas，[Boots on metal surface](https://freesound.org/s/749711/) |
| 打中身体 | nicktermer，[Stabs](https://freesound.org/s/259542/)、[Punch with splats](https://freesound.org/s/259544/)；Kastenfrosch，[Wet Impact 2](https://freesound.org/s/521958/)；JustInvoke，[Bullet Blood 4](https://freesound.org/s/138481/)；magnuswaker，[Pound of Flesh 2](https://freesound.org/s/528263/)、[Meaty Splosh](https://freesound.org/s/528834/)、[Gross Impact](https://freesound.org/s/641040/)、[Skullcrush](https://freesound.org/s/697829/)；qubodup，[Meat Slime Hit 1](https://freesound.org/s/877025/)、[3](https://freesound.org/s/877027/)；nebulasnails，[Wet Splat 1](https://freesound.org/s/495118/)、[2](https://freesound.org/s/495117/)；[Tomato squish](https://freesound.org/s/271666/) |
| 爆头与击杀的骨裂 | ericnorcross81，[Bone Breaks (celery snaps)](https://freesound.org/s/574752/) |
| 爆头与击杀的金属音 | [Metal bowl](https://freesound.org/s/405665/)、[Glockenspiel](https://freesound.org/s/348924/)、[Triangle](https://freesound.org/s/349503/)、[Small Bell](https://freesound.org/s/452379/)、[Metallic Clang](https://freesound.org/s/435681/) |
| 连杀的钢铁重击 | magnuswaker，[Heavy Metal Impact 2](https://freesound.org/s/614063/)、[Seismic Slam](https://freesound.org/s/531862/)；InMotionAudio，[Distorted Bram](https://freesound.org/s/697057/)；钢门和战鼓为生成素材 |
| 靶场回声 | acidsnowflake，[Gunshots at indoor shooting range](https://freesound.org/s/402791/)；modusmogulus，[AR15 Indoors](https://freesound.org/s/815698/) |
| 奔跑时的装备 | Vrymaa，[Harness straps](https://freesound.org/s/805470/) |

**生成**　其余素材用 fal.ai 上的 Stable Audio Open 生成，提示词在画布「音效素材」里，原始文件在 `.ohmygame/media/plugins/fal/`。该模型适用 [Stability AI Community License](https://stability.ai/license)：年收入低于 100 万美元的个人或团队可以商用，超过后需要企业授权。少量低频重量，以及倒计时蜂鸣和耳鸣，由 `dev/sound-kit.mjs` 直接合成。

| 文件 | 内容 |
| --- | --- |
| fx.mp3 | 所有短音效 |
| echo.mp3 | 靶场、堆场、通道、集装箱四种空间的枪声尾音与混响，以及开战、胜负、侦察机 |
| sea.mp3 / wind.mp3 / lobby.mp3 | 海浪、风和大厅氛围，进入大厅后再加载 |

重新混音：`node dev/sounds.mjs`。只想调音量，改 `src/core/soundbank.js` 里每行的第二个值即可。
