# class-emmet

[Visit the class-emmet website](https://annie309409.github.io/class-emmet/)

## English

When adding simple CSS to an existing project feels cumbersome, use a short
class token directly in your HTML instead of writing a separate CSS rule.
Tokens follow VS Code Emmet-style CSS abbreviations, so they are easy to
recognize and remember.

### 1. Choose how to load it

#### Install with npm

After the package is published to npm, use it in a project made with Vite or a
similar tool. Run this command in your project folder:

```bash
npm install @anniepark/class-emmet
```

In your browser entry file, such as `src/main.js`, add:

```js
import '@anniepark/class-emmet';
```

Then load the entry file from your HTML:

```html
<script type="module" src="/src/main.js"></script>
```

#### Use the jsDelivr CDN

For a public GitHub repository, add this script to your HTML:

```html
<head>
  <script src="https://cdn.jsdelivr.net/gh/annie309409/class-emmet@main/index.js" defer></script>
</head>
```

Use the CDN method if you have a plain HTML project without npm or a bundler.

### 2. Add class tokens to an element

Write the property prefix followed by a number and, when needed, a lowercase
unit. Separate multiple tokens with spaces:

```html
<div class="m16px p8px w50% bgc#fc0">
  Hello, class-emmet!
</div>
```

| Class token | Applies |
| --- | --- |
| `m16px` | `margin: 16px` |
| `p8px` | `padding: 8px` |
| `w50%` | `width: 50%` |
| `bgc#fc0` | `background-color: #fc0` |
| `h100vh` | `height: 100vh` |

Common prefixes: `m` = margin, `mt` = margin-top, `p` = padding, `pt` =
padding-top, `w` = width, `h` = height, and `bdrs` =
border-radius. See the complete prefix table below.

### 3. Choose a value and unit

Units go directly after the number, with no spaces:

- `px`: `m16px`, `p8px`
- `em`: `mt2em`
- `rem`: `p1rem`
- `%`: `w50%`
- Viewport units: `w100vw`, `h100vh`

Use lowercase units and whole numbers. For CSS properties that need a unit,
always include it; the library does not add one automatically. Unitless
properties such as `z-index` and `opacity` should remain unitless. Hex colors
are supported on color properties: add `#` and 3, 4, 6, or 8 hexadecimal digits
after the prefix, as in `bgc#fc0`, `c#ffcc00`, or `bdc#ffcc00`. Hex digits can
be uppercase or lowercase. Decimal values such as `1.5rem` and keywords such as
`auto` are not supported.

Properties that need multiple values, keywords, or functions (such as shadows
or gradients) are better written in regular CSS.

### Check that it loaded

When the script runs, open your browser's Developer Tools, select **Console**,
and you will see:

```text
 ###  #      ###   ####  ####       ##### #   # #   # ##### #####
#   # #     #   # #     #           #     ## ## ## ## #       #
#     #     #####  ###   ###   ###  ####  # # # # # # ####    #
#   # #     #   #     #     #       #     #   # #   # #       #
 ###  ##### #   # ####  ####        ##### #   # #   # #####   #
       HTML CLASS SCANNER  /  EMMET STYLE TOKENS - By Annie
```

If it does not appear, check that the script path is correct and look for errors
in the Console.

## 한국어

[class-emmet 사이트 방문하기](https://annie309409.github.io/class-emmet/)

기존 프로젝트에 간단한 CSS를 추가하고 싶은데 CSS 파일을 직접 수정하기 번거로울
때, HTML의 `class`에 짧은 표기만 추가해 스타일을 적용할 수 있습니다. 표기는
VS Code Emmet의 CSS 약어를 따라 만들었습니다.

### 1. 불러오는 방법 선택하기

#### npm으로 설치하기

npm에 패키지가 게시된 뒤, Vite 같은 도구를 사용하는 프로젝트 폴더에서 아래
명령어를 실행하세요.

```bash
npm install @anniepark/class-emmet
```

브라우저에서 실행되는 파일(예: `src/main.js`)에 다음 코드를 추가하세요.

```js
import '@anniepark/class-emmet';
```

그리고 HTML에서 해당 파일을 불러오세요.

```html
<script type="module" src="/src/main.js"></script>
```

#### jsDelivr CDN으로 사용하기

npm이나 빌드 도구 없이 HTML만 사용하는 경우, 공개 GitHub 저장소의 스크립트를
바로 불러오세요.

```html
<head>
  <script src="https://cdn.jsdelivr.net/gh/annie309409/class-emmet@main/index.js" defer></script>
</head>
```

### 2. 요소에 클래스 토큰 추가하기

CSS 속성 약어 뒤에 값과 단위를 붙여 `class`에 입력하세요. 여러 개를 쓸 때는
공백으로 나누면 됩니다.

```html
<div class="m16px p8px w50% bgc#fc0">
  class-emmet 사용 예시
</div>
```

| 클래스 표기 | 적용되는 값 |
| --- | --- |
| `m16px` | `margin: 16px` |
| `p8px` | `padding: 8px` |
| `w50%` | `width: 50%` |
| `bgc#fc0` | `background-color: #fc0` |
| `h100vh` | `height: 100vh` |

자주 쓰는 표기: `m` = margin, `mt` = margin-top, `p` = padding, `pt` =
padding-top, `w` = width, `h` = height, `bdrs` =
border-radius. 전체 접두사 목록은 아래 표를 확인하세요.

### 3. 값과 단위 지정하기

단위는 숫자 바로 뒤에 공백 없이 붙입니다.

- `px`: `m16px`, `p8px`
- `em`: `mt2em`
- `rem`: `p1rem`
- `%`: `w50%`
- 화면 기준 단위: `w100vw`, `h100vh`

단위는 소문자로 쓰고, 숫자는 정수만 사용할 수 있습니다. 단위가 필요한 CSS
속성에는 단위를 반드시 직접 붙여야 하며, 라이브러리가 단위를 자동으로
추가하지 않습니다. `z-index`, `opacity`처럼 CSS에서 단위를 쓰지 않는 속성은
숫자만 사용하세요. 색상을 받는 속성은 접두사 뒤에 `#`와 3, 4, 6, 8자리
16진수 색상 코드를 붙여 쓸 수 있습니다. 예: `bgc#fc0`, `c#ffcc00`,
`bdc#ffcc00`. 16진수는 대문자와 소문자 모두 가능합니다. `1.5rem` 같은 소수
값과 `auto` 같은 키워드는 지원하지 않습니다.

값이 여러 개 필요하거나 키워드·함수가 포함되는 속성(예: 그림자나 그라데이션)은
일반 CSS로 작성하는 편이 좋습니다.

### 스크립트 실행 확인하기

스크립트가 실행되면 브라우저 개발자 도구에서 **Console**을 열었을 때 다음
글자가 표시됩니다.

```text
 ###  #      ###   ####  ####       ##### #   # #   # ##### #####
#   # #     #   # #     #           #     ## ## ## ## #       #
#     #     #####  ###   ###   ###  ####  # # # # # # ####    #
#   # #     #   #     #     #       #     #   # #   # #       #
 ###  ##### #   # ####  ####        ##### #   # #   # #####   #
       HTML CLASS SCANNER  /  EMMET STYLE TOKENS - By Annie
```

글자가 보이지 않으면 스크립트 주소가 맞는지 확인하고 Console에 오류가 있는지
살펴보세요.

## Prefix reference / 접두사 표

Add the example token to an element's `class` attribute. 

아래의 예시를 적용하고 싶은 요소의 `class` 속성에 추가하세요. 

| Prefix(es) / 접두사 | CSS property / CSS 속성 | Example token / 사용 예시 |
| --- | --- | --- |
| `m` | `margin` | `m16px` |
| `mt` | `margin-top` | `mt8px` |
| `mr` | `margin-right` | `mr8px` |
| `mb` | `margin-bottom` | `mb8px` |
| `ml` | `margin-left` | `ml8px` |
| `p` | `padding` | `p16px` |
| `pt` | `padding-top` | `pt8px` |
| `pr` | `padding-right` | `pr8px` |
| `pb` | `padding-bottom` | `pb8px` |
| `pl` | `padding-left` | `pl8px` |
| `w` | `width` | `w50%` |
| `h` | `height` | `h100vh` |
| `maw` | `max-width` | `maw1200px` |
| `mah` | `max-height` | `mah100vh` |
| `miw` | `min-width` | `miw320px` |
| `mih` | `min-height` | `mih200px` |
| `t` | `top` | `t8px` |
| `r` | `right` | `r8px` |
| `b` | `bottom` | `b8px` |
| `l` | `left` | `l8px` |
| `z` | `z-index` | `z1` |
| `fx` | `flex` | `fx1` |
| `fxg` | `flex-grow` | `fxg1` |
| `fxs` | `flex-shrink` | `fxs1` |
| `fxb` | `flex-basis` | `fxb0` |
| `ord` | `order` | `ord1` |
| `gtc` | `grid-template-columns` | `gtc1fr` |
| `gtr` | `grid-template-rows` | `gtr1fr` |
| `gc` | `grid-column` | `gc1` |
| `gr` | `grid-row` | `gr1` |
| `gcs` | `grid-column-start` | `gcs1` |
| `gce` | `grid-column-end` | `gce1` |
| `grs` | `grid-row-start` | `grs1` |
| `gre` | `grid-row-end` | `gre1` |
| `ga` | `grid-area` | `ga1` |
| `gg` | `grid-gap` | `gg8px` |
| `ggc` | `grid-column-gap` | `ggc8px` |
| `ggr` | `grid-row-gap` | `ggr8px` |
| `gap` | `gap` | `gap8px` |
| `cg`, `colg` | `column-gap` | `cg8px` |
| `rg` | `row-gap` | `rg8px` |
| `bg` | `background` | `bg#fc0` |
| `bgc` | `background-color` | `bgc#fc0` |
| `bgp` | `background-position` | `bgp0` |
| `bgs` | `background-size` | `bgs100%` |
| `c` | `color` | `c#fc0` |
| `op` | `opacity` | `op1` |
| `td`, `tdn`, `tdu`, `tdl` | `text-decoration` | `td#fc0`* |
| `ti` | `text-indent` | `ti8px` |
| `ws` | `word-spacing` | `ws1px` |
| `ls` | `letter-spacing` | `ls1px` |
| `va` | `vertical-align` | `va1px` |
| `bd` | `border` | `bd#fc0`* |
| `bdt` | `border-top` | `bdt#fc0`* |
| `bdr` | `border-right` | `bdr#fc0`* |
| `bdb` | `border-bottom` | `bdb#fc0`* |
| `bdl` | `border-left` | `bdl#fc0`* |
| `bdc` | `border-color` | `bdc#fc0` |
| `bdw` | `border-width` | `bdw1px` |
| `bdtc` | `border-top-color` | `bdtc#fc0` |
| `bdrc` | `border-right-color` | `bdrc#fc0` |
| `bdbc` | `border-bottom-color` | `bdbc#fc0` |
| `bdlc` | `border-left-color` | `bdlc#fc0` |
| `bdtw` | `border-top-width` | `bdtw1px` |
| `bdrw` | `border-right-width` | `bdrw1px` |
| `bdbw` | `border-bottom-width` | `bdbw1px` |
| `bdlw` | `border-left-width` | `bdlw1px` |
| `bdrs` | `border-radius` | `bdrs8px` |
| `bdtrrs` | `border-top-right-radius` | `bdtrrs8px` |
| `bdtlrs` | `border-top-left-radius` | `bdtlrs8px` |
| `bdbrrs` | `border-bottom-right-radius` | `bdbrrs8px` |
| `bdblrs` | `border-bottom-left-radius` | `bdblrs8px` |
| `ol` | `outline` | `ol#fc0`* |
| `olc` | `outline-color` | `olc#fc0` |
| `olw` | `outline-width` | `olw1px` |
| `olo` | `outline-offset` | `olo4px` |
| `trfo` | `transform-origin` | `trfo50%` |
| `pers` | `perspective` | `pers500px` |
| `perso` | `perspective-origin` | `perso50%` |
| `lis` | `list-style` | `liscustom1`** |
| `list` | `list-style-type` | `listcustom1`** |
| `bdsp` | `border-spacing` | `bdsp8px` |
| `colm` | `columns` | `colm2` |
| `colc` | `column-count` | `colc2` |
| `colw` | `column-width` | `colw100px` |
| `colr` | `column-rule` | `colr#fc0`* |
| `colrc` | `column-rule-color` | `colrc#fc0` |
| `colrw` | `column-rule-width` | `colrw1px` |
| `opos` | `object-position` | `opos50%` |
| `coi` | `counter-increment` | `coiitem1` |
| `cor` | `counter-reset` | `coritem1` |
| `smt` | `scroll-margin-top` | `smt8px` |
| `smr` | `scroll-margin-right` | `smr8px` |
| `smb` | `scroll-margin-bottom` | `smb8px` |
| `sml` | `scroll-margin-left` | `sml8px` |
| `spt` | `scroll-padding-top` | `spt8px` |
| `spr` | `scroll-padding-right` | `spr8px` |
| `spb` | `scroll-padding-bottom` | `spb8px` |
| `spl` | `scroll-padding-left` | `spl8px` |
| `acc` | `accent-color` | `acc#fc0` |
| `caret` | `caret-color` | `caret#fc0` |
| `ar` | `aspect-ratio` | `ar16` |

`*` Color-only border, outline, column-rule, and text-decoration shorthands do
not set their style/line, so add those separately in regular CSS to make them
visible.

`*` 색상만 지정하는 border, outline, column-rule, text-decoration 축약 속성은 작동하지 않으므로, 
화면에 보이게 하려면 일반 CSS로 해당 값을 별도 지정하세요.
