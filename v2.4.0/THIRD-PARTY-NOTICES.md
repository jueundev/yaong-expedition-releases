# 서드파티 고지

캐릭터, 몬스터, 보스, 아이콘 그림은 Google Gemini 웹 앱의 이미지 생성으로 만든 뒤 잘라 다듬었습니다. 배경음악 7곡은 Google Gemini 웹 앱의 음악 생성(글 설명만 입력, 외부 음원·샘플 섞지 않음)으로 만들고 반복 지점과 음량만 다듬었습니다.
배경과 풍경 그림, 글, 이름은 이 프로젝트에서 직접 만든 것입니다.
효과음은 아래 CC0 음원을 다듬어 섞거나, 직접 합성하거나, 직접 쓴 짧은 악구를 사운드폰트로 연주해 만들었습니다. 지도의 자연 소리(새, 파도, 바람)는 녹음 없이 직접 합성했습니다.
아래 항목은 외부 저작물이며 각 라이선스를 따릅니다.
앱 안에서는 처음 화면 **설정**의 **라이선스** 단추로 볼 수 있습니다(`assets/legal/notices.txt`, 글꼴 전문,
Godot 라이선스). 엔진 안에 들어 있는 구성 요소(FreeType, Mbed TLS 등)의 저작권 표시와 라이선스
전문은 앱이 `Engine.get_copyright_info()`에서 그때그때 만들어 붙입니다. 항목을 더하면 두 곳을 함께 고칩니다.

| 항목 | 쓰인 곳 | 라이선스 |
|---|---|---|
| Jua 글꼴 (The Jua Project Authors) | 게임 안 글자 (`assets/fonts/Jua-Regular.ttf`) | SIL Open Font License 1.1 (`assets/fonts/OFL-Jua.txt`) |
| Galmuri 글꼴 | Jua 에 없는 기호 (`assets/fonts/Galmuri11*.ttf`) | SIL Open Font License 1.1 (`assets/fonts/LICENSE.txt`) |
| pixelfx | 스킬·타격 이펙트 시트 (`assets/fx/`) | MIT |
| pixelcore | 배경과 풍경을 만들 때 쓴 렌더링 도구 (결과 PNG만 게임에 포함) | MIT |
| Google Gemini (이미지·음악 생성) | 캐릭터·몬스터·아이콘 그림, 배경음악 (생성물만 게임에 포함) | Google 이용약관 |
| Godot Engine 4.7.2 | 게임 엔진 | MIT (https://godotengine.org/license) |
| GeneralUser GS 2.0.3 사운드폰트 (S. Christian Collins) | 음정이 있는 효과음의 악기 소리 (연주한 결과만 게임에 포함) | GeneralUser GS License v2.0 |
| 100 CC0 SFX, 80 CC0 RPG SFX (rubberduck) | 타격, 슬라임, 종, 유리, 폭발, 동전, 보석 효과음 재료 | CC0 1.0 |
| Interface Sounds, Digital SFX Set (Kenney) | 버튼, 놓기, 강화 효과음 재료 | CC0 1.0 |
| Meow (IgnasD) | 고양이 울음 | CC0 1.0 |
| FluidSynth 2.6.4 | 사운드폰트를 연주한 제작 도구 (게임에 포함하지 않음) | LGPL 2.1 이상 |

CC0 음원은 모두 OpenGameArt.org 에서 받았습니다.

## GeneralUser GS

라이선스는 음악 제작과 소프트웨어 프로젝트에 제한 없이 쓸 수 있다고 밝힙니다. 다만 제작자는
일부 샘플의 원출처를 모두 확인하지는 못했다고 함께 적어 두었습니다. 상용 배포 전에는 이 점을
다시 판단하세요. 원문: https://www.schristiancollins.com

## pixelfx

```
MIT License

Copyright (c) 2026 Patch
Copyright (c) 2026 Hugo Duprez

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## pixelcore

```
MIT License

Copyright (c) 2026 Shikhar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
